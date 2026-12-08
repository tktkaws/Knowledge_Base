# コンポーネントの作り方 — 関数コンポーネントとprops

## コンポーネントとは

Reactのコンポーネントは、UIの一部分を表す再利用可能な単位。JavaScriptの関数として定義し、表示したいJSXを返す。

```jsx
function Greeting() {
  return <h1>こんにちは</h1>;
}
```

通常のJavaScript関数との主な違いは、Reactがコンポーネントとして呼び出し、返されたJSXをUIの説明として扱うことにある。

- コンポーネント名は大文字で始める
- JSXを返す
- JSXの中では`<Greeting />`のように使う
- 親から受け取る値は`props`で参照する
- 描画中は同じ入力に対して同じ結果を返すようにする

> 参照:
> - [React — Your First Component](https://react.dev/learn/your-first-component)
> - [React — Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)

## 最初の関数コンポーネント

プロフィールの見出しを表示するコンポーネントを作る。

```jsx
function ProfileHeading() {
  return <h2>プロフィール</h2>;
}

export default function ProfilePage() {
  return (
    <main>
      <ProfileHeading />
      <p>フロントエンドエンジニアです。</p>
    </main>
  );
}
```

`ProfileHeading`は定義、`<ProfileHeading />`は使用箇所。関数を直接呼び出すのではなく、JSXタグとして記述する。

```jsx
// 推奨しない
const heading = ProfileHeading();

// コンポーネントとして使う
const heading = <ProfileHeading />;
```

JSXタグとして使うことで、Reactがコンポーネントのライフサイクルやフックの呼び出しを管理できる。

## コンポーネント名は大文字で始める

JSXでは、タグ名の先頭が小文字か大文字かによって意味が変わる。

```jsx
function AlertMessage() {
  return <p>入力内容を確認してください。</p>;
}

export default function App() {
  return (
    <section>
      <h1>お問い合わせ</h1>
      <AlertMessage />
    </section>
  );
}
```

| 書き方 | Reactの解釈 |
|---|---|
| `<section>` | ブラウザの組み込み要素 |
| `<button>` | ブラウザの組み込み要素 |
| `<AlertMessage />` | JavaScriptで定義したコンポーネント |

コンポーネント関数を小文字で定義すると、ReactはHTMLなどの組み込みタグとして解釈しようとする。

```jsx
// 誤り
function alertMessage() {
  return <p>入力内容を確認してください。</p>;
}

function App() {
  return <alertMessage />;
}
```

ファイル名も`AlertMessage.jsx`や`alert-message.jsx`など、プロジェクト内で規則を統一する。Reactが要求するのはコンポーネント名の大文字始まりであり、ファイル名の形式はチームで決められる。

## コンポーネントはトップレベルで定義する

別のコンポーネントの関数内で、新しいコンポーネントを定義しない。

```jsx
// 誤り
export default function Profile() {
  function Avatar() {
    return <img src="/avatar.png" alt="山田太郎" />;
  }

  return <Avatar />;
}
```

親が再レンダリングされるたびに、異なる関数として`Avatar`が作られる。Reactはコンポーネントの種類が変わったと判断し、子の状態を意図せずリセットする可能性がある。

```jsx
function Avatar() {
  return <img src="/avatar.png" alt="山田太郎" />;
}

export default function Profile() {
  return <Avatar />;
}
```

子へ情報を渡したい場合は、定義を入れ子にするのではなくpropsを使う。

## コンポーネントを分ける判断基準

すべてのHTML要素をコンポーネントに分割する必要はない。次のような場合に切り出すと管理しやすい。

- 同じUIを複数箇所で使う
- 一つのまとまりとして名前を付けられる
- 親コンポーネントが長くなり、役割を把握しにくい
- 独立したデータや振る舞いを持つ
- 単独でテストしたい

たとえば、記事一覧を`ArticleList`、各項目を`ArticleCard`として表せる。

```jsx
function ArticleCard() {
  return (
    <article>
      <h2>Reactの基礎</h2>
      <p>コンポーネントとpropsを学びます。</p>
    </article>
  );
}

export default function ArticleList() {
  return (
    <section aria-labelledby="article-list-heading">
      <h1 id="article-list-heading">記事一覧</h1>
      <ArticleCard />
    </section>
  );
}
```

切り出した結果、名前を読むだけで親の構造を把握しやすくなるかを基準にする。

## propsとは

propsは、親コンポーネントから子コンポーネントへ情報を渡す仕組み。HTML属性に似た書き方をするが、文字列だけでなく、JavaScriptのさまざまな値を渡せる。

```jsx
function Greeting({ name }) {
  return <p>こんにちは、{name}さん</p>;
}

export default function App() {
  return <Greeting name="山田" />;
}
```

この例では、次の順序で値が渡る。

1. 親が`<Greeting name="山田" />`を返す
2. Reactが`{ name: '山田' }`に相当するpropsオブジェクトを用意する
3. `Greeting`がpropsから`name`を取り出す
4. `name`を使ってJSXを返す

propsは関数の引数に近い。コンポーネントの呼び出し側が値を指定し、コンポーネント側が受け取って表示を計算する。

## propsオブジェクトを受け取る

Reactはコンポーネント関数へ一つのpropsオブジェクトを渡す。

```jsx
function UserCard(props) {
  return (
    <article>
      <h2>{props.name}</h2>
      <p>{props.role}</p>
    </article>
  );
}

export default function App() {
  return <UserCard name="佐藤" role="デザイナー" />;
}
```

分割代入を使うと、必要な値を引数で明示できる。

```jsx
function UserCard({ name, role }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}
```

どちらも意味は同じ。一般的には、使用するpropsが分かりやすい分割代入がよく使われる。

## propsに渡せる値

独自コンポーネントのpropsには、JavaScriptの値を渡せる。

```jsx
function ProductCard({
  name,
  price,
  isAvailable,
  tags,
  product,
  onAddToCart,
}) {
  // ...
}
```

```jsx
<ProductCard
  name="キーボード"
  price={12800}
  isAvailable={true}
  tags={['周辺機器', '入力デバイス']}
  product={{ id: 'keyboard-01', stock: 8 }}
  onAddToCart={() => console.log('カートへ追加')}
/>
```

| 値 | 例 |
|---|---|
| 文字列 | `name="キーボード"` |
| 数値 | `price={12800}` |
| 真偽値 | `isAvailable={true}` |
| 配列 | `tags={['周辺機器']}` |
| オブジェクト | `product={{ id: 'keyboard-01' }}` |
| 関数 | `onAddToCart={handleAddToCart}` |
| JSX | `icon={<CartIcon />}` |

引用符で囲んだ値は文字列。JavaScript式は波括弧で囲む。

```jsx
<ProductCard price="12800" />
```

上記の`price`は数値ではなく文字列。計算に使う数値なら`price={12800}`と書く。

## 真偽値propsの省略記法

値を指定せずにprop名だけを書くと、`true`を渡したことになる。

```jsx
<StatusBadge isActive />
```

次の書き方と同じ意味。

```jsx
<StatusBadge isActive={true} />
```

`false`を渡す場合は明示する。

```jsx
<StatusBadge isActive={false} />
```

真偽値propsは、`isActive`、`hasError`、`canEdit`、`shouldOpen`のように、意味を判断しやすい名前にする。

## propsの既定値

分割代入の既定値を使うと、propが省略された場合の値を指定できる。

```jsx
function Avatar({ name, size = 80 }) {
  return (
    <img
      src={`/avatars/${name}.png`}
      alt={name}
      width={size}
      height={size}
    />
  );
}
```

```jsx
<Avatar name="yamada" />
<Avatar name="sato" size={120} />
```

1つ目は`size`が`80`、2つ目は指定した`120`になる。

既定値が使われるのは、propが存在しない場合か、値が`undefined`の場合。

```jsx
<Avatar name="yamada" />
<Avatar name="yamada" size={undefined} />
```

`null`や`0`は明示的な値なので、既定値へ置き換わらない。

```jsx
<Avatar name="yamada" size={null} />
<Avatar name="yamada" size={0} />
```

## 同じコンポーネントを異なるpropsで再利用する

コンポーネントへ固定値を埋め込む代わりにpropsで差分を渡すと、同じ構造を再利用できる。

```jsx
function Notification({ title, message, type = 'info' }) {
  return (
    <section className={`notification notification--${type}`}>
      <h2>{title}</h2>
      <p>{message}</p>
    </section>
  );
}

export default function App() {
  return (
    <>
      <Notification
        title="保存しました"
        message="変更内容を保存しました。"
        type="success"
      />
      <Notification
        title="入力エラー"
        message="必須項目を確認してください。"
        type="error"
      />
    </>
  );
}
```

構造は共通で、内容と種類だけが異なる。propsはコンポーネントを設定するための入力として機能する。

## 親から子へデータを渡す

propsによるデータの流れは基本的に親から子への一方向。

```jsx
function Price({ amount }) {
  return <span>{amount.toLocaleString('ja-JP')}円</span>;
}

function ProductCard({ product }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <Price amount={product.price} />
    </article>
  );
}

export default function ProductPage() {
  const product = {
    name: 'ワイヤレスマウス',
    price: 4980,
  };

  return <ProductCard product={product} />;
}
```

データは次の順序で渡される。

```text
ProductPage
  └─ product → ProductCard
                  └─ product.price → Price
```

子が親の変数を直接探しに行くのではなく、親が必要な値を明示して渡す。この流れにより、値の出どころを追いやすくなる。

## 子から親へ操作を伝える

子コンポーネントから親の処理を実行したい場合は、親が関数をpropとして渡す。

```jsx
function AddToCartButton({ productId, onAddToCart }) {
  return (
    <button
      type="button"
      onClick={() => onAddToCart(productId)}
    >
      カートに追加
    </button>
  );
}

export default function ProductPage() {
  function handleAddToCart(productId) {
    console.log(`${productId}をカートへ追加しました`);
  }

  return (
    <AddToCartButton
      productId="keyboard-01"
      onAddToCart={handleAddToCart}
    />
  );
}
```

子が親の関数を所有しているわけではない。親が渡したコールバックを、子がイベントに応じて呼び出している。

イベント用のpropsは、`on`から始まる名前にすると役割が伝わりやすい。

- `onSubmit`
- `onClose`
- `onSelect`
- `onAddToCart`

DOMイベント名と一致する必要はない。独自コンポーネントでは、そのコンポーネントが伝える操作に合わせて命名できる。

## 関数は渡し、実行結果を渡さない

イベントハンドラーには関数そのものを渡す。

```jsx
function SaveButton({ onSave }) {
  return (
    <button type="button" onClick={onSave}>
      保存
    </button>
  );
}
```

次の書き方では、描画中に`handleSave`を実行し、その戻り値を`onSave`へ渡してしまう。

```jsx
// 誤り
<SaveButton onSave={handleSave()} />
```

関数をそのまま渡す。

```jsx
<SaveButton onSave={handleSave} />
```

引数を付けたい場合は、呼び出す関数を新しく渡す。

```jsx
<SaveButton onSave={() => handleSave('draft')} />
```

## propsは読み取り専用

propsは、その描画時点で親から渡されたスナップショットとして扱う。コンポーネント内で書き換えない。

```jsx
// 誤り
function Price({ product }) {
  product.price = product.price * 1.1;

  return <span>{product.price}円</span>;
}
```

受け取ったオブジェクトを変更すると、同じオブジェクトを使う別のコンポーネントへも影響する。必要な値は新しい変数として計算する。

```jsx
function Price({ product }) {
  const taxIncludedPrice = Math.round(product.price * 1.1);

  return <span>{taxIncludedPrice.toLocaleString('ja-JP')}円</span>;
}
```

オブジェクトを加工する必要がある場合は、新しいオブジェクトを作る。

```jsx
function ProductSummary({ product }) {
  const displayProduct = {
    ...product,
    name: product.name.trim(),
  };

  return <p>{displayProduct.name}</p>;
}
```

propsを変更する代わりに、親が新しいpropsを渡すか、状態を更新する。状態の更新は、[useStateの基本と状態更新のルール](./usestate-basics.md)で扱う。

> 参照: [React — Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)

## コンポーネントは純粋に保つ

Reactの描画処理では、コンポーネントを純粋な計算として扱う。

- 同じprops、state、contextなら同じJSXを返す
- 描画中に外部の変数を書き換えない
- propsやstateを直接変更しない
- ユーザー操作による処理はイベントハンドラーで行う

次のコンポーネントは、外側の変数を書き換えているため純粋ではない。

```jsx
let count = 0;

function ItemNumber() {
  count += 1;
  return <span>項目 {count}</span>;
}
```

Reactは描画処理を複数回実行する場合があるため、実行回数に依存した結果になる。

番号をpropとして渡す。

```jsx
function ItemNumber({ number }) {
  return <span>項目 {number}</span>;
}

export default function List() {
  return (
    <ol>
      <li><ItemNumber number={1} /></li>
      <li><ItemNumber number={2} /></li>
      <li><ItemNumber number={3} /></li>
    </ol>
  );
}
```

コンポーネント内で新しく作ったローカル変数や配列を計算の途中で変更することは問題ない。外部に存在していた値を変更しないことが重要。

> 参照: [React — Keeping Components Pure](https://react.dev/learn/keeping-components-pure)

## オブジェクトを一つ渡すか、個別に渡すか

関連する値をpropsとして渡す方法は複数ある。

```jsx
<UserCard
  name={user.name}
  role={user.role}
  avatarUrl={user.avatarUrl}
/>
```

```jsx
<UserCard user={user} />
```

個別に渡す利点は、コンポーネントが必要とする値を呼び出し側で把握しやすいこと。

```jsx
function UserCard({ name, role, avatarUrl }) {
  // ...
}
```

オブジェクトで渡す利点は、強く関連するデータをまとめられること。

```jsx
function UserCard({ user }) {
  // user.name、user.role、user.avatarUrlを使う
}
```

次の基準で選ぶ。

- 使う値が少ない場合は個別のpropsを優先する
- 同じデータモデルをまとめて扱う場合はオブジェクトも検討する
- 巨大なオブジェクトを何となく渡さず、必要な依存関係を明確にする
- 子が元のオブジェクトを変更しないようにする

## スプレッド構文によるpropsの転送

受け取ったpropsをそのまま子へ渡す場合は、スプレッド構文を使える。

```jsx
function Profile(props) {
  return (
    <div className="profile">
      <Avatar {...props} />
    </div>
  );
}
```

`<Avatar {...props} />`は、propsの各プロパティを`Avatar`へ渡す。

ただし、多用するとどの値が渡っているか分かりにくくなる。基本は必要なpropsを明示する。

```jsx
function Profile({ person, size }) {
  return (
    <div className="profile">
      <Avatar person={person} size={size} />
    </div>
  );
}
```

DOM要素へ無条件にスプレッドすると、独自コンポーネント用のpropが意図せずHTML属性として出力される可能性もある。

```jsx
// isSelectedまでbuttonへ渡る可能性がある
function Button(props) {
  return <button {...props} />;
}
```

コンポーネントで使うpropと、DOMへ渡すpropを分ける。

```jsx
function Button({ isSelected, className = '', ...buttonProps }) {
  const classes = [
    'button',
    isSelected ? 'button--selected' : '',
    className,
  ].filter(Boolean).join(' ');

  return <button className={classes} {...buttonProps} />;
}
```

`buttonProps`へ何を許可するかは、コンポーネントの役割と型定義も含めて設計する。

## childrenもpropsの一つ

開始タグと終了タグの間に書いた内容は、`children`というpropとして渡される。

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

export default function App() {
  return (
    <Card>
      <h2>お知らせ</h2>
      <p>メンテナンスは完了しました。</p>
    </Card>
  );
}
```

この例では、`h2`と`p`のJSXが`Card`の`children`へ渡る。レイアウトや外枠を担当するコンポーネントでよく使う。

`children`を使ったコンポジションの設計は、[childrenプロパティとコンポジションパターン](./children-and-composition.md)で扱う。

## コンポーネントのexportとimport

小さな例では一つのファイルに複数のコンポーネントを書ける。規模が大きくなったら、再利用するコンポーネントを別ファイルへ分ける。

### default export

```jsx
// UserCard.jsx
export default function UserCard({ name }) {
  return <p>{name}</p>;
}
```

```jsx
// App.jsx
import UserCard from './UserCard.jsx';

export default function App() {
  return <UserCard name="山田" />;
}
```

### named export

```jsx
// user-components.jsx
export function UserCard({ name }) {
  return <p>{name}</p>;
}

export function UserBadge({ role }) {
  return <span>{role}</span>;
}
```

```jsx
// App.jsx
import { UserBadge, UserCard } from './user-components.jsx';
```

| export | import | 特徴 |
|---|---|---|
| `export default` | `import UserCard from ...` | 1ファイルにつき一つ。import側で名前を変更できる |
| `export` | `import { UserCard } from ...` | 複数定義できる。export名とimport名が対応する |

どちらを使うかはプロジェクト内で統一する。ファイルの中心となるコンポーネントをdefault exportし、補助的な関数をnamed exportにする方法もある。

## TypeScriptでpropsを型付けする

TypeScriptでは、コンポーネントが受け取るpropsの形を型として定義できる。

```tsx
type UserCardProps = {
  name: string;
  role: string;
  isActive?: boolean;
};

export default function UserCard({
  name,
  role,
  isActive = false,
}: UserCardProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>{isActive ? '利用中' : '停止中'}</p>
    </article>
  );
}
```

`isActive?`は省略可能なprop。省略時の既定値として`false`を指定している。

コールバックも引数と戻り値を型付けする。

```tsx
type DeleteButtonProps = {
  itemId: string;
  onDelete: (itemId: string) => void;
};

function DeleteButton({ itemId, onDelete }: DeleteButtonProps) {
  return (
    <button type="button" onClick={() => onDelete(itemId)}>
      削除
    </button>
  );
}
```

`React.FC`を使わなくても、通常の関数として型付けできる。プロジェクトの方針に合わせる。

DOM要素のpropsを引き継ぐコンポーネントでは、Reactが提供する型を利用できる。

```tsx
import type { ComponentPropsWithoutRef } from 'react';

type ButtonProps = ComponentPropsWithoutRef<'button'> & {
  variant?: 'primary' | 'secondary';
};

export default function Button({
  variant = 'primary',
  className = '',
  ...buttonProps
}: ButtonProps) {
  return (
    <button
      className={`button button--${variant} ${className}`.trim()}
      {...buttonProps}
    />
  );
}
```

これにより、`type`、`disabled`、`onClick`など標準の`button`属性を型安全に受け取れる。

## 実践例: 商品カードを作る

商品情報の表示と、カートへの追加操作をpropsで受け取る。

```jsx
function ProductCard({ product, onAddToCart }) {
  const formattedPrice = product.price.toLocaleString('ja-JP');
  const isOutOfStock = product.stock === 0;

  return (
    <article className="product-card">
      <img
        src={product.imageUrl}
        alt=""
        width="320"
        height="240"
      />
      <h2>{product.name}</h2>
      <p>{formattedPrice}円</p>
      <p>
        {isOutOfStock ? '在庫切れ' : `在庫 ${product.stock}点`}
      </p>
      <button
        type="button"
        disabled={isOutOfStock}
        onClick={() => onAddToCart(product.id)}
      >
        カートに追加
      </button>
    </article>
  );
}

export default function ProductList() {
  const keyboard = {
    id: 'keyboard-01',
    name: 'メカニカルキーボード',
    price: 12800,
    stock: 3,
    imageUrl: '/images/keyboard.jpg',
  };

  function handleAddToCart(productId) {
    console.log(`${productId}をカートへ追加しました`);
  }

  return (
    <ProductCard
      product={keyboard}
      onAddToCart={handleAddToCart}
    />
  );
}
```

役割は次のように分かれている。

| コンポーネント | 役割 |
|---|---|
| `ProductList` | 商品データと処理を用意する |
| `ProductCard` | 渡されたデータを表示し、操作を通知する |
| `product` | 表示に必要なデータ |
| `onAddToCart` | 子から親へ操作を伝えるコールバック |

`ProductCard`はデータの取得元やカートの保存方法を知らない。必要な情報と処理をpropsとして受け取るため、別の商品一覧やテストでも再利用しやすい。

## よくある間違い

### コンポーネント名を小文字で始める

```jsx
// 誤り
function userCard() {
  return <article>...</article>;
}
```

```jsx
function UserCard() {
  return <article>...</article>;
}
```

### コンポーネントを親の中で定義する

```jsx
// 誤り
function App() {
  function UserCard() {
    return <article>...</article>;
  }

  return <UserCard />;
}
```

コンポーネント定義はトップレベルへ移動する。

### propsを直接変更する

```jsx
// 誤り
function UserCard({ user }) {
  user.name = user.name.trim();
  return <p>{user.name}</p>;
}
```

```jsx
function UserCard({ user }) {
  const displayName = user.name.trim();
  return <p>{displayName}</p>;
}
```

### コールバックを描画中に実行する

```jsx
// 誤り
<Button onClick={handleClick()} />
```

```jsx
<Button onClick={handleClick} />
```

### 文字列とJavaScript式を混同する

```jsx
// 文字列の「price」
<Price amount="price" />

// 変数priceの値
<Price amount={price} />
```

### propsを増やしすぎる

一つのコンポーネントへ無関係なpropsが増え続ける場合は、役割が広すぎる可能性がある。

```jsx
<Dashboard
  user={user}
  products={products}
  notifications={notifications}
  settings={settings}
  onLogout={handleLogout}
  onBuy={handleBuy}
  onDismiss={handleDismiss}
  onSaveSettings={handleSaveSettings}
/>
```

画面を`UserMenu`、`ProductList`、`NotificationList`、`SettingsForm`などの役割へ分け、それぞれに必要なpropsだけを渡すことを検討する。

## 設計のチェックリスト

### コンポーネント

- [ ] 名前が大文字で始まっているか
- [ ] コンポーネントをトップレベルで定義しているか
- [ ] 一つの役割を説明できる名前になっているか
- [ ] 描画中に外部の値を変更していないか
- [ ] 同じ入力なら同じJSXを返すか

### props

- [ ] 必要なデータだけを受け取っているか
- [ ] propsの名前から用途が分かるか
- [ ] propsや受け取ったオブジェクトを変更していないか
- [ ] 省略可能なpropsに適切な既定値があるか
- [ ] コールバックは`on...`、内部処理は`handle...`など命名が対応しているか
- [ ] スプレッド構文で不要なpropsまで転送していないか
- [ ] TypeScriptではpropsの型を定義しているか

## まとめ

- ReactコンポーネントはJSXを返すJavaScript関数として定義できる
- コンポーネント名は大文字で始め、定義はトップレベルへ置く
- propsは親から子へデータや関数を渡す仕組み
- Reactはpropsを一つのオブジェクトとしてコンポーネントへ渡す
- propsには文字列、数値、真偽値、配列、オブジェクト、関数、JSXなどを渡せる
- propsは読み取り専用として扱い、直接変更しない
- 子から親へ操作を伝える場合はコールバック関数をpropとして渡す
- 同じ入力から同じJSXを返す純粋なコンポーネントを意識する
- スプレッド構文は便利だが、渡すpropsが不透明にならないよう慎重に使う
- TypeScriptではpropsの必須・省略可能・コールバックの型を明示する

## 参考リンク

- [React — Your First Component](https://react.dev/learn/your-first-component)
- [React — Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
- [React — Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [React — Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [React — Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)
- [React — Component](https://react.dev/reference/react/Component)
