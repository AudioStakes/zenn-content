---
title: "RSpec 経験者のための Jest 実行モデル：mock・state・非同期・並列実行の失敗を診断する"
emoji: "🧪"
type: "tech"
topics: ["jest", "javascript", "typescript", "testing", "rspec"]
published: false
---

Jest の構文は分かり、普段の test も書けます。それでも、次の失敗は RSpec の経験だけでは説明しにくいものです。

- `jest.mock()` を書いたのに real implementation が呼ばれる
- 前の test で変更した module state が次の test へ残る
- fake timer を進めたのに、Promise 側の更新が終わっていない
- local では通るのに、CI の並列実行で DB 名や port が衝突する
- jsdom では通るのに、実 browser では click できない
- `No tests found`、または `Test suite failed to run` のまま test body へ入らない

これらは別々の API の問題に見えますが、確認することはほぼ同じです。

1. **その code は、いつ評価されたか**
2. **どの instance や state が再利用されたか**
3. **どの境界まで Jest が隔離し、何が共有されたか**

この記事は Jest 入門ではありません。Rails / RSpec には慣れており、既存の Jest suite を保守する中で、
「なぜこの mock が効かないのか」「なぜ test の順番で結果が変わるのか」を短時間で切り分けたい人を対象にします。
matcher の一覧、Jest 内部実装の網羅、低頻度 API の catalog は扱いません。実務の診断に直接使う境界だけに絞ります。

### RSpec の経験を使える範囲

RSpec で身につけた double、stub / mock、`before` / `after`、各 example の独立性に関する考え方は、そのまま役立ちます。
ただし、次の三点は同じ感覚で扱えません。

- `beforeEach` は module の読み込みを巻き戻さない
- source 上の記述順と、mock の登録順が一致しない場合がある
- example を分けても、module state、DB、Redis、port が同じ境界で隔離されるとは限らない

RSpec の経験が不要なのではありません。**どこまで移植でき、どこから JavaScript runtime 固有の話になるか**を知ることが重要です。

## この記事を読むメリット

読了後は、Jest の failure を API 名から当てずっぽうで直すのではなく、最初に調べる場所を選べるようになります。

| 症状 | 最初に確認すること | 該当章 |
|---|---|---|
| mock が効かない | target module は mock 登録前に評価済みか | §1 |
| test の順番で結果が変わる | 同じ file で module instance を共有していないか | §2 |
| timer 後の更新がない | timer callback 内に Promise reaction が残っていないか | §3 |
| CI だけ落ちる | DB、Redis、port、filesystem を共有していないか | §4 |
| jsdom と browser で結果が違う | test environment が保証する範囲はどこまでか | §5 |
| test が始まらない | discovery されていないのか、load 中に止まったのか | §6 |

**最優先で読むのは §1〜§3 です。** ここだけで、mock 不発、module state の残留、非同期 test の多くを説明できます。
§4 は並列実行を使う project、§5 は React などの UI、§6 は config や build 周辺の failure を扱うときに参照してください。

## 検証条件

- 技術確認日: **2026-07-23**
- 掲載した中心例の実行確認日: **2026-07-21**
- Node.js: **24.18.0 LTS**
- npm: **11.16.0**
- installed `jest`: **30.4.2**
- `babel-jest`: **30.4.1**
- `jest-environment-jsdom`: **30.4.1**

本稿の Jest 実行例は、stable な API と CommonJS の実行経路に限定しています。

## まず使う三つの診断軸

Jest の test file に書いた code は、すべてが test body の実行時に動くわけではありません。

```text
load / evaluation
  ├─ dependency と test file の top-level を実行する
  └─ test file の評価中に describe callback が同期実行され、
      test と beforeEach などが登録される

execution
  └─ test file の評価完了後、beforeEach、test body、afterEach などを実行する
```

この区別が重要なのは、**後から値を変えても、すでに評価済みの module や作成済みの closure には間に合わない**からです。

- module が top-level で `process.env` を読んだ後に、test body で環境変数を変えても遅い
- dependency が読み込まれた後に mock を登録しても、既存の参照は変わらない
- `beforeEach` を実行しても、cache 済みの module top-level は自動で再実行されない

static import を使う application code では、dependency の評価が importer 本体より先に完了します。
これは Jest 固有の挙動ではなく、JavaScript の module semantics です。

```js:examples/import-order/dependency.mjs
console.log('1 dependency');
export const value = 42;
```

```js:examples/import-order/main.mjs
console.log('2 source line before import');
import {value} from './dependency.mjs';
console.log('3 importer', value);
```

```bash
node examples/import-order/main.mjs
```

```text
1 dependency
2 source line before import
3 importer 42
```

source 上で import 宣言より前に見える行があっても、dependency が先に評価されます。
一方、Jest の `describe` callback は test body ではなく、test file の評価中に同期実行されます。

以降の章では、failure が出たら常に次の三問へ戻ります。

1. **いつ**: module の評価中か、`beforeEach` / test body の実行中か
2. **何を**: module instance、mock state、timer state のどれを再利用したか
3. **どこまで**: test、file、worker、外部 resource のどこまで隔離されたか

## 1. 不具合例：mock が効かない — target module の読み込みが先に終わっている

この章は最重要です。Jest で mock が効かないときは、factory の中身より先に、target module の読み込み時点を確認します。

### `jest.mock` の登録と factory の評価は別です

次の例は CommonJS と Jest の標準的な transform 経路を使います。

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
console.log('1 test file: before require(service)');
const service = require('./service');
console.log('5 test file: after require(service)');

jest.mock('./clock', () => {
  console.log('3 mock factory');
  return {now: () => 123};
});

describe('mock timing', () => {
  console.log('6 describe: register test');

  test('uses mocked clock', () => {
    console.log('7 test body');
    expect(service.readNow()).toBe(123);
  });
});
```

出力の意味上の順序は次のとおりです。

```text
1 test file: before require(service)
2 service: before require(clock)
3 mock factory
4 service: after require(clock)
5 test file: after require(service)
6 describe: register test
7 test body
```

source 上では `jest.mock()` が `require('./service')` より後にあります。それでも、Jest の transform によって mock の登録 call が先行します。
ただし、factory は `jest.mock()` の source 行で即時評価されるわけではありません。`service` が `clock` を要求した時点で評価されます。

これは JavaScript 言語仕様の hoisting ではありません。Jest の transformer が行う source transform です。

### すでに読み込まれた参照は変わりません

`jest.doMock()` は自動 hoist を避け、登録順を明示するときに使います。ただし、target を先に読み込んでいれば、過去に作られた参照は変わりません。

```js
const service = require('./service');

jest.doMock('./clock', () => ({now: () => 123}));

expect(service.readNow()).toBe(999);
```

この場合は mock の内容ではなく、登録が遅いことが原因です。

### 共通 setup の先行 import も確認します

次の経路で target や dependency が先に読み込まれていると、test file 内で mock の位置を変えても直らない場合があります。

- `setupFiles`
- `setupFilesAfterEnv`
- 共通 helper
- 別の dependency の top-level

mock が効かないときは、次の順番で確認します。

1. target または target を読む module が、test file の top-level で読み込み済みではないか
2. `setupFiles` / `setupFilesAfterEnv` / 共通 helper が先に読み込んでいないか
3. mock の**登録時点**と factory の**評価時点**を混同していないか
4. module が import 時に client、環境変数、時刻を固定していないか

たとえば次の値は、最初の module 評価時に固定されます。

```js
const apiBase = process.env.API_BASE_URL;
const bootTime = Date.now();
```

各 test で制御したい値なら、module reset を繰り返すより、factory や引数として渡す設計を優先します。

## 2. 不具合例：前の test の state が残る — module instance を共有している

この章も最重要です。RSpec の `before` や `let` で各 example に新しい object を作る感覚を、module の top-level へそのまま当てはめてはいけません。

同じ test file 内では、通常、同じ module instance が再利用されます。

```js:examples/module-state/counter.js
let value = 0;

module.exports = {
  get: () => value,
  increment: () => ++value,
};
```

```js:examples/module-state/leak.test.js
const counter = require('./counter');

test('first test mutates module state', () => {
  expect(counter.increment()).toBe(1);
});

test('second test assumes a fresh module', () => {
  expect(counter.get()).toBe(0);
});
```

二件目は `1` を受け取ります。`beforeEach` が動いても、top-level の `require()` を自動でやり直さないためです。

### 修正方法は三段階で考えます

#### 1. 長期的には factory へ移します

```js
function createCounter() {
  let value = 0;

  return {
    get: () => value,
    increment: () => ++value,
  };
}
```

各 test が instance を所有できます。state、入力、cleanup の owner が明確になり、Jest の cache へ依存しません。

#### 2. 局所的には `isolateModules` を使います

```js
test.each(['first', 'second'])('%s gets isolated state', () => {
  jest.isolateModules(() => {
    const counter = require('./counter');
    expect(counter.increment()).toBe(1);
  });
});
```

callback 内で読み込む module graph を sandbox registry へ閉じられます。

#### 3. 診断や暫定対応では `resetModules` を使います

```js
beforeEach(() => {
  jest.resetModules();
});

test('reloads the module', () => {
  const counter = require('./counter');
  expect(counter.increment()).toBe(1);
});
```

reset 後に再度読み込む必要があります。top-level で保持している古い参照は、自動で新しい instance へ置き換わりません。

| 方法 | 向いている用途 | 弱点 |
|---|---|---|
| factory / DI | production 設計を改善できる | 初期修正が大きい |
| `isolateModules` | callback 内の module graph を局所化したい | Jest 固有 code が残る |
| `resetModules` | 原因確認、legacy code の暫定対応 | 広い再評価で原因を隠しやすい |

### 「何を reset するか」の早見表

| 目的 | API |
|---|---|
| mock の call 履歴、instance、context、result を消す | `jest.clearAllMocks()` |
| 履歴を消し、mock 実装を空関数へ reset する。original には戻さない | `jest.resetAllMocks()` |
| `spyOn` / `replaceProperty` を original へ戻す。plain `jest.fn()` は対象外 | `jest.restoreAllMocks()` |
| module instance を次回 load で作り直す | `jest.resetModules()` |
| pending fake timer を破棄する | `jest.clearAllTimers()` |

`clearAllMocks()` で module-level state は消えません。`resetModules()` で mock 履歴や timer を一括 cleanup しようとしてはいけません。
reset 対象を間違えると、test は一時的に green になっても原因が残ります。

## 3. 失敗例：timer を進めても更新されない — Promise reaction が残っている

この章は、debounce、retry、polling、timeout を test する project で重要です。

fake timer は clock と timer API を制御しますが、任意の Promise や I/O を自動で完了させる機能ではありません。

```js:examples/fake-timers/schedule.js
module.exports = function schedule(events) {
  setTimeout(() => {
    events.push('timer');
    Promise.resolve().then(() => events.push('promise'));
  }, 100);
};
```

同期版では、timer callback が動いた直後に assertion へ進み得ます。

```js:examples/fake-timers/sync-fails.test.js
const schedule = require('./schedule');

test('sync API does not wait for the Promise reaction', () => {
  jest.useFakeTimers();
  const events = [];

  schedule(events);
  jest.advanceTimersByTime(100);

  expect(events).toEqual(['timer', 'promise']);
});
```

assertion 時点の値は `['timer']` です。timer callback 内で登録された Promise reaction がまだ反映されていません。

```js:examples/fake-timers/async-passes.test.js
const schedule = require('./schedule');

afterEach(() => {
  jest.useRealTimers();
});

test('async API runs the scheduled Promise reaction', async () => {
  jest.useFakeTimers();
  const events = [];

  schedule(events);
  await jest.advanceTimersByTimeAsync(100);

  expect(events).toEqual(['timer', 'promise']);
});
```

### API は目的で選びます

| 目的 | 第一候補 |
|---|---|
| 指定時間だけ進める | `advanceTimersByTime()` |
| timer 進行中の scheduled Promise reaction も実行させる | `advanceTimersByTimeAsync()` |
| 現在 pending の世代だけ実行する | `runOnlyPendingTimers()` |
| 有限の timer queue をすべて実行する | `runAllTimers()` / `runAllTimersAsync()` |
| pending timer を捨てる | `clearAllTimers()` |

callback が次の timer を登録する scheduler では、`runAllTimers()` が再帰的に追い続けます。
`runOnlyPendingTimers()` で一世代ずつ進める方が、停止条件を検証しやすくなります。

Jest 30.4 の modern fake timers は、environment に応じて `Date`、timer、`queueMicrotask`、Node.js の `process.nextTick` などを置換します。
一方、network、filesystem、database、任意の background task は fake にしません。

RSpec で時刻を固定する `travel_to` と同じものとして考えると誤ります。clock を変えることと、JavaScript の非同期 queue を進めることは別です。

## 4. 失敗例：local では通るのに CI で落ちる — 外部 resource が衝突している

並列実行を使わない間は後回しで構いません。ただし、CI だけで flaky になる場合は優先度が高い章です。

| 境界 | Jest が主に分けるもの | 自動では分けないもの |
|---|---|---|
| individual test | `beforeEach` などの実行単位 | 同じ file の module state |
| test file | environment、Runtime、module registry | filesystem、DB、Redis、port |
| worker process | OS process memory、PID | host 上の外部 resource |
| CI job | process 群、report | 共通 database や bucket |

重要なのは、次の二点を同時に理解することです。

- **test file ごとに必ず別 OS process が割り当てられるわけではない**
- **同じ worker process でも、全 test file が同じ Jest module instance を共有するわけではない**

Jest は test file ごとに environment と Runtime を作ります。一方、worker process は複数の file を処理し得ます。
しかし、TCP port、database schema、Redis key、temporary path は Jest の Runtime 外にあるため、worker が違っても衝突します。

### 実務上の対策

1. Jest 起動前に run ID を一度だけ生成する
2. resource 名へ project、run、worker、test file 由来 ID を含める
3. TCP server は可能なら port `0` で OS へ割り当てさせる
4. temporary directory は test ごとに作り、作成した側が cleanup する
5. `--runInBand` で症状が消えても、並列実行を無効化して終わらせない

```js
const runId = process.env.TEST_RUN_ID;
const workerId = process.env.JEST_WORKER_ID ?? '1';
const schema = `orders_${runId}_${workerId}`;
```

`--runInBand` は、parallel collision かどうかを識別する実験として有効です。
恒久対策は、共有 resource を namespace 化することです。

これは RSpec でも `parallel_tests` や CI node 間の DB 分離で現れる問題に近いものです。
ただし、Jest の module registry 境界と OS resource 境界を同じものとして扱ってはいけません。

## 5. 失敗例：jsdom では通るのに browser で壊れる — environment の保証範囲が違う

React などの UI を test する読者には重要です。server-side code だけを扱う場合は、この章を読み飛ばせます。

| environment | 向いている確認 | 保証しないもの |
|---|---|---|
| Node.js | pure domain、server code、Node.js API | DOM、layout、browser security |
| jsdom | DOM tree、attribute、query、event dispatch | layout、paint、native pointer、browser network policy |
| real browser | layout、focus、pointer、navigation、browser policy | Node.js server runtime そのもの |

Jest の default environment は `node` です。`document is not defined` は application logic ではなく、environment 選択の failure です。

jsdom で次の test が通っても、実際の pointer が button へ届くことは保証しません。

```js
button.addEventListener('click', save);
button.click();
expect(save).toHaveBeenCalled();
```

`button.click()` は programmatic event dispatch であり、layout や hit testing を通りません。
overlay が button を覆っていても、この test は green になり得ます。

### environment を選ぶ基準

- pure function、server code、Node.js API: **Node.js**
- DOM 構造、attribute、programmatic event: **jsdom**
- layout、focus、selection、pointer、navigation、Service Worker、CORS / CSP: **real browser**

real browser の境界では Playwright や Vitest Browser Mode を使います。
Playwright の `locator.click()` は、visibility、stability、enabled、pointer event を受け取れるかなどを確認してから action します。

jsdom を「軽量な browser」と考えるのではなく、**DOM logic を確認する別 runtime** と考える方が安全です。

## 6. 失敗例：test が始まらない — discovery / resolver / transform / setup を切り分ける

Jest を使うために、内部 pipeline を暗記する必要はありません。
この図が役立つのは、test body へ入る前に失敗し、どの設定を調べるべきか分からないときです。

```text
config / discovery
  → test environment を準備する
  → setup module を load する
  → test module と dependency を load / evaluate する
       ├─ resolver: specifier から file を決める
       ├─ transformer: source を実行可能な JavaScript へ変える
       ├─ module evaluation: top-level を実行する
       └─ test module 評価中: describe callback を実行し、
          test と beforeEach などを登録する
  → test module 評価完了後、beforeEach / test body を実行する
  → result と source map 後の stack を report する
```

### error から最初の調査先を選びます

| 症状 | 最初に疑う場所 |
|---|---|
| `No tests found`、対象 file が列挙されない | discovery、`testMatch` / `testRegex`、ignore、CLI filter |
| `Cannot find module` | resolver、alias、package exports、extension |
| `Unexpected token`、型 annotation で parse error | transformer、module mode、Node.js 対応 syntax |
| setup で `expect is not defined` | `setupFiles` と `setupFilesAfterEnv` の選択 |
| `Test suite failed to run`、`Tests: 0 total` | setup / test module の load、top-level error、dependency failure |
| stack trace の行が違う | source map、transform chain、stale transform cache |
| mock 結果や実行順が違う | module load、evaluation、registry |

### setup の二段階

- `setupFiles`: test framework 導入前。polyfill や最低限の global 設定向け
- `setupFilesAfterEnv`: `expect`、`jest`、`beforeEach` などが使える。custom matcher や共通 cleanup 向け

business data の作成や login 済み user の準備まで global setup へ隠すと、test の前提が見えにくくなります。
その種の state は、test から明示的に呼ぶ factory へ分けます。

### resolver と transformer は別の責務です

alias が壊れている場合、Babel を追加しても直りません。TypeScript syntax を Node.js が parse できない場合、`moduleNameMapper` では直りません。

Babel、SWC、ts-jest は transformer として同じ位置に入りますが、emit 形式、type-check、mock hoisting、config semantics は同じではありません。
実行前に「module が見つからない」のか、「見つかった source を実行できない」のかを分けます。

## 実務で読み返す 30 秒 checklist

failure が出たら、上から順に確認します。

- [ ] test file は discovery されたか。`No tests found` なら match / ignore / CLI filter を先に見る
- [ ] test body の先頭 log まで到達したか。到達しないなら setup / module load / `beforeEach` を疑う
- [ ] target module の初回 `require()` / import はいつか。mock、環境変数、fake clock はその前に設定したか
- [ ] `describe` callback と test body を同じ実行時点だと考えていないか
- [ ] 残っているのは mock 履歴か、module state か、pending timer か
- [ ] module reset 後に再度読み込んだか。古い参照を保持していないか
- [ ] timer callback 内に scheduled Promise reaction が残っていないか
- [ ] `--runInBand` で消えるなら、DB、Redis、filesystem、port の collision を確認したか
- [ ] Node.js、jsdom、real browser のどの contract を検証しているか
- [ ] module not found は resolver、syntax error は transformer、`expect` 未定義は setup phase を調べたか

### 安易に採用しない修正

- 全 test で `resetModules()` を呼ぶ
- CI の failure を `--runInBand` で隠す
- mock を効かせるためだけに、あらゆる読み込みを遅延させる
- jsdom test を browser interaction の証拠にする
- timer API の後へ意味のない `await Promise.resolve()` を追加し続ける

これらで green になっても、state ownership や runtime boundary の問題が残ることがあります。

## Jest から Vitest へ持ち運べるもの

そのまま使えるのは、module evaluation、event loop、外部 resource、Node.js / jsdom / browser、resolver / transform という考え方です。

再確認が必要なのは、mock call の transform、module reset、fake timer、worker / pool、setup、Browser Mode です。
Vitest も `vi.mock` を source transform で扱いますが、Jest と同じ実装・同じ境界ではありません。

API 名が似ていることを、execution model が同じ証拠にしてはいけません。

## まとめ

RSpec 経験者が Jest で最初に学ぶべきなのは、matcher の追加ではありません。

- module は test body より前に評価され得る
- 同じ file の test は module instance を共有し得る
- fake clock と Promise の完了は別である
- test file の Runtime と、DB や port の隔離は別である
- jsdom と real browser は別の contract を保証する
- resolver、transformer、setup は別の failure stage である

Jest で原因不明の failure が出たら、API 一覧を眺める前に、
**いつ評価されたか、何が再利用されたか、どこまで隔離されたか**を確認してください。

## 付録：掲載例を動かす最小 config

意図的に失敗する test もあるため、対象 file を `--runTestsByPath` で指定します。

```json:package.json
{
  "private": true,
  "scripts": {
    "test:cjs": "jest --config jest.cjs.config.cjs"
  },
  "devDependencies": {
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

```bash
# mock 登録と factory 評価の順番を確認する
npm run test:cjs -- --runInBand --runTestsByPath \
  examples/mock-cjs/hoist.test.js

# 同じ file で module state が残る failure を確認する
npm run test:cjs -- --runInBand --runTestsByPath \
  examples/module-state/leak.test.js

# timer callback 内の Promise reaction を比較する
npm run test:cjs -- --runInBand --runTestsByPath \
  examples/fake-timers/sync-fails.test.js
npm run test:cjs -- --runInBand --runTestsByPath \
  examples/fake-timers/async-passes.test.js
```

初回 install で lockfile を生成し、以後は `npm ci` を使います。exact な direct dependency だけでは、transitive dependency tree を固定できません。

## 参考資料

- [Jest: Code Transformation](https://jestjs.io/docs/code-transformation) — `babel-jest` と mock call hoisting。
- [Jest: The Jest Object](https://jestjs.io/docs/jest-object) — module reset、isolation、fake timer API。
- [Jest: Configuration](https://jestjs.io/docs/configuration) — environment、`setupFiles`、`setupFilesAfterEnv`。
- [Jest: CLI Options](https://jestjs.io/docs/cli) — `--runInBand` と `--maxWorkers`。
- [Jest v30.4.2 release](https://github.com/jestjs/jest/releases/tag/v30.4.2) — 本稿の Jest package version。
- [Node.js v24.18.0 release](https://nodejs.org/en/blog/release/v24.18.0) — Node.js と npm の検証 version。
- [Node.js v24.18.0 ESM](https://nodejs.org/docs/v24.18.0/api/esm.html) — static import、dynamic import、module evaluation。
- [Node.js v24.18.0 CommonJS](https://nodejs.org/docs/v24.18.0/api/modules.html) — CommonJS の loading と cache。
- [Node.js v24.18.0 Process](https://nodejs.org/docs/v24.18.0/api/process.html) — `process.nextTick` など。
- [jsdom README](https://github.com/jsdom/jsdom) — layout や navigation を含む実装境界。
- [Playwright: Actionability](https://playwright.dev/docs/actionability) — real pointer action 前の確認項目。
- [Vitest: Mocking Modules](https://vitest.dev/guide/mocking/modules) — Vitest の module mock transform。
- [Vitest: Browser Mode](https://vitest.dev/guide/browser/) — browser runtime での制約。
