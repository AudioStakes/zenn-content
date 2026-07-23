---
title: "RSpec経験者のためのJest実行モデル：load・mock・timer・workerを一つのtimelineで読む"
emoji: "🧪"
type: "tech"
topics: ["jest", "javascript", "typescript", "testing", "rspec"]
published: false
---

> Jestを深く学ぶとは、matcherやmock APIを暗記することではない。
> import、module evaluation、cache、worker、event loop、environment、transformを含む、
> JavaScript test executionの境界を理解することである。

## 対象バージョンと実行確認範囲

この記事の技術確認日は**2026-07-23**、掲載例の実行確認日は**2026-07-21**である。

- Node.js: **24.18.0 LTS**
- npm: **11.16.0**
- installed `jest`: **30.4.2**
- `@jest/globals`: **30.4.1**
- `babel-jest`: **30.4.1**
- `jest-environment-jsdom`: **30.4.1**
- `@babel/core`: **7.28.4**
- `@babel/preset-typescript`: **7.27.1**

Node.js 24.18.0は2026-06-23公開のLTSで、archive metadata上のnpmは11.16.0である
（[Node.js v24.18.0 archive](https://nodejs.org/en/download/archive/v24.18.0)）。
Jest 30.4のESM supportは公式documentation上もexperimentalであり、native ESM例では
`--experimental-vm-modules`を使う
（[Jest: ECMAScript Modules](https://jestjs.io/docs/ecmascript-modules)）。

import順、CJS/ESM mock、cache、fake timer、same-process file isolation、Node/jsdom、setup、source mapを
上記環境で確認した。出力はpathと時間を省いた抜粋で、全掲載fileを一括再実行した意味ではない。
§8のworker-pool観測例とPlaywright codeは未実行である。

:::message alert
version依存の実装観測とpublic API contractを分ける。別versionへ無条件に一般化しない。
:::

## 1. この記事で学ぶこと

RSpecのtest double、setup/cleanup、example独立性は移植できるが、次に一対一対応はない。

- static module graphとdynamic `import()`
- CJSとESMで異なるloading・mock semantics
- transformが行うJest固有のmock call hoisting
- Nodeのmodule cacheとJest Runtimeのmodule registry
- timer callback、Promise reaction、`process.nextTick`
- test file、environment、worker process、外部resourceの異なる境界
- resolver、transformer、setup、source map

一回のtest runを3段階へ分ける。

1. **test fileのloadとtop-level evaluation**
2. **`describe`、`test`、hookによるdefinition registration**
3. **登録済みhookとtest bodyのexecution**

`describe` callbackはload中にdefinition treeを作る。hook/test callbackはregistration後にrunnerが実行する。

この区別を起点に、mock不発、module state残留、Promise未完了、resource collision、toolchain failureを診断する。

## 2. Jestの実行pipeline全体像

Jestは**test fileごとのlifecycle**と**各module loadの内部処理**を分けて考える。

```mermaid
flowchart TD
  A[CLI / package script] --> B[config読み込み]
  B --> C[test discovery]
  C --> D[test fileをschedule]
  D --> E[environment constructor / Runtime準備]
  E --> F[setupFilesをload]
  F --> G[environment.setup hook]
  G --> H[test frameworkを実行しglobalsを導入]
  H --> I[setupFilesAfterEnvをload]
  I --> J[test moduleをload]
  J --> K[describe / test / hookを登録]
  K --> L[hookとtest bodyを実行]
  L --> M[result / stack traceをreport]

  subgraph ML[各module loadの内側]
    R[resolve specifier] --> C1{module instance registry hit?}
    C1 -- yes --> U[既存module instanceをreuse]
    C1 -- no --> X{transformが必要?}
    X -- no --> V[link / evaluate]
    X -- yes --> C2{transform output cache hit?}
    C2 -- yes --> O[変換済みcode / mapをreuse]
    C2 -- no --> T[transform code / optional map]
    O --> V
    T --> V
    O -. mapがあれば .-> M
    T -. mapがあれば .-> M
  end

  F -. setup module .-> R
  I -. setup module .-> R
  J -. test / dependency module .-> R
```

Jest 30.4.2ではenvironment constructorとRuntime準備後に`setupFiles`をloadし、
`environment.setup()`、test frameworkへ進む。resolver/transformerは一括前処理ではなく、setup、test、dependencyの
loadごとに働く。module registryはinstance、transform cacheは変換済みcode/mapを再利用する。

### 最小setup

CJS、native ESM、TypeScriptはconfigを分ける。

```json:package.json
{
  "name": "jest-execution-model-lab",
  "private": true,
  "engines": {
    "node": "24.18.0",
    "npm": "11.16.0"
  },
  "packageManager": "npm@11.16.0",
  "scripts": {
    "test:cjs": "jest --config jest.cjs.config.cjs",
    "test:esm": "NODE_OPTIONS=--experimental-vm-modules jest --config jest.esm.config.cjs",
    "test:ts": "jest --config jest.ts.config.cjs",
    "test:setup": "jest --config jest.setup.config.cjs"
  },
  "devDependencies": {
    "@babel/core": "7.28.4",
    "@babel/preset-typescript": "7.27.1",
    "@jest/globals": "30.4.1",
    "babel-jest": "30.4.1",
    "jest": "30.4.2",
    "jest-environment-jsdom": "30.4.1"
  }
}
```

```js:jest.cjs.config.cjs
module.exports = {
  testEnvironment: 'node',
  testMatch: ['<rootDir>/examples/**/*.test.js'],
};
```

```js:jest.esm.config.cjs
module.exports = {
  testEnvironment: 'node',
  transform: {},
  testMatch: ['<rootDir>/examples/**/*.test.mjs'],
};
```

各scriptはcase launcherである。意図的failureもあるため、本文では`--runTestsByPath`で対象fileを指定する。
引数なしの`test:cjs`を全件greenのsuiteとは扱わない。

初回は`npm install`でlockfileを生成し、以後は`npm ci`を使う。
exact direct dependencyだけではtransitive treeを固定できない。

```bash
npm install
node -p "require('./node_modules/jest/package.json').version"
# 30.4.2
```

## 3. static importとdynamic import

### Mental model

static `import` declarationは、そのsource行へ到達したときに実行される通常命令ではない。
module bodyを評価する前にdependency graphへ入り、dependencyのlink・evaluationがimporter bodyより先に進む。
static importはtop-levelにしか書けず、条件分岐やtest callbackへ移して遅延できない。
実行時にloadしたい場合は、Promiseを返すdynamic `import()`を使う。

### static import

```js:examples/import-order/dependency.mjs
console.log('1 dependency: top-level');
export const value = 42;
```

```js:examples/import-order/static.test.mjs
console.log('2 test file: source line before import');

import {value} from './dependency.mjs';

console.log('3 test file: after import');

describe('static import', () => {
  console.log('4 describe: registration');

  beforeAll(() => console.log('5 beforeAll'));

  test('uses value', () => {
    console.log('6 test body');
    expect(value).toBe(42);
  });
});
```

```bash
npm run test:esm -- \
  --runInBand \
  --runTestsByPath examples/import-order/static.test.mjs
```

```text
1 dependency: top-level
2 test file: source line before import
3 test file: after import
4 describe: registration
5 beforeAll
6 test body
```

source上の先頭logよりdependencyが先に評価される。続いてtest fileのtop-levelとregistration、
その後にhookとtest bodyが動く。

### dynamic import

```js:examples/import-order/dependency-dynamic.mjs
console.log('4 dependency: dynamic top-level');
export const value = 42;
```

```js:examples/import-order/dynamic.test.mjs
console.log('1 test file: top-level');

let value;

describe('dynamic import', () => {
  console.log('2 describe: registration');

  beforeAll(async () => {
    console.log('3 before import()');
    ({value} = await import('./dependency-dynamic.mjs'));
    console.log('5 after import()');
  });

  test('uses value', () => {
    console.log('6 test body');
    expect(value).toBe(42);
  });
});
```

```bash
npm run test:esm -- \
  --runInBand \
  --runTestsByPath examples/import-order/dynamic.test.mjs
```

順序は`1 → 2 → 3 → 4 → 5 → 6`になる。`import()`は評価を遅らせるが、fresh instanceを作るAPIではない。

top-level `await`を含むdependencyはdependent moduleのevaluationをsuspendさせる。
circular dependencyでは、初期化前bindingやside effect順がgraph形状に依存する。
「import宣言を上から逐次実行する」というmodelでは、この挙動を説明できない。

## 4. module evaluationとimport時副作用

ESMはresolution、linking、evaluationへ分けて考える。CJSはfilename、ESMはURL identityでinstanceを再利用する。
Jestにはfile-local Runtime registryもあるため、Node loaderのcacheだけでfile間共有を決めてはいけない。

### side-effect import、複数consumer、live binding

```js:examples/module-identity/state.mjs
console.log('state: evaluated');

export let count = 0;

export function increment() {
  count += 1;
}
```

```js:examples/module-identity/writer.mjs
import {increment} from './state.mjs';

export function write() {
  increment();
}
```

```js:examples/module-identity/reader.mjs
import {count} from './state.mjs';

export function read() {
  return count;
}
```

```js:examples/module-identity/identity.test.mjs
import './state.mjs';
import {write} from './writer.mjs';
import {read} from './reader.mjs';

test('same identity and live binding', () => {
  expect(read()).toBe(0);
  write();
  expect(read()).toBe(1);
});
```

`state.mjs`は同一Runtime内で一度だけ評価され、`reader`はsnapshotではなくlive bindingとして更新を観測する。
この共有を、別test fileのRuntimeまで同じinstanceだという結論へ広げてはいけない。

import時に時刻、乱数、環境変数、connectionを固定すると、最初のevaluation時点がstateへ焼き付く。

```js
// schematic: createClientはapplication側で注入または実装する
function createRuntime({clock = Date, random = Math.random, env = process.env} = {}) {
  return {
    bootTime: clock.now(),
    requestId: random(),
    client: createClient(env.API_BASE_URL),
  };
}
```

入力、connection、cleanupをcallerが所有すべきならfactoryや明示的な`initialize()`へ移す。
`resetModules()`で症状が変わっても、恒久対策とは限らない。

## 5. mock hoistingとfactory評価

### 三つの「先行」を混ぜない

1. **JavaScriptのhoisting**: declaration bindingの仕組み
2. **ESM static importの先行link/evaluation**: module graphの仕組み
3. **Jest mock call hoisting**: transformが`jest.mock(...)`登録を先行させる仕組み

`babel-jest`は既定でmock hoisting用pluginを含む。Jest presetを外すと、このJest固有挙動も失われ得る
（[Jest: Code Transformation](https://jestjs.io/docs/code-transformation)）。

:::message alert
JestがJavaScriptのimport宣言をhoistしているのではない。CJS testで先行するのは`jest.mock`等のcallであり、
ESM static importの先行処理は言語のmodule semanticsである。
:::

### CJS: 登録とfactory評価は別時点

通常の`jest.mock(specifier, factory)`ではtargetをresolverが解決できるfixtureを置く。
system上に存在しないmoduleをvirtual mockとして定義する場合は、第三引数の`{virtual: true}`を使う
（[Jest: `jest.mock`](https://jestjs.io/docs/jest-object#jestmockmodulename-factory-options)）。

```js:examples/mock-cjs/clock.js
module.exports = {
  now: () => 999,
};
```

```js:examples/mock-cjs/service.js
console.log('2 service: before require(clock)');
const clock = require('./clock');
console.log('4 service: after require(clock)');

module.exports = {
  readNow: () => clock.now(),
};
```

```js:examples/mock-cjs/hoist.test.js
console.log('1 test: before require(service)');
const service = require('./service');
console.log('5 test: after require(service)');

jest.mock('./clock', () => {
  console.log('3 factory: evaluated');
  return {now: () => 123};
});

test('uses mock', () => {
  console.log('6 test body');
  expect(service.readNow()).toBe(123);
});
```

順序は`1 → 2 → 3 → 4 → 5 → 6`。mock登録callは`require(service)`より先へ移るが、
factoryは`service`が`clock`を要求した時点で評価される。

`jest.doMock`は自動hoistを避けるAPIであり、すでにload済みの参照を変更しない。
`jest.requireActual`はactual exportsを読むが、real moduleのtop-level side effectまで避けるAPIではない。

### ESM: 登録後にdynamic importする

```js:examples/mock-esm/clock.mjs
export function now() {
  return 999;
}
```

```js:examples/mock-esm/service.mjs
import {now} from './clock.mjs';

export function readNow() {
  return now();
}
```

次は遅すぎる。

```js:examples/mock-esm/bad.test.mjs
import {jest} from '@jest/globals';
import {readNow} from './service.mjs';

jest.unstable_mockModule('./clock.mjs', () => ({now: () => 123}));

test('static import made mock registration too late', () => {
  expect(readNow()).toBe(123);
});
```

static importで`service.mjs`とdependencyが先に評価され、real値999を受けて失敗する。
`unstable_mockModule`はfactory必須、sync/async可で、現行docsでもwork in progressである。

```js:examples/mock-esm/good.test.mjs
import {jest} from '@jest/globals';

jest.unstable_mockModule('./clock.mjs', () => ({
  now: () => 123,
}));

const {readNow} = await import('./service.mjs');

test('uses ESM mock', () => {
  expect(readNow()).toBe(123);
});
```

```bash
# PASS: CJSではmock登録とfactory評価の順を観測する
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/mock-cjs/hoist.test.js

# FAIL: static import後の登録ではreal値999を受ける
npm run test:esm -- \
  --runInBand \
  --runTestsByPath examples/mock-esm/bad.test.mjs

# PASS: 登録後にserviceをdynamic importする
npm run test:esm -- \
  --runInBand \
  --runTestsByPath examples/mock-esm/good.test.mjs
```

CJSのmock方法をnative ESMへそのまま適用できない。ESMではmock登録後にtargetをdynamic importする。

## 6. module cacheとreset

「reset」を一語で扱うと誤診する。

| 層 | 保持するもの | 主な境界 |
|---|---|---|
| Node CJS cache | filenameごとのexports | loader / process |
| Node ESM instance | URL identityごとのrecord | ESM loader context |
| Jest module registry | Runtimeがloadしたinstance | 原則test fileごと |
| mock state / registry | decision、履歴、実装、spy | APIごとに異なる |
| fake timer state | virtual clock、pending timer | test environment |

Jestはdefaultでtest fileごとにmodule registryを分けるが、同じfileのtestはinstanceを再利用する。

```js:examples/module-cache/counter.js
console.log('counter: evaluated');
let value = 0;

module.exports = {
  get: () => value,
  increment: () => ++value,
};
```

```js:examples/module-cache/leak.test.js
const counter = require('./counter');

test('first mutates state', () => {
  expect(counter.increment()).toBe(1);
});

test('second incorrectly assumes a fresh module', () => {
  expect(counter.get()).toBe(0);
});
```

二件目は1を受け取る。修正版はfailure fileへ追記せず、独立fileにする。

```js:examples/module-cache/reset.test.js
beforeEach(() => {
  jest.resetModules();
});

test.each(['first', 'second'])('%s gets a fresh module', () => {
  const counter = require('./counter');
  expect(counter.increment()).toBe(1);
});
```

```js:examples/module-cache/isolate.test.js
test.each(['first', 'second'])('%s isolates one load', () => {
  jest.isolateModules(() => {
    expect(require('./counter').increment()).toBe(1);
  });
});
```

```bash
# FAIL: same-file stateが残る
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/module-cache/leak.test.js

# PASS: reset後のreloadとcallback-local isolation
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath \
  examples/module-cache/reset.test.js \
  examples/module-cache/isolate.test.js
```

ESM/async importには`isolateModulesAsync()`を使う。reset後はreloadが必要で、古い参照は差し替わらない。

| 選択肢 | 修正範囲・実行cost | failure locality | production影響・保守性 |
|---|---|---|---|
| `resetModules` | test側の小変更。広い再評価 | 原因を隠しやすい | production変更なし。診断・暫定対応向き |
| `isolateModules*` | callback内だけ再評価 | 対象loadを局所化 | Jest固有codeが残る |
| factory / DI | production側も変更 | ownerとcleanupが明確 | 初期costは高いが長期保守性が高い |

APIの責務も分ける。

- `clearAllMocks()`: call、instance、result等の履歴をclear
- `resetAllMocks()`: 履歴とmock implementationをreset
- `restoreAllMocks()`: `spyOn`や`replaceProperty`をoriginalへ戻す
- `resetModules()`: module registryをreset
- `clearAllTimers()`: pending fake timerを破棄

`resetModules()`をmock履歴やtimerの一括初期化に使わない。documented responsibilityはmodule registryである
（[Jest: `resetModules`](https://jestjs.io/docs/jest-object#jestresetmodules)）。

## 7. fake timerとmicrotask

まずscheduling domainを分ける。

- `setTimeout` / `setInterval`: delayに基づくtimer callback
- Nodeの`setImmediate`: timerとは異なるevent-loop phase
- browserの`requestAnimationFrame`: rendering update前のcallback
- Promiseの`.then`、`await`継続、`queueMicrotask`: microtask queue
- `process.nextTick`: Node固有の別queue
- fake `Date`: virtual clockの現在値

Jest 30.4のmodern fake timersは環境に応じて`Date`、timer、`queueMicrotask`、`nextTick`、rAF等を置換する。
native Promise constructorやnetwork、filesystemをfakeにする仕組みではない。

### timer callback内のPromise

```js:examples/fake-timers/schedule.js
module.exports = function schedule(events) {
  setTimeout(() => {
    events.push('timer');
    Promise.resolve().then(() => events.push('promise'));
  }, 100);
};
```

```js:examples/fake-timers/sync-fails.test.js
const schedule = require('./schedule');

test('sync timer API does not wait for the Promise reaction', () => {
  jest.useFakeTimers();
  const events = [];

  schedule(events);
  jest.advanceTimersByTime(100);

  expect(events).toEqual(['timer', 'promise']);
});
```

sync版では`events`が`['timer']`の時点でassertionへ進み、失敗する。
非同期版はtimer処理中にscheduleされたPromise callbackへ実行機会を与える。

```js:examples/fake-timers/async-passes.test.js
const schedule = require('./schedule');

afterEach(() => {
  jest.useRealTimers();
});

test('async API waits for the Promise reaction', async () => {
  jest.useFakeTimers();
  const events = [];

  schedule(events);
  await jest.advanceTimersByTimeAsync(100);

  expect(events).toEqual(['timer', 'promise']);
});
```

```bash
# FAIL
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/fake-timers/sync-fails.test.js

# PASS
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/fake-timers/async-passes.test.js
```

| 目的 | sync API | async API | 注意 |
|---|---|---|---|
| 全pendingを進める | `runAllTimers` | `runAllTimersAsync` | 再帰はlimitへ達し得る |
| 指定時間を進める | `advanceTimersByTime` | `...Async` | Promise callbackならasync |
| 現在の世代だけ | `runOnlyPendingTimers` | `...Async` | 新規timerは次回へ残る |
| 次の期限まで | `advanceTimersToNextTimer` | `...Async` | 具体msへの結合を減らす |

```js
jest.useFakeTimers();
const events = [];

setTimeout(() => {
  events.push('first');
  setTimeout(() => events.push('second'), 0);
}, 0);

jest.runOnlyPendingTimers();
expect(events).toEqual(['first']);

jest.runOnlyPendingTimers();
expect(events).toEqual(['first', 'second']);
```

recursive timerへ`runAllTimers()`を使うと、default `timerLimit`の100,000へ達し得る。
関連APIとして`clearAllTimers()`、`getTimerCount()`、`setSystemTime()`、`runAllTicks()`がある
（[Jest: Fake Timers](https://jestjs.io/docs/jest-object#fake-timers)）。

async variantも任意のI/Oやbackground workを完了させる万能flushではない。
`process.nextTick`とPromise/`queueMicrotask`の観測順も、Node versionとmodule modeを固定して確認する。

## 8. test file、worker、外部resourceの境界

| 境界 | Jestが主に分けるもの | 自動では分かれないもの |
|---|---|---|
| individual test | hook execution単位 | same-file module state |
| test file | environment、Runtime、registry | filesystem、port、DB |
| worker process | OS process memory、PID | host上の外部resource |
| invocation / CI job | worker pool、report | 共通service名 |

`describe`はmodule registryやOS resourceを分けない。workerは複数fileを処理し得る。`--runInBand`はpoolなしのserial実行、`--maxWorkers`はworker上限で、
`JEST_WORKER_ID`は1始まりである。

Jest 30.4のdefault上限は、single-runで利用可能core数からmain thread分を引いた数、
watch modeで概ね半数である
（[Jest: CLI Options](https://jestjs.io/docs/cli#--maxworkersnumstring)）。

### 同じprocessでもtest fileのRuntimeは別になり得る

```js:examples/worker-isolation/runtime-state.js
console.log(
  `runtime-state pid=${process.pid} worker=${process.env.JEST_WORKER_ID}`,
);

let value = 0;
module.exports = {increment: () => ++value};
```

```js:examples/worker-isolation/a.test.js
const state = require('./runtime-state');

test('a', () => {
  expect(state.increment()).toBe(1);
});
```

```js:examples/worker-isolation/b.test.js
const state = require('./runtime-state');

test('b', () => {
  expect(state.increment()).toBe(1);
});
```

```bash
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath \
  examples/worker-isolation/a.test.js \
  examples/worker-isolation/b.test.js
```

`--runInBand`では同じOS process内でserial実行する。それでも`runtime-state`はtest fileごとの
Runtimeで評価され、どちらも1から始まる。同じPIDは、user module instanceの共有を意味しない。

### worker pool上のprocess reuseを観測する

```js:examples/worker-isolation/c.test.js
const state = require('./runtime-state');
test('c', () => expect(state.increment()).toBe(1));
```

```bash
npm run test:cjs -- \
  --no-cache \
  --maxWorkers=2 \
  --runTestsByPath \
  examples/worker-isolation/a.test.js \
  examples/worker-isolation/b.test.js \
  examples/worker-isolation/c.test.js
```

3 fileを最大2 workerへ渡すと、同じPIDが複数fileへ現れ得る一方、各counterは1から始まる。
PID、順序、file-to-worker mappingは固定しない。

`--maxWorkers=1`はworker再利用の証拠にならない。30.4.2はこのconfigでin-bandを選び得て、
in-bandでも`JEST_WORKER_ID=1`になる。file-local Runtimeとpool上のprocess reuseを別に観測する。

### external resourceは利用者がnamespace化する

filesystem、temporary directory、port、DB、Redis、queue等は別workerでも共有される。
run IDはPIDで代用せず、Jest起動前に一度だけ生成して全workerへ渡す。

```bash
TEST_RUN_ID="$(
  node -e \
    'process.stdout.write(require("node:crypto").randomBytes(12).toString("hex"))'
)" npm run test:cjs -- \
  --no-cache --maxWorkers=2 --runTestsByPath \
  examples/worker-isolation/{a,b,c}.test.js
```

resource名にはproject、run、worker、test file由来IDを入れる。portはownerが0番で取得する。
cleanupはrun IDで列挙できる設計やTTLも検討する。

Jest 30.4.2のNodeEnvironmentはfileごとにVM contextと`process` objectを作り、sandboxの`process.env`へ
host値をcopy/proxyする。同じPIDでもmutation共有は保証されない。これはtagged sourceの実装観測である。

```js:examples/worker-isolation/child-env.test.js
const {spawnSync} = require('node:child_process');

test('passes the sandbox environment to a child explicitly', () => {
  process.env.APP_MODE = 'test';

  const child = spawnSync(
    process.execPath,
    ['-p', 'process.env.APP_MODE'],
    {
      encoding: 'utf8',
      env: {...process.env},
    },
  );

  expect(child.status).toBe(0);
  expect(child.stdout.trim()).toBe('test');
});
```

## 9. Node、DOM emulator、実browser

| runtime | 主な提供物 | 保証しないもの |
|---|---|---|
| Node | Node API、server runtime | DOM、layout、browser security |
| jsdom等 | DOM/HTML標準の一部 | layout、paint、native input |
| 実browser | engine、layout、network policy | server-side Nodeそのもの |

Jestのdefault environmentは`node`である。server-side codeやpure domainには自然だが、`document`は存在しない。

```js:examples/environments/node-dom.test.js
/** @jest-environment node */
test('DOM API is unavailable', () => {
  document.createElement('button');
});
```

結果は`ReferenceError: document is not defined`であり、assertion failureではなくenvironment contractのfailureである。

jsdomはquery、attribute、event dispatch等のlogicを検証できるが、layoutやrendering engineではない
（[jsdom README](https://github.com/jsdom/jsdom/blob/main/README.md)）。

```js:examples/environments/jsdom-click.test.js
/** @jest-environment jsdom */
test('programmatic click', () => {
  document.body.innerHTML = `
    <button id="save">Save</button>
    <div style="position:fixed;inset:0"></div>
  `;

  let handled = false;
  const button = document.querySelector('#save');
  button.addEventListener('click', () => { handled = true; });
  button.click();

  expect(handled).toBe(true);
});
```

```bash
# FAIL: Nodeにはdocumentがない
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/environments/node-dom.test.js

# PASS: jsdomでprogrammatic event dispatchを確認する
npm run test:cjs -- \
  --runInBand \
  --runTestsByPath examples/environments/jsdom-click.test.js
```

保証するのはprogrammatic dispatchだけである。focus/selection、layout、pointer、navigation、Service Worker、
CORS/CSP、実network policyはreal browserへ分ける。

次はPlaywrightによる境界確認の補助例である。Jestのsample executionとは別枠で扱う。

```js
import {expect, test} from '@playwright/test';

test('overlay blocks a real pointer action', async ({page}) => {
  await page.setContent(`
    <button>Save</button>
    <div style="position:fixed;inset:0"></div>
  `);

  let clickError;
  try {
    await page.getByRole('button').click({timeout: 500});
  } catch (error) {
    clickError = error;
  }

  expect(clickError).toBeInstanceOf(Error);
  expect(clickError.message).toMatch(/intercepts pointer events|Timeout/);
});
```

Playwrightのclickはvisibility、stability、pointer event受信可能性等を確認する
（[Playwright: Actionability](https://playwright.dev/docs/actionability)）。
DOM logicはJest+jsdom、browser fidelityはPlaywrightやVitest Browser Modeへ分ける。

## 10. resolver、transform、setup、source map

**Resolver**はspecifierから実fileを決める。alias、package `exports`、condition、extension、CJS/ESM entryが対象である。
top-levelのstatic importや`require()`を解決できなければregistration前に失敗する。hookやtest body内の
dynamic `import()` / `require()`なら、そのcallbackのexecution中に失敗する。

**Transformer**はresolved sourceを実行可能JavaScriptへ変える。resolverとは別責務である。
Babel、SWC、ts-jestはいずれもtransform slotへ入るが、emit形式、type-check、mock-hoist、config semanticsは同一ではない。
本稿の実行例は`babel-jest`だけを使う。

**Setup**はtest framework導入前後を分ける。

```js:examples/setup/setup-before.cjs
console.log(`setupFiles: expect=${typeof expect}`);
global.__BOOT_VALUE__ = 42;
```

```js:examples/setup/setup-after.cjs
console.log(`setupFilesAfterEnv: expect=${typeof expect}`);

expect.extend({
  toBeBootValue(received) {
    return {
      pass: received === global.__BOOT_VALUE__,
      message: () => 'value differs from boot value',
    };
  },
});

beforeEach(() => console.log('beforeEach from setup'));
```

```js:jest.setup.config.cjs
module.exports = {
  testEnvironment: 'node',
  testMatch: ['<rootDir>/examples/setup/**/*.test.js'],
  setupFiles: ['<rootDir>/examples/setup/setup-before.cjs'],
  setupFilesAfterEnv: ['<rootDir>/examples/setup/setup-after.cjs'],
};
```

```js:examples/setup/order.test.js
test('uses setup from both stages', () => {
  expect(42).toBeBootValue();
});
```

framework導入前のglobal/polyfillは`setupFiles`、custom matcherやtest lifecycle hookは
`setupFilesAfterEnv`へ置く。login済みuserや固定DB rowのようなbusiness stateはsetupへ隠さず、
testから明示的に呼べるfactoryへ分ける。

### TypeScript transformとsource map

```json:babel.config.json
{
  "presets": ["@babel/preset-typescript"]
}
```

```js:jest.ts.config.cjs
module.exports = {
  testEnvironment: 'node',
  testMatch: ['<rootDir>/examples/transform/**/*.test.ts'],
  moduleNameMapper: {
    '^@app/(.*)$': '<rootDir>/examples/transform/src/$1',
  },
  transform: {
    '^.+\\.ts$': [
      'babel-jest',
      {configFile: './babel.config.json'},
    ],
  },
};
```

```ts:examples/transform/src/thrower.ts
function explode(): never {
  const message: string = 'mapped from TypeScript';
  throw new Error(message);
}

module.exports = {explode};
```

```ts:examples/transform/source-map.test.ts
const {explode} = require('@app/thrower');

test('maps the stack to TypeScript', () => {
  explode();
});
```

```bash
# PASS: setupの二段階を確認する
npm run test:setup -- --runInBand

# FAIL: intentional throw。stackは元TypeScriptを指す
npm run test:ts -- \
  --runInBand \
  --runTestsByPath examples/transform/source-map.test.ts
```

意図的throwのstackは`examples/transform/src/thrower.ts:3:9`へ戻る。
BabelのTypeScript transformはtype-checkではない。多段transformでlineがずれる場合は、generated output、各段のmap、
`sources` path、前段mapの受け渡し、transform cacheを確認する。

```text
moduleが見つからない       → resolver（発生stageはload開始位置で決まる）
syntaxを解釈できない       → transform / runtime mode
expectやhookが存在しない   → setupFiles / setupFilesAfterEnv
stack traceの行が合わない  → source map / transform chain
実行順やmock結果が違う     → import / evaluation / registry
```

## 11. 再現caseの索引

主要なfailure/fix pairは§5〜7のnamed fileを`--runTestsByPath`で単独実行する。
意図的failureではexit codeだけでなく、expected/received値や固有errorを確認する。
Node/jsdom、setup、source-mapは§9〜10のcommandを使う。worker観測ではPID、順序、mappingを固定しない。

## 12. 実務で使う診断checklist

- [ ] load中のfailureか、registration後のtest bodyか
- [ ] target moduleはいつ、何回評価され、static importはmockより先に確定したか
- [ ] mock登録とfactory評価を分けたか
- [ ] reset対象はmock、spy、module、timerのどれで、古い参照を保持していないか
- [ ] timer、Promise reaction、`queueMicrotask`、`nextTick`を分けたか
- [ ] test、file、Runtime、worker、invocation、CI jobのどの境界か
- [ ] filesystem、port、DB、Redisをrun/file固有にしたか
- [ ] sandbox env、child env、Node/jsdom/browserのcontractを分けたか
- [ ] module not foundはresolver、syntax errorはtransformを疑ったか
- [ ] setup timingとsource-map後のstack位置を確認したか

## 13. JestからVitestへ移植できる知識

static/dynamic import、module evaluation、event loop、browser fidelity、外部resource、
resolver/transform/source mapの診断法は移植しやすい。一方、mock、module reset、fake timer、worker/pool、
setup、browser integrationは再確認する。Vitestは`vi.mock`検出時にsourceを変換するが、Jestと同一実装ではない
（[Vitest: Mocking Modules](https://vitest.dev/guide/mocking/modules)）。

## 理解確認問題

### 問題1

```js
console.log('B');
import './dep.mjs';
console.log('C');
describe('x', () => {
  console.log('D');
  beforeAll(() => console.log('E'));
  test('x', () => console.log('F'));
});
```

`dep.mjs`がtop-levelで`A`を出す。通常の順序とstageを答えよ。

### 問題2

CJSで`jest.mock('./clock', factory)`が`require('./service')`より下にあるのにmockが効き、
factory logは`service`が`clock`を要求した時に出た。なぜ矛盾しないか。

### 問題3

ESMでstatic import後に`unstable_mockModule`を呼び、real implementationが使われた。最小修正を示せ。

### 問題4

call countだけ、spyのoriginal復元、module再評価、callback内隔離、pending timer破棄に使うAPIを答えよ。

### 問題5

`setTimeout`内でPromise reactionを登録する。100ms進め、reaction完了後にassertするAPIと理由を答えよ。

### 問題6

同じworkerの複数fileでuser moduleは毎回評価されたが、同じTCP portは衝突した。
何が分離され、何が共有されたか。

### 問題7

次のload時failureで最初に疑うstageを答えよ。

1. `Cannot find module '@app/clock'`
2. TypeScriptの型annotation位置で`SyntaxError: Unexpected token ':'`
3. `ReferenceError: document is not defined`

## 解答・解説

1. `A → B → C → D → E → F`。`A`はdependency evaluation、`B/C/D`はtest moduleの
   top-levelとregistration、`E/F`はhook/test execution。
2. transformがmock登録callを先行させる一方、factoryはtarget dependencyが要求されるまで遅延評価されるため。
3. static importを外し、mock登録後に`await import('./service.mjs')`する。
4. `clearAllMocks`、`restoreAllMocks`、`resetModules`後のreload、`isolateModules*`、`clearAllTimers`。
5. `await advanceTimersByTimeAsync(100)`。sync版はtimer内のPromise reactionへ実行機会を与える前に戻り得る。
6. test fileごとのRuntime/module registryは分離された。TCP portはhost kernelのexternal namespaceなので共有された。
7. 順にresolver、transformまたはruntime mode、test environment。

## 参考資料

- [Node.js v24.18.0 archive](https://nodejs.org/en/download/archive/v24.18.0) — release、LTS、npm version。
- Jest: [ESM](https://jestjs.io/docs/ecmascript-modules)、[transform](https://jestjs.io/docs/code-transformation)、
  [Jest Object](https://jestjs.io/docs/jest-object)、[config](https://jestjs.io/docs/configuration)、
  [CLI](https://jestjs.io/docs/cli) — mock、registry、timer、setup、workerのpublic contract。
- Jest v30.4.2 source: [runTest](https://github.com/jestjs/jest/blob/v30.4.2/packages/jest-runner/src/runTest.ts)、
  [scheduler](https://github.com/jestjs/jest/blob/v30.4.2/packages/jest-core/src/testSchedulerHelper.ts)、
  [process sandbox](https://github.com/jestjs/jest/blob/v30.4.2/packages/jest-util/src/createProcessObject.ts) — version-bound observation。
- Node.js v24.18.0: [CJS](https://nodejs.org/docs/v24.18.0/api/modules.html)、
  [ESM](https://nodejs.org/docs/v24.18.0/api/esm.html)、[Process](https://nodejs.org/docs/v24.18.0/api/process.html)、
  [Timers](https://nodejs.org/docs/v24.18.0/api/timers.html) — module identityとevent-loop API。
- [ECMAScript specification](https://tc39.es/ecma262/) / [ECMA-426](https://tc39.es/ecma426/) — module evaluation、Promise jobs、source map。
- [npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/) / [Babel TypeScript preset](https://babeljs.io/docs/babel-preset-typescript) — installとTS transform。
- [jsdom README](https://github.com/jsdom/jsdom/blob/main/README.md) / [Playwright Actionability](https://playwright.dev/docs/actionability) — DOM emulatorとreal browserの境界。
- Vitest: [Mocking Modules](https://vitest.dev/guide/mocking/modules) / [Browser Mode](https://vitest.dev/guide/browser/) — runner差。
