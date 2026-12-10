# useReducerの使い方 — 複雑な状態管理

## useReducerとは

- `useReducer`：次の状態の計算を、コンポーネントの外の関数へまとめるフック
- 戻り値：現在の状態と、`dispatch`の組。`[state, dispatch]`
- `reducer`：`(state, action) => 次の状態`。今の状態と、起きたことを受け取る
- `action`：利用者が何をしたかを表す値。慣例は`{ type: 'added', id }`のようなオブジェクト
- `dispatch`：その`action`を渡して、次の描画を予約する関数。描画ごとに同じ関数
- 呼び出し位置：コンポーネントのトップレベル。条件分岐やループの中では呼ばない
- 見えるタイミング：`useState`と同じで、次の描画から。今の描画の`state`は変わらない

```jsx
import { useReducer } from 'react';

function counterReducer(state, action) {
  switch (action.type) {
    case 'incremented': {
      return { count: state.count + 1 };
    }
    default: {
      throw Error('未知のaction: ' + action.type);
    }
  }
}

export default function Counter() {
  const [state, dispatch] = useReducer(counterReducer, { count: 0 });

  return (
    <button type="button" onClick={() => dispatch({ type: 'incremented' })}>
      {state.count}回押した
    </button>
  );
}
```

- `type`の名前：起きたことを過去形で書く。`incremented`、`added`、`changed_draft`
- 知らない`type`：`throw`して、書き間違いをその場で止める
- `reducer`が読んでよいもの：引数の`state`と`action`。コンポーネントのpropsは、必要なものだけ`action`に載せる

> 参照: [React — useReducer](https://react.dev/reference/react/useReducer)

## イベントは起きたことだけを渡す

- イベントハンドラーの役割：入力値を読み、`dispatch`する
- 次の配列やオブジェクトの組み立て：`reducer`に置く
- 同じ更新が複数のボタンから起きるとき：計算をハンドラーごとにコピーしない

```jsx
function tasksReducer(state, action) {
  switch (action.type) {
    case 'changed_draft': {
      return { ...state, draft: action.nextDraft };
    }
    case 'added': {
      const title = state.draft.trim();
      if (title === '') {
        return state;
      }
      return {
        draft: '',
        tasks: [
          { id: action.id, title, done: false },
          ...state.tasks,
        ],
      };
    }
    case 'toggled': {
      return {
        ...state,
        tasks: state.tasks.map((task) =>
          task.id === action.id ? { ...task, done: !task.done } : task
        ),
      };
    }
    default: {
      throw Error('未知のaction: ' + action.type);
    }
  }
}

export default function TaskEditor() {
  const [state, dispatch] = useReducer(tasksReducer, {
    draft: '',
    tasks: [],
  });

  function handleAdd() {
    dispatch({ type: 'added', id: crypto.randomUUID() });
  }

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        handleAdd();
      }}
    >
      <input
        value={state.draft}
        onChange={(event) =>
          dispatch({ type: 'changed_draft', nextDraft: event.target.value })
        }
      />
      <button type="submit">追加</button>
      <ul>
        {state.tasks.map((task) => (
          <li key={task.id}>
            <label>
              <input
                type="checkbox"
                checked={task.done}
                onChange={() => dispatch({ type: 'toggled', id: task.id })}
              />
              {task.title}
            </label>
          </li>
        ))}
      </ul>
    </form>
  );
}
```

```jsx
// 悪い例：追加の条件と配列のコピーが、クリック処理の中に散らばる
function handleAdd() {
  const title = draft.trim();
  if (title === '') {
    return;
  }
  setTasks([{ id: crypto.randomUUID(), title, done: false }, ...tasks]);
  setDraft('');
}
```

- 空の下書きで`added`したとき：同じ`state`を返す。`Object.is`で同じ参照なら、再描画は省かれる
- 新しいIDの発行：イベント側。`reducer`の中で描画のたびにIDを作らない

> 参照: [React — Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)

## 状態は書き換えず、次のオブジェクトを返す

- `reducer`の戻り値：次の状態そのもの。元のオブジェクトのプロパティを代入しない
- 同じ参照を返すと、変更なしとして再描画が省かれる
- 開発時のStrict Mode：`reducer`と初期化関数を2回呼ぶ。配列への`push`は、項目が二重に増えて気づける
- 2回目の結果は捨てられる。本番の呼び出し回数は1回
- 通信や保存：`reducer`には入れない。イベントハンドラー側に残す

```jsx
// 悪い例：完了フラグを書き換えて、同じstateを返している
function tasksReducer(state, action) {
  switch (action.type) {
    case 'toggled': {
      const task = state.tasks.find((item) => item.id === action.id);
      task.done = !task.done;
      return state;
    }
    default: {
      throw Error('未知のaction: ' + action.type);
    }
  }
}
```

```jsx
// 良い例：対象だけを新しいオブジェクトにし、配列も新しくする
case 'toggled': {
  return {
    ...state,
    tasks: state.tasks.map((task) =>
      task.id === action.id ? { ...task, done: !task.done } : task
    ),
  };
}
```

> 参照: [React — useReducer: I've dispatched an action, but the screen doesn't update](https://react.dev/reference/react/useReducer)

## 初期化に計算が要るとき

- 第2引数：初期状態、または初期化関数へ渡す材料
- 第3引数：初期化関数そのもの。Reactが初期化のときだけ呼ぶ
- `createInitialState(owner)`を第2引数に書くと、描画のたびに関数が実行される。使うのは初回の戻り値だけ

```jsx
function createInitialState(owner) {
  return {
    draft: '',
    tasks: [
      { id: 'welcome', title: `${owner}さんの最初のタスク`, done: false },
    ],
  };
}

function TaskEditor({ owner }) {
  const [state, dispatch] = useReducer(
    tasksReducer,
    owner,
    createInitialState
  );
  // ...
}
```

```jsx
// 悪い例：再描画のたびに初期一覧を作り直す
const [state, dispatch] = useReducer(tasksReducer, createInitialState(owner));
```

- 材料が不要な初期化：第2引数は`null`、第3引数に関数を渡す
- 初期化関数：引数から状態を返すだけ。通信や保存は入れない

> 参照: [React — useReducer: Avoiding recreating the initial state](https://react.dev/reference/react/useReducer#avoiding-recreating-the-initial-state)

## useStateとの使い分け

| 見ているもの | `useState` | `useReducer` |
|---|---|---|
| コード量 | 更新が少ないうちは短い | `reducer`と`action`の分、最初は増える |
| 読みやすさ | 代入が単純なときに読みやすい | 「何が起きたか」と「どう計算するか」を分けられる |
| 不具合の追い方 | どの`set`が間違えたかは、呼び出し元を探す | `action`を見れば理由が残り、計算の間違いは`reducer`に集まる |
| テスト | コンポーネントごと | 純粋関数なので、状態と`action`だけで次の状態を確認できる |

- 公式の位置づけ：更新の誤りが多いコンポーネントに構造を足すための選択肢。すべてを`useReducer`にしなくてよい
- 同じコンポーネントに、`useState`と`useReducer`を混ぜてよい
- 両者は置き換えられる。分岐が増えた`useState`を、あとから`reducer`へ移してよい
- 好みで選んでよい、とドキュメントにも書かれている。分岐が読みにくくなったときが目安

> 参照: [React — Extracting State Logic into a Reducer: Comparing useState and useReducer](https://react.dev/learn/extracting-state-logic-into-a-reducer#comparing-usestate-and-usereducer)

## 関連して読むとよいテーマ

- [useStateの基本と状態更新のルール](./usestate-basics.md)
- [リストレンダリングとkey属性の重要性](./list-rendering-and-keys.md)
- [状態のリフトアップ — 親子間のデータ共有](./lifting-state-up.md)

## まとめ

- `useReducer`は、今の状態と`action`から次の状態を計算する関数を、コンポーネントの外に置く
- イベントは`dispatch({ type })`で起きたことだけを渡し、配列やオブジェクトの組み立ては`reducer`に寄せる
- 戻り値は新しいオブジェクトや配列。元の状態を書き換えて同じ参照を返すと、再描画が省かれる
- 初期化の計算は第3引数の関数に渡し、描画のたびに走らせない
- 更新が単純な間は`useState`のままでよい。分岐が増えてから移す
