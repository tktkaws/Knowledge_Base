# useStateの基本と状態更新のルール

## useStateとは

- `useState`：コンポーネントに、描画をまたいで残る値を持たせるフック
- 戻り値：現在の状態と、次の状態を予約する関数の組。`[count, setCount]`のように分ける
- 名前の対応：状態が`count`なら更新関数は`setCount`
- 初回の描画：第1引数を初期値として使う
- 2回目以降の描画：第1引数は無視され、直前までに予約した状態が返る
- 呼び出し位置：コンポーネントのトップレベル。条件分岐やループの中では呼ばない

```jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button type="button" onClick={() => setCount(count + 1)}>
      {count}回押した
    </button>
  );
}
```

```jsx
// 悪い例：条件の中で呼ぶと、描画ごとのフックの並びがずれる
function Counter({ enabled }) {
  if (!enabled) {
    return <p>停止中</p>;
  }

  const [count, setCount] = useState(0);
  return <button type="button">{count}</button>;
}
```

- 条件で表示を消す場合：`useState`は常に呼び、返すJSXの方を切り替える

> 参照: [React — useState](https://react.dev/reference/react/useState)

## 更新は次の描画から見える

- `setCount`が変えるもの：次の描画で使う状態。今の描画で読んでいる`count`はそのまま
- イベント処理の途中で`count`を読んでも、画面に出ていた値が返る
- 同じイベント内の複数の`set`：処理が終わってから、まとめて1回の再描画になる

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count); // 画面の値のまま。+1された値ではない
  }

  return (
    <button type="button" onClick={handleClick}>
      {count}
    </button>
  );
}
```

- 更新直後の新しい値が必要なら、変数に計算してから`set`へ渡す
- 画面への反映をイベントの途中で強制する必要は、通常のボタン操作にはない

> 参照: [React — useState: set functions](https://react.dev/reference/react/useState#setstate)

## 前の状態から計算するときは関数を渡す

- `setCount(count + 1)`：この描画の`count`を足した値で置き換える
- 同じイベントで3回呼んでも、3回とも同じ`count`を見る。結果は+1
- `setCount((current) => current + 1)`：待ち行列の直前の値を受け取り、次の値を返す
- 3回呼べば、`0 → 1 → 2 → 3`のように順に適用される
- 更新関数：引数は待ち行列上の直前の状態。戻り値は次の状態。描画以外の処理は入れない

```jsx
// 悪い例：3回とも、この描画のcountに1を足した同じ値になる
function handleClick() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}

// 良い例：それぞれの更新が、直前の結果を受け取る
function handleClick() {
  setCount((current) => current + 1);
  setCount((current) => current + 1);
  setCount((current) => current + 1);
}
```

- 次の値が今の状態に依存しないとき：`setName('佐藤')`のように値を直接渡してよい
- 依存するとき：関数を渡す。クリックの連打や、同じ処理の中での複数更新でずれにくい

> 参照: [React — Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)

## 同じ参照を渡すと再描画が省かれる

- 比較：次の値が今の状態と`Object.is`で同じなら、そのコンポーネントと子の再描画を省く
- 数値や文字列：中身が同じなら同じ値として扱われる
- オブジェクトと配列：中身を書き換えて同じ参照を渡すと、変更なしと判断される

```jsx
// 悪い例：中身を書き換えたあと、同じオブジェクトを渡している
function handleRename(draft) {
  draft.name = '佐藤';
  setUser(draft);
}

// 良い例：変更後の新しいオブジェクトを渡す
function handleRename(draft) {
  setUser({
    ...draft,
    name: '佐藤',
  });
}
```

- 配列の`push`や`splice`も、元の配列を書き換える。`setItems(items)`では画面が更新されない
- 追加は`[...items, nextItem]`、削除は`filter`、一部の変更は`map`で新しい配列を作る

```jsx
function handleToggle(id) {
  setTasks((current) =>
    current.map((task) =>
      task.id === id ? { ...task, done: !task.done } : task
    )
  );
}
```

- 入れ子のオブジェクト：変える階層とその親を、それぞれ新しいオブジェクトにする
- 変えない項目は`...task`でコピーし、変えるプロパティだけ上書きする

```jsx
setProfile((current) => ({
  ...current,
  address: {
    ...current.address,
    city: '大阪',
  },
}));
```

> 参照:
> - [React — useState: set functions](https://react.dev/reference/react/useState#setstate)
> - [React — Updating objects in state](https://react.dev/learn/updating-objects-in-state)
> - [React — Updating arrays in state](https://react.dev/learn/updating-arrays-in-state)

## 初期化に計算が要るとき

- `useState(createTasks())`：描画のたびに`createTasks()`が実行される。使うのは初回の戻り値だけ
- `useState(createTasks)`または`useState(() => createTasks())`：Reactが初期化のときだけ関数を呼ぶ
- 初期化関数：引数は取らない。状態の初期値を返す。描画以外の処理は入れない
- 状態そのものが関数のとき：`useState(() => savedHandler)`のように、もう一段階包む。包まないと初期化関数として呼ばれる

```jsx
// 悪い例：再描画のたびに一覧を作り直す
const [tasks, setTasks] = useState(createTasks());

// 良い例：作成は初期化のときだけ
const [tasks, setTasks] = useState(createTasks);
```

- 開発時のStrict Mode：初期化関数と更新関数を2回呼び、描画以外の処理が混ざっていないかを見る
- 2回目の結果は捨てられる。本番の呼び出し回数は1回
- イベントハンドラー自体は、この確認の対象ではない

> 参照:
> - [React — useState](https://react.dev/reference/react/useState)
> - [React — Strict Mode](https://react.dev/reference/react/StrictMode)

## 状態の分け方

| 値の関係 | 持たせ方 |
|---|---|
| バラバラに変わる | `useState`を分ける。例：入力中の文字と、ダイアログの開閉 |
| 同時に変わる一つのまとまり | オブジェクトを1つの`useState`に入れる。例：氏名と住所 |
| 次の値が条件分岐で何通りにも分かれる | [useReducer](./usereducer.md)を検討する |

- オブジェクトにまとめたからといって、プロパティを直接代入しない
- 子へ渡すのは、今の状態と、更新を伝える関数。子が親の状態を直接書き換えない

## 関連して読むとよいテーマ

- [コンポーネントの作り方 — 関数コンポーネントとprops](./components-and-props.md)
- [リストレンダリングとkey属性の重要性](./list-rendering-and-keys.md)
- [useReducerの使い方 — 複雑な状態管理](./usereducer.md)
- [状態のリフトアップ — 親子間のデータ共有](./lifting-state-up.md)

## まとめ

- `useState`は、現在の状態と次の状態を予約する関数を返す
- 予約した値が見えるのは次の描画から。今の変数は、その描画のスナップショット
- 前の値に依存する更新は、次の値を返す関数を渡す
- オブジェクトと配列は書き換えず、コピーを作って渡す。同じ参照を渡すと再描画が省かれる
- 初期化の計算は関数で渡し、描画のたびに走らせない
