# childrenプロパティとコンポジションパターン

## childrenはタグの中身

- `children`：開始タグと終了タグのあいだに書いた内容が渡るprop
- 受け取る側：中身の種類を知らなくてよい。枠、余白、見出しの位置だけを担当する
- 公式ドキュメントのたとえ：親が任意のJSXで埋める穴
- 入り得る値：文字列、数値、要素、複数の要素、何も書かないときの`undefined`
- 描画結果：`null`、`undefined`、`false`はDOMに出ない。数値の`0`は文字として出る

```jsx
function Panel({ children }) {
  return <section className="panel">{children}</section>;
}

export default function NoticePage() {
  return (
    <Panel>
      <h2>メンテナンス</h2>
      <p>12月8日 2:00から1時間、停止します。</p>
    </Panel>
  );
}
```

```jsx
// 悪い例：文言まで枠のコンポーネントが知っている
function MaintenancePanel() {
  return (
    <section className="panel">
      <h2>メンテナンス</h2>
      <p>12月8日 2:00から1時間、停止します。</p>
    </section>
  );
}
```

- 画面ごとに文面が変わる枠：中身は`children`へ出す
- 見出しの要素を枠側で固定したい場合：`title`をpropにし、本文だけを`children`にする

```jsx
function Panel({ title, children }) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      {children}
    </section>
  );
}
```

> 参照: [React — Passing Props to a Component: Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)

## コンポジションは部品の組み合わせ

- コンポジション：完成した部品を組み合わせて画面を作る考え方
- 差分の表し方：共通部品を別コンポーネントから呼び、propsとJSXを渡す
- `Panel`を継承した`MaintenancePanel`クラスは作らない
- `children`（小文字）：通常のprop。公式ドキュメントは、この使い方を勧めている
- `Children`（大文字）：`react`からimportし、渡された子を分解・変換するAPI。小文字の`children`とは別物

```jsx
function MaintenanceNotice() {
  return (
    <Panel title="メンテナンス">
      <p>12月8日 2:00から1時間、停止します。</p>
    </Panel>
  );
}
```

- `MaintenanceNotice`が知っていること：この告知の見出しと本文
- `Panel`が知っていること：見出しを`h2`にし、本文をその下へ置くこと

> 参照: [React — Children: Alternatives](https://react.dev/reference/react/Children#alternatives)

## 穴が複数あるときは名前を付ける

- 領域の役割が決まっているとき：`sidebar`や`footer`のように、JSXを名前付きのpropで渡す
- 並び順で役割を決める書き方：間に要素を足しただけで、表示先がずれる

```jsx
function Split({ sidebar, children }) {
  return (
    <div className="split">
      <aside>{sidebar}</aside>
      <div className="split-main">{children}</div>
    </div>
  );
}

export default function DocsPage() {
  return (
    <Split sidebar={<nav>目次</nav>}>
      <h1>導入</h1>
      <p>最初に読むページです。</p>
    </Split>
  );
}
```

```jsx
// 悪い例：0番目をサイドバー、1番目を本文と決める
import { Children } from 'react';

function Split({ children }) {
  const items = Children.toArray(children);

  return (
    <div className="split">
      <aside>{items[0]}</aside>
      <div className="split-main">{items[1]}</div>
    </div>
  );
}
```

- 名前付きprop：呼び出し側で、どのJSXがどの領域か読める
- `children`：そのコンポーネントの主な中身が一つに決まるときに使う

> 参照: [React — Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)

## 子を包み直す処理は壊れやすい

- `Children.map`が見る範囲：直下に書かれたJSXだけ
- カスタムコンポーネントの中身：展開されたあとの要素までは見えない
- `<MoreRows />`を渡した場合：中の行が複数でも、`Children.map`からは子が1件に見える
- 包む単位を部品として公開し、呼び出し側が組み合わせる方が、途中で部品を増やしても崩れない

```jsx
// 悪い例：直下の子を、描画結果に関係なく1行ずつ包む
import { Children } from 'react';

function RowList({ children }) {
  return (
    <div>
      {Children.map(children, (child) => (
        <div className="row">{child}</div>
      ))}
    </div>
  );
}
```

```jsx
// 良い例：行の枠はRowが担当し、一覧は並べるだけ
function Row({ children }) {
  return <div className="row">{children}</div>;
}

function RowList({ children }) {
  return <div className="rows">{children}</div>;
}

export default function Tasks() {
  return (
    <RowList>
      <Row>原稿を確認</Row>
      <Row>画像を確認</Row>
    </RowList>
  );
}
```

- 項目にIDや見出しなどの付帯情報が要る場合：JSXを分解せず、データの配列を渡す
- 配列の各要素からJSXを作る処理：`key`の付け方はリストレンダリングの記事で扱う
- 子要素へ後からpropsを注入する`cloneElement`：子の形に依存するため、必要な値は呼び出し側のpropで渡す

```jsx
const tabs = [
  { id: 'overview', header: '概要', content: <p>最初に読む説明です。</p> },
  { id: 'price', header: '料金', content: <p>月額980円からです。</p> },
];

function TabList({ tabs }) {
  return (
    <div>
      {tabs.map((tab) => (
        <section key={tab.id}>
          <h2>{tab.header}</h2>
          {tab.content}
        </section>
      ))}
    </div>
  );
}
```

- `content`にJSXを入れてよい。渡す時点で中身が決まっている
- 選択中のタブだけを出す実装では、見出しと本文の対応を同じオブジェクトに残す

> 参照: [React — Children](https://react.dev/reference/react/Children)

## どの形で渡すか

| 渡したいもの | 形 | 例 |
|---|---|---|
| 枠の主な中身が一つ | `children` | パネルの本文 |
| 役割の違う領域が複数 | 名前付きのJSX prop | `sidebar`と本文 |
| 同じ形の項目が繰り返す | データの配列 | `{ id, header, content }` |
| 文字列や数値だけの設定 | 通常のprop | `title="メンテナンス"` |

- 子が関数の場合：呼び出してから描画する形になる。詳細はRender Propsの記事で扱う
- TypeScriptでの`children`の型：`ReactNode`。要素、文字列、数値、配列、`null`などを含められる

```tsx
import type { ReactNode } from 'react';

type PanelProps = {
  title: string;
  children: ReactNode;
};

function Panel({ title, children }: PanelProps) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      {children}
    </section>
  );
}
```

> 参照: [React — Passing JSX as children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)

## 関連して読むとよいテーマ

- [コンポーネントの作り方 — 関数コンポーネントとprops](./components-and-props.md)
- [条件付きレンダリングのパターン](./conditional-rendering.md)
- [リストレンダリングとkey属性の重要性](./list-rendering-and-keys.md)
- Render Propsパターン — 子を関数として渡す形（チェックリスト上の別テーマ）

## まとめ

- タグの中に書いたJSXは`children`として渡る。枠のコンポーネントは中身の種類を知らなくてよい
- 画面ごとの差分は、共通部品を別コンポーネントから呼んで渡す
- 領域が複数なら、並び順ではなく名前付きのpropでJSXを渡す
- `Children.map`は直下のJSXしか見ない。包む単位は部品として公開するか、データの配列で渡す
- 小文字の`children`は通常のprop。大文字の`Children`は、子を分解するための別API
