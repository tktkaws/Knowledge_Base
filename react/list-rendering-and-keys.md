# リストレンダリングとkey属性の重要性

## mapで配列をJSXへ変換する

- リストレンダリング：配列の各データを、繰り返し表示する要素へ変換する処理
- `filter()`：表示対象の絞り込み、`map()`：各データからJSXへの変換
- `key`：更新前後の項目をReactが対応付けるための識別子

```jsx
// 良い例：公開済みの記事を、データのID付きで表示
function ArticleList({ articles }) {
  const publishedArticles = articles.filter((article) => article.published);

  return (
    <ul>
      {publishedArticles.map((article) => (
        <li key={article.id}>{article.title}</li>
      ))}
    </ul>
  );
}
```

```jsx
// 悪い例：波括弧を使ったコールバックでreturnを忘れる
const rows = articles.map((article) => {
  <li key={article.id}>{article.title}</li>;
});

// 良い例：ブロック内からJSXを明示的に返す
const rows = articles.map((article) => {
  return <li key={article.id}>{article.title}</li>;
});
```

> 参照: [React — Rendering Lists](https://react.dev/learn/rendering-lists)

## keyに使う値の選び方

- 基本条件：同じ親の兄弟間で一意、同じ項目の存続中は安定した文字列または数値
- 第一候補：データベースやAPIが提供する項目ID
- ローカルデータの候補：項目作成時に発行し、データと一緒に保持するID
- 重複や編集の可能性がある表示名：識別子として不適切

```jsx
// 悪い例：描画のたびに新しい識別子を生成
const rows = articles.map((article) => (
  <li key={Math.random()}>{article.title}</li>
));

// 良い例：描画時はデータに保存済みの識別子を参照
const rows = articles.map((article) => (
  <li key={article.id}>{article.title}</li>
));
```

- `crypto.randomUUID()`も、`key`へ直接書いて描画ごとに呼ぶ使い方は不適切
- 配列の添字を使う`key={index}`：途中への追加・削除・並べ替えで、項目と識別子の対応がずれる原因

> 参照: [React — Rendering Lists: Rules of keys](https://react.dev/learn/rendering-lists#rules-of-keys)

## 添字を使うと入力が別の行へ移る理由

- 以下の例：行ごとに未保存のメモを入力し、ボタンで行順を反転する画面
- `useState`：表示順の配列を保持するためのフック
- `defaultValue`：入力欄の初期値の指定であり、入力中の値を制御する指定とは別物

```jsx
import { useState } from 'react';

const initialTasks = [
  { id: 'task-a', title: '原稿を確認' },
  { id: 'task-b', title: '画像を確認' },
];

export default function TaskList() {
  const [tasks, setTasks] = useState(initialTasks);

  return (
    <>
      <button
        type="button"
        onClick={() => setTasks((current) => [...current].reverse())}
      >
        順序を反転
      </button>
      <ul>
        {tasks.map((task) => (
          <li key={task.id}>
            <label>
              {task.title}のメモ
              <input type="text" defaultValue="" />
            </label>
          </li>
        ))}
      </ul>
    </>
  );
}
```

- 良い例の確認手順：「原稿を確認」のメモへ「確認済み」と入力後、順序を反転
- 期待する結果：「原稿を確認」の行と一緒に移動する入力値
- 悪い例の再現方法：上の`map`部分を以下へ置換し、画面を再読み込みして同じ操作

```jsx
{tasks.map((task, index) => (
  <li key={index}>
    <label>
      {task.title}のメモ
      <input type="text" defaultValue="" />
    </label>
  </li>
))}
```

| 順序反転後 | `key={task.id}` | `key={index}` |
|---|---|---|
| 1行目「画像を確認」 | 空のメモ | 「確認済み」が残るメモ |
| 2行目「原稿を確認」 | 「確認済み」を保持するメモ | 空のメモ |

- 添字の場合：反転後も1行目の識別子は`0`のままであり、その位置の入力欄を再利用するReactの動作
- 安定したIDの場合：同じ親の下で、項目に対応する要素と入力値を保つための手がかり
- この表：公式資料の要素の対応付けと非制御入力の仕様を、上のコードへ当てはめた結果

> 参照:
> - [React — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
> - [React — input: Controlling an input with a state variable](https://react.dev/reference/react-dom/components/input#controlling-an-input-with-a-state-variable)

## 子コンポーネントへ分けた場合のkey

- 指定位置：配列へ直接入る要素・コンポーネント
- `key`：Reactが使用する特別な情報であり、子から`props.key`として参照できない値
- 子でも必要なID：通常のpropsとして別途受け渡し

```jsx
function ArticleRow({ article }) {
  return <li>{article.id}: {article.title}</li>;
}

function ArticleList({ articles }) {
  return (
    <ul>
      {articles.map((article) => (
        <ArticleRow key={article.id} article={article} />
      ))}
    </ul>
  );
}
```

```jsx
// 悪い例：内側のliだけに付けても、配列内のArticleRowにkeyがない状態
function ArticleRow({ article }) {
  return <li key={article.id}>{article.title}</li>;
}

function ArticleList({ articles }) {
  return <ul>{articles.map((article) => <ArticleRow article={article} />)}</ul>;
}
```

> 参照:
> - [React — Rendering Lists: Keeping list items in order with key](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key)
> - [React — Special Props Warning](https://react.dev/warnings/special-props)

## 1項目から複数の要素を返す場合

- `Fragment`：余分なDOM要素を追加せず、複数の要素をまとめる仕組み
- 短縮記法の`<>...</>`：`key`を指定できない書き方
- リストでの指定方法：明示的にインポートした`Fragment`への`key`指定

```jsx
import { Fragment } from 'react';

function Glossary({ terms }) {
  return (
    <dl>
      {terms.map((term) => (
        <Fragment key={term.id}>
          <dt>{term.name}</dt>
          <dd>{term.description}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

> 参照: [React — Fragment: Rendering a list of Fragments](https://react.dev/reference/react/Fragment#rendering-a-list-of-fragments)

## useIdとkeyの役割の違い

| 値 | 主な役割 | 指定例 |
|---|---|---|
| データのID | リスト内の項目の識別 | `key={task.id}` |
| `useId()`の戻り値 | ラベルと入力欄などの関連付け | `id={inputId}`と`htmlFor={inputId}` |

- `useId()`：リストの`key`を生成する用途では使用不可
- フックの呼び出し位置：コンポーネントまたはカスタムフックのトップレベル
- `map`のコールバック内での`useId()`呼び出し：フックのルール違反

> 参照: [React — useId: Caveats](https://react.dev/reference/react/useId#caveats)

## 安定したkeyでもstateが消える場合

- 同じ親の下で同じ型と`key`を保つ並べ替え：stateを保持できるケース
- 絞り込みで行そのものを描画対象から除外：アンマウントによる、その行のローカルstateの破棄
- 同じ`key`で後から再表示：以前のstateを復元するキャッシュ機能ではない仕組み
- 親やコンポーネントの型の変更：`key`が同じでもstateがリセットされるケース
- 非表示期間にも下書きを残す設計：存続する親のstateなどへ、項目IDとともに保存する方法

> 参照: [React — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
