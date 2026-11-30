# JSXの仕組み — なぜHTMLっぽく書けるのか

## JSXとは

JSXは、JavaScriptファイルの中へHTMLに似たマークアップを書ける構文拡張。Reactでは、コンポーネントが表示したいUIを記述するために使う。

```jsx
export default function Greeting() {
  return <h1 className="greeting">こんにちは</h1>;
}
```

見た目はHTMLに近いが、次の点が重要。

- JSXはHTMLそのものではない
- JSXは文字列でもない
- JSXはReactだけの必須機能ではなく、Reactとは別の構文拡張
- ブラウザは通常、JSXをそのまま実行できない
- ビルドツールがJSXをJavaScriptへ変換する
- 変換結果から作られるReact要素は、DOMノードではなくUIの説明
- JSXは省略でき、`createElement`などで同じReact要素を作れる

React公式ドキュメントも、JSXとReactは別のものであり、JSXはJavaScriptの構文拡張、ReactはJavaScriptライブラリだと説明している。

> 参照:
> - [React — Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
> - [React — createElement](https://react.dev/reference/react/createElement)

## なぜJavaScriptの中にマークアップを書くのか

従来のWeb制作では、HTML、CSS、JavaScriptを役割ごとのファイルへ分ける考え方が一般的だった。

```html
<button id="favorite-button">お気に入りに追加</button>
```

```js
const button = document.querySelector('#favorite-button');

button.addEventListener('click', () => {
  // 状態を変更してDOMを書き換える
});
```

Reactでは、ボタンの見た目と、その表示を決めるロジックを一つのコンポーネントへまとめる。

```jsx
function FavoriteButton({ isFavorite, onToggle }) {
  return (
    <button
      type="button"
      aria-pressed={isFavorite}
      onClick={onToggle}
    >
      {isFavorite ? 'お気に入りから削除' : 'お気に入りに追加'}
    </button>
  );
}
```

HTMLとJavaScriptを無関係に混ぜているのではない。表示と振る舞いが同じ状態に依存するため、変更理由が近いものをコンポーネントとしてまとめている。

- 表示文言は`isFavorite`で変わる
- `aria-pressed`も同じ状態から決まる
- クリック時の処理は`onToggle`として渡される
- UIの構造と状態の対応を一か所で確認できる

一方、無関係なUIまで一つの巨大なコンポーネントへ詰め込む理由にはならない。JSXを使っても、責務に応じてコンポーネントを分ける。

## JSXはJavaScriptへ変換される

次のJSXを考える。

```jsx
const heading = <h1 className="title">こんにちは</h1>;
```

概念的には、次のようにReact要素を作るJavaScriptへ変換される。

```js
import { createElement } from 'react';

const heading = createElement(
  'h1',
  { className: 'title' },
  'こんにちは',
);
```

現在の一般的なツールチェーンでは、自動JSXランタイムによって、次のようなコードへ変換される場合がある。

```js
import { jsx as _jsx } from 'react/jsx-runtime';

const heading = _jsx('h1', {
  className: 'title',
  children: 'こんにちは',
});
```

実際の出力は、Babel、TypeScript、SWC、esbuild、使用するフレームワーク、開発・本番モードによって異なる。生成コードを暗記する必要はない。

理解すべき対応は次のとおり。

| JSX | React要素で表す内容 |
|---|---|
| `<h1>` | 要素の種類は組み込みの`h1` |
| `className="title"` | `className`というプロパティ |
| `こんにちは` | 子要素となる文字列 |
| `<Greeting />` | `Greeting`コンポーネントを使う指示 |

JSXを変換することと、画面へ描画することは別の段階。JSXからReact要素を作っただけでは、まだDOMノードは作られない。

## React要素はUIの説明

次のコードで`card`へ入るのは、実際の`article` DOM要素ではない。

```jsx
const card = (
  <article className="card">
    <h2>JSX入門</h2>
    <p>JSXの変換と基本ルールを学びます。</p>
  </article>
);
```

簡略化すると、React要素は次のような情報を持つオブジェクトとして考えられる。

```js
{
  type: 'article',
  props: {
    className: 'card',
    children: [
      { type: 'h2', props: { children: 'JSX入門' } },
      {
        type: 'p',
        props: { children: 'JSXの変換と基本ルールを学びます。' },
      },
    ],
  },
}
```

これは説明用に単純化した形。内部プロパティへ依存したり、作成後のReact要素や`props`を書き換えたりしない。

Reactはこの説明を受け取り、前回の結果なども考慮しながら必要な表示を処理する。DOMを直接作る命令をJSXへ一つずつ書くのではなく、「現在の状態ならUIはこの形」と宣言する。

## JSXの基本ルール

### 1. 一つのルート要素を返す

次のコードは、同じ階層に二つのルート要素があるため、そのままでは返せない。

```jsx
// エラー
function Profile() {
  return (
    <h1>プロフィール</h1>
    <p>フロントエンドエンジニア</p>
  );
}
```

親要素で包む。

```jsx
function Profile() {
  return (
    <section>
      <h1>プロフィール</h1>
      <p>フロントエンドエンジニア</p>
    </section>
  );
}
```

レイアウトや意味のための要素を追加したくない場合はFragmentを使う。

```jsx
function Profile() {
  return (
    <>
      <h1>プロフィール</h1>
      <p>フロントエンドエンジニア</p>
    </>
  );
}
```

`<>...</>`は短縮記法。ブラウザのDOMに余分な要素を追加せず、複数の子をまとめられる。

### 2. すべてのタグを閉じる

HTMLでは終了タグを省略できる場合があるが、JSXでは明示的に閉じる。

```jsx
// エラー
<img src="/avatar.png" alt="山田太郎" >
<br>
<li>項目
```

```jsx
// 正しい
<img src="/avatar.png" alt="山田太郎" />
<br />
<li>項目</li>
```

子を持たない要素は`/>`で自己終了させる。HTMLでvoid要素ではない独自コンポーネントも、子がなければ同じ書き方ができる。

```jsx
<Avatar />
```

### 3. タグを正しく入れ子にする

開始した順序と逆の順序で閉じる。

```jsx
// エラー
<p>
  <strong>重要
</p>
  </strong>
```

```jsx
// 正しい
<p>
  <strong>重要</strong>
</p>
```

構文として閉じられていても、HTMLのコンテンツモデルとして不正な入れ子は避ける。たとえば`button`の中へ別の`button`を置かない。

### 4. 多くの属性名はcamelCaseで書く

JSXのプロパティ名はJavaScriptオブジェクトのキーになる。多くのDOMプロパティはcamelCaseで記述する。

| HTML | JSX |
|---|---|
| `class` | `className` |
| `for` | `htmlFor` |
| `tabindex` | `tabIndex` |
| `readonly` | `readOnly` |
| `maxlength` | `maxLength` |
| `stroke-width` | `strokeWidth` |

```jsx
function SearchField() {
  return (
    <div className="field">
      <label htmlFor="site-search">サイト内検索</label>
      <input
        id="site-search"
        name="query"
        type="search"
        maxLength={100}
      />
    </div>
  );
}
```

`aria-*`と`data-*`は、HTMLと同じハイフン付きの名前を使う。

```jsx
<button
  type="button"
  aria-expanded={isOpen}
  aria-controls="navigation"
  data-state={isOpen ? 'open' : 'closed'}
>
  メニュー
</button>
```

すべてを機械的にcamelCaseへ変えない。利用できるプロパティはReact DOMのリファレンスで確認する。

> 参照: [React — Common components](https://react.dev/reference/react-dom/components/common)

## 波括弧でJavaScriptの式を埋め込む

JSX内の`{}`は、JavaScriptの式へ戻るために使う。

```jsx
function UserCard() {
  const user = {
    name: '山田太郎',
    imageUrl: '/users/yamada.jpg',
  };

  return (
    <article>
      <img src={user.imageUrl} alt="" />
      <h2>{user.name}</h2>
      <p>{user.name.length}文字の名前です。</p>
    </article>
  );
}
```

### 引用符と波括弧の違い

```jsx
const imageUrl = '/images/profile.jpg';

// 文字列「imageUrl」を渡す
<img src="imageUrl" alt="" />

// 変数imageUrlの値を渡す
<img src={imageUrl} alt="" />

// 文字列「{imageUrl}」を渡す
<img src="{imageUrl}" alt="" />
```

固定文字列は引用符、JavaScriptとして評価する値は波括弧を使う。

### 埋め込めるもの

`{}`の中には式を書ける。

```jsx
<p>{user.name}</p>
<p>{price * quantity}円</p>
<p>{formatDate(publishedAt)}</p>
<p>{isLoggedIn ? 'ログイン中' : '未ログイン'}</p>
<button disabled={!canSubmit}>送信</button>
```

変数参照、プロパティアクセス、計算、関数呼び出し、条件演算子などは値を返す式。

`if`、`for`、`switch`、変数宣言は文であり、JSXの波括弧へそのまま書けない。

```jsx
// エラー
<p>{if (isLoggedIn) 'ログイン中'}</p>
```

分岐が複雑なら、JSXを返す前にJavaScriptとして処理する。

```jsx
function LoginStatus({ isLoggedIn }) {
  let message;

  if (isLoggedIn) {
    message = 'ログイン中';
  } else {
    message = '未ログイン';
  }

  return <p>{message}</p>;
}
```

> 参照: [React — JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)

## JSXの子として表示できる値

```jsx
function Example() {
  const count = 3;
  const label = '通知';
  const element = <strong>重要</strong>;

  return (
    <div>
      <p>{label}</p>
      <p>{count}</p>
      <p>{element}</p>
    </div>
  );
}
```

主に次の値を子として扱える。

| 値 | 表示 |
|---|---|
| 文字列 | テキストとして表示 |
| 数値 | テキストとして表示 |
| React要素 | 要素として処理 |
| React要素などの配列 | 順番に処理 |
| `null` / `undefined` | 何も表示しない |
| `true` / `false` | 何も表示しない |

通常のオブジェクトをそのまま子にするとエラーになる。

```jsx
const user = { name: '山田太郎' };

// エラー: オブジェクト自体はReactの子にできない
<p>{user}</p>

// 表示したいプロパティを指定する
<p>{user.name}</p>
```

デバッグ目的でオブジェクト全体を確認するなら、文字列へ変換できる。

```jsx
<pre>{JSON.stringify(user, null, 2)}</pre>
```

利用者向けUIでは、データ構造をそのまま出さず、分かる形へ整える。

### `0`は表示される

`false`は表示されないが、`0`は数値として表示される。

```jsx
const items = [];

// 「0」が表示される
<div>{items.length && <ItemList items={items} />}</div>
```

条件を真偽値へ変換する。

```jsx
<div>{items.length > 0 && <ItemList items={items} />}</div>
```

## JSX内でオブジェクトを渡す

`style`にはJavaScriptオブジェクトを渡す。

```jsx
const theme = {
  backgroundColor: '#111827',
  color: '#ffffff',
};

function Banner() {
  return <aside style={theme}>メンテナンスのお知らせ</aside>;
}
```

オブジェクトリテラルを直接書くと、波括弧が二重に見える。

```jsx
<aside
  style={{
    backgroundColor: '#111827',
    color: '#ffffff',
  }}
>
  メンテナンスのお知らせ
</aside>
```

これはJSX専用の「二重波括弧」という構文ではない。

- 外側の`{}`: JSXからJavaScriptの式へ入る
- 内側の`{}`: JavaScriptのオブジェクトリテラル

CSSプロパティ名も、原則としてcamelCaseで書く。

```jsx
// CSS: background-color
// JSXのstyle: backgroundColor
<div style={{ backgroundColor: 'navy' }} />
```

静的なスタイルをすべて`style`へ移す必要はない。再利用する見た目はCSSクラスなどで管理し、値を動的に計算する場合に`style`を検討する。

## イベントハンドラは関数として渡す

HTMLのインラインイベント属性のような文字列ではなく、JavaScript関数を渡す。

```jsx
function SaveButton() {
  function handleClick() {
    console.log('保存しました');
  }

  return (
    <button type="button" onClick={handleClick}>
      保存
    </button>
  );
}
```

次の違いに注意する。

```jsx
// クリック時に関数を呼ぶ
<button onClick={handleClick}>保存</button>

// レンダリング中に呼び出して戻り値を渡してしまう
<button onClick={handleClick()}>保存</button>
```

引数が必要なら関数で包む。

```jsx
<button onClick={() => deleteItem(item.id)}>
  削除
</button>
```

イベント名は`onClick`、`onChange`のようなcamelCase。イベント処理の詳細は、状態管理やフォームの記事で扱う。

## 組み込み要素とコンポーネントを区別する

小文字で始まるタグは、HTMLなどの組み込み要素として扱われる。

```jsx
<article />
<button />
<input />
```

大文字で始まるタグは、JavaScriptのコンポーネントとして扱われる。

```jsx
function ArticleCard() {
  return <article>記事</article>;
}

export default function Page() {
  return <ArticleCard />;
}
```

小文字でコンポーネントを定義すると、変数ではなく未知のHTMLタグとして解釈される。

```jsx
function articleCard() {
  return <article>記事</article>;
}

// articleCard関数を呼ぶ指示にはならない
<articleCard />
```

コンポーネント名は大文字で始める。

変換後の要素タイプも異なる。

```js
createElement('article', null);   // 組み込み要素は文字列
createElement(ArticleCard, null); // コンポーネントは関数などの参照
```

## propsと子要素

JSXタグに書いた値は、コンポーネントへpropsとして渡される。

```jsx
function Avatar({ src, alt, size }) {
  return (
    <img
      src={src}
      alt={alt}
      width={size}
      height={size}
    />
  );
}

<Avatar
  src="/users/yamada.jpg"
  alt="山田太郎"
  size={80}
/>
```

引用符で囲んだ`"80"`は文字列、`{80}`は数値。

タグの間に書いた内容は、通常`children`というpropになる。

```jsx
function Notice({ children }) {
  return <aside className="notice">{children}</aside>;
}

<Notice>
  <strong>重要:</strong> 12月1日にメンテナンスを実施します。
</Notice>
```

propsの設計と受け取り方は、次の「コンポーネントの作り方」の記事で詳しく扱う。

## propのスプレッド構文

オブジェクトのプロパティをまとめて渡せる。

```jsx
const imageProps = {
  src: '/products/keyboard.jpg',
  alt: '黒いメカニカルキーボード',
  width: 640,
  height: 360,
};

<img {...imageProps} />
```

便利だが、何が渡るか分からないオブジェクトを無条件にDOM要素へ展開しない。

```jsx
// 避ける: 内部用の値や不明なイベントまでDOMへ渡り得る
function Button(props) {
  return <button {...props} />;
}
```

必要な値を明示する。

```jsx
function Button({ type = 'button', className, onClick, children }) {
  return (
    <button
      type={type}
      className={className}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

同じpropを複数回指定した場合は、後にある値が上書きする。

```jsx
const props = { type: 'submit' };

<button {...props} type="button">保存</button>
// 最後のtype="button"が使われる
```

## JSXのコメント

タグの子としてコメントを書く場合は、波括弧の中にJavaScriptのブロックコメントを書く。

```jsx
function Page() {
  return (
    <main>
      {/* ページごとに一つの主見出し */}
      <h1>ダッシュボード</h1>
    </main>
  );
}
```

属性の間では通常のJavaScriptコメントを置ける場合もあるが、読みやすさを優先する。

```jsx
const button = (
  <button
    // フォーム送信を避ける
    type="button"
  >
    開く
  </button>
);
```

HTMLコメントの`<!-- -->`をJSXの子として書かない。

## 改行と自動セミコロン挿入に注意する

`return`の直後で改行すると、JavaScriptがそこで文を終了したと解釈する。

```jsx
// 何も返さない
function Greeting() {
  return
    <h1>こんにちは</h1>;
}
```

JSXが複数行なら、開始の丸括弧を`return`と同じ行に置く。

```jsx
function Greeting() {
  return (
    <h1>こんにちは</h1>
  );
}
```

丸括弧はJSX専用構文ではない。複数行の式を読みやすくまとめ、意図しない自動セミコロン挿入を防いでいる。

## JSXとHTMLの出力は同じとは限らない

JSXでは`className`と書いても、最終的なDOMではHTMLの`class`属性になる。

```jsx
<button className="primary" disabled={true}>
  送信中
</button>
```

ブラウザの開発者ツールでは、概ね次のようなDOMとして見える。

```html
<button class="primary" disabled>
  送信中
</button>
```

JSXのプロパティはReactへ渡す入力であり、出力されるHTML属性の文字列表現そのものではない。

### 真偽値の属性

```jsx
<button disabled={isSubmitting}>送信</button>
<input required />
```

値を書かないpropは`true`として扱われる。

```jsx
<input required />
// required={true}と同じ
```

真偽値を文字列で渡さない。

```jsx
// 意図が曖昧になる
<button disabled="false">送信</button>

// 真偽値を渡す
<button disabled={false}>送信</button>
```

## JSXは値をテキストとして扱う

通常の波括弧で文字列を表示すると、Reactはその値をテキストとして扱う。

```jsx
const userInput = '<img src=x onerror=alert(1)>';

function Preview() {
  return <p>{userInput}</p>;
}
```

この文字列はHTML要素として解釈させる目的ではなく、テキストとして表示される。テンプレート文字列でHTMLを組み立てて`innerHTML`へ渡す方法とは異なる。

ただし、URL、CSS、リンク先、サーバー処理など、値を使う場所に応じた安全対策は別途必要。JSXを使うだけですべての脆弱性を防げるわけではない。

### `dangerouslySetInnerHTML`は例外

```jsx
const markup = { __html: trustedAndSanitizedHtml };

function ArticleBody() {
  return <div dangerouslySetInnerHTML={markup} />;
}
```

`dangerouslySetInnerHTML`は、生のHTMLをDOMへ設定するための明示的なエスケープハッチ。信頼できず、適切にサニタイズされていない値を渡すとXSSにつながる。

- 通常のJSXで表現できないか先に検討する
- ユーザー入力や外部CMSのHTMLを無条件に渡さない
- 信頼境界とサニタイズ処理を明確にする
- `children`と`dangerouslySetInnerHTML`を同時に渡さない
- 生成箇所の近くで`{ __html: ... }`を作り、安全性を追跡しやすくする

> 参照: [React — Dangerously setting the inner HTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)

## JSXでもセマンティックHTMLを使う

JSXだからといって、すべてを`div`と`onClick`で作る必要はない。最終的にブラウザへ出力する要素の意味は、通常のHTMLと同じように重要。

```jsx
// 避ける: 標準のボタンの意味と操作がない
<div className="button" onClick={handleSave}>
  保存
</div>
```

```jsx
// 推奨
<button type="button" onClick={handleSave}>
  保存
</button>
```

フォームのラベルも、画面上で近くに置くだけでなく関連付ける。

```jsx
function EmailField() {
  return (
    <div>
      <label htmlFor="email">メールアドレス</label>
      <input
        id="email"
        name="email"
        type="email"
        autoComplete="email"
      />
    </div>
  );
}
```

JSXの構文が正しいことと、HTMLの意味やアクセシビリティが正しいことは別の確認項目。

- 見出し階層を保つ
- ページ移動は`a href`、操作は`button`を使う
- 画像に目的に合った`alt`を指定する
- 入力欄に見える`label`を関連付ける
- ネイティブHTMLで表せる意味を不要なARIAで再実装しない
- `aria-*`の値と実際の状態を一致させる

## `.jsx`と`.tsx`

JSXを含むファイルに使う拡張子は、ツールチェーンによって異なる。

| 拡張子 | 一般的な内容 |
|---|---|
| `.js` | JavaScript。設定によってJSXも扱える |
| `.jsx` | JSXを含むJavaScriptであることを明示 |
| `.ts` | TypeScript。通常はJSXを含めない |
| `.tsx` | JSXを含むTypeScript |

Vite、Next.js、各種ビルドツールの設定に従う。TypeScriptでJSXを書く場合は`.tsx`を使う。

```tsx
type GreetingProps = {
  name: string;
};

function Greeting({ name }: GreetingProps) {
  return <p>こんにちは、{name}さん</p>;
}
```

JSXはブラウザの標準JavaScript構文ではないため、単純な`<script src="app.jsx">`として配信しても通常は実行できない。開発サーバーやビルド処理が変換を担当する。

## よくあるエラー

### 隣接する要素をそのまま返す

一つの親要素またはFragmentでまとめる。

### タグを閉じていない

`img`、`input`、`br`も`/>`で閉じ、通常要素には終了タグを書く。

### `class`や`for`を使う

React DOMでは`className`と`htmlFor`を使う。

### コンポーネント名が小文字

独自コンポーネントは大文字で始める。小文字は組み込み要素として扱われる。

### 波括弧内に`if`を書く

波括弧には式を書く。複雑な条件は`return`より前で処理する。

### オブジェクトをそのまま表示する

表示したいプロパティを選ぶ。デバッグなら`JSON.stringify`で文字列へ変換する。

### `onClick={handleClick()}`と書く

イベント時ではなくレンダリング中に呼ばれる。通常は`onClick={handleClick}`と関数を渡す。

### `return`の直後で改行する

何も返さない関数になる。`return (`を同じ行に書く。

### HTML文字列をJSXへ直接書けば要素になると思う

文字列はテキスト。生HTMLの挿入は別の危険な操作であり、必要性と安全性を確認する。

### JSXの見た目だけを確認する

ブラウザに生成されたDOM、アクセシビリティツリー、イベント動作も確認する。

## 確認用チェックリスト

### 構文

- [ ] 一つのルート要素またはFragmentを返している
- [ ] すべてのタグを閉じている
- [ ] タグの入れ子順序が正しい
- [ ] 複数行のJSXで`return (`を同じ行に書いている
- [ ] JavaScriptの式だけを波括弧へ書いている
- [ ] コンポーネント名が大文字で始まっている
- [ ] JSXを扱えるビルド設定とファイル拡張子を使っている

### プロパティと値

- [ ] `className`、`htmlFor`など正しいDOMプロパティ名を使っている
- [ ] `aria-*`と`data-*`をハイフン付きで書いている
- [ ] 固定文字列とJavaScriptの式を区別している
- [ ] 数値や真偽値を必要に応じて波括弧で渡している
- [ ] イベントハンドラを実行結果ではなく関数として渡している
- [ ] `style`へ文字列ではなくオブジェクトを渡している
- [ ] propsのスプレッドで不要な値をDOMへ渡していない

### 表示と安全性

- [ ] 通常のオブジェクトを子として直接表示していない
- [ ] `0 && <Component />`による意図しない0表示がない
- [ ] 配列を表示する場合に各項目を安定した`key`で識別している
- [ ] 外部データを生HTMLとして無条件に挿入していない
- [ ] `dangerouslySetInnerHTML`の信頼境界とサニタイズを確認した
- [ ] 生成されたDOMをブラウザの開発者ツールで確認した

### HTMLとアクセシビリティ

- [ ] 見た目だけでなく目的に合うHTML要素を使っている
- [ ] クリック操作を`div`で不要に再実装していない
- [ ] ラベルと入力欄を`htmlFor`と`id`で関連付けている
- [ ] 画像に目的に合った`alt`がある
- [ ] 見出し階層とランドマークが適切である
- [ ] `aria-*`の状態が画面と動作に一致している
- [ ] キーボードとスクリーンリーダーでも確認した

## 関連して読むとよいテーマ

- [テンプレートリテラルの使い方](../js/template-literals.md)
- [セマンティックHTMLの原則 — div/spanに頼らないマークアップ](../a11y/semantic-html.md)
- [WAI-ARIAのファーストルール — ARIAより先にネイティブHTMLを使う](../a11y/aria-first-rule.md)
- [HTMLのコンテンツモデルを理解する](../html/content-model.md)
- [クロスサイトスクリプティング（XSS）の原因と対策](../other/xss.md)

## まとめ

- JSXは、JavaScript内へHTMLに似たマークアップを書ける構文拡張
- JSXとReactは別のもので、JSXの使用自体は任意
- JSXはビルド時にReact要素を作るJavaScriptへ変換される
- React要素はDOMノードではなく、UIがどうあるべきかを示す説明
- 複数の要素は一つの親要素またはFragmentでまとめる
- すべてのタグを閉じ、正しい順序で入れ子にする
- 多くのDOMプロパティはcamelCaseだが、`aria-*`と`data-*`はハイフン付きで書く
- JavaScriptの値や式は波括弧で埋め込む
- 組み込み要素は小文字、独自コンポーネントは大文字で始める
- イベントハンドラは文字列や実行結果ではなく関数として渡す
- 通常の文字列はテキストとして扱われるが、生HTMLの挿入にはXSS対策が必要
- JSXの構文が正しくても、セマンティックHTMLとアクセシビリティは別途確認する
