# 条件付きレンダリングのパターン

## 条件付きレンダリングとは

条件付きレンダリングは、propsやstateなどの値に応じて、表示するJSXを切り替えること。

```jsx
function LoginStatus({ isLoggedIn }) {
  if (isLoggedIn) {
    return <p>ログイン中です。</p>;
  }

  return <p>ログインしてください。</p>;
}
```

React専用の条件分岐構文があるわけではない。通常のJavaScriptと同じ方法を使う。

- `if` / `else`
- 早期return
- 条件演算子（三項演算子）`条件 ? A : B`
- 論理AND演算子`条件 && A`
- 変数へのJSXの代入
- `switch`

それぞれ動作は似ているが、条件の数や表示差分の大きさによって読みやすい方法が異なる。

> 参照:
> - [React — Conditional Rendering](https://react.dev/learn/conditional-rendering)
> - [React — Quick Start](https://react.dev/learn)

## 基本: if文で返すJSXを切り替える

コンポーネントの戻り値全体を切り替える場合は、`if`文が分かりやすい。

```jsx
function AccountPage({ user }) {
  if (user) {
    return (
      <main>
        <h1>{user.name}さんのアカウント</h1>
        <p>{user.email}</p>
      </main>
    );
  }

  return (
    <main>
      <h1>アカウント</h1>
      <p>ログインしてください。</p>
    </main>
  );
}
```

条件ごとに異なるUIを返すため、分岐の内容を上から順番に読める。

`if`文はJSXの波括弧内へ直接書けない。

```jsx
// 構文エラー
return (
  <main>
    {if (user) {
      <p>{user.name}</p>
    }}
  </main>
);
```

`if`は文であり、JSXの波括弧内には値を生成する式を書く必要がある。`if`を使う場合は、JSXを返す前に分岐するか、変数へ代入する。

## 早期returnで例外的な状態を先に処理する

読み込み中、エラー、データなしなどを先に返すと、通常表示のネストを浅くできる。

```jsx
function UserProfile({ user, isLoading, error }) {
  if (isLoading) {
    return <p>読み込み中...</p>;
  }

  if (error) {
    return <p role="alert">ユーザー情報を取得できませんでした。</p>;
  }

  if (!user) {
    return <p>ユーザーが見つかりません。</p>;
  }

  return (
    <article>
      <h1>{user.name}</h1>
      <p>{user.bio}</p>
    </article>
  );
}
```

通常表示を最後に置けるため、主要な処理を追いやすい。

```text
読み込み中 → 読み込み表示
エラーあり → エラー表示
データなし → 空状態
それ以外   → 通常表示
```

条件の順序には意味がある。複数の値が同時に真になり得る場合、先に一致した分岐だけが表示される。

たとえば、再取得中にも古いデータを表示したい設計なら、`isLoading`だけを最初に判定すると画面全体が読み込み表示へ戻ってしまう。状態の意味を整理してから順序を決める。

## if / elseを使う

2つの状態を対等に表現したい場合は、`if` / `else`も使える。

```jsx
function PublishStatus({ isPublished }) {
  if (isPublished) {
    return <span>公開済み</span>;
  } else {
    return <span>下書き</span>;
  }
}
```

`if`ブロック内で`return`しているため、`else`は省略できる。

```jsx
function PublishStatus({ isPublished }) {
  if (isPublished) {
    return <span>公開済み</span>;
  }

  return <span>下書き</span>;
}
```

プロジェクトのコーディング規約と、どちらが条件の流れを理解しやすいかで選ぶ。

## 条件演算子でAかBを表示する

条件演算子は、2つの値のどちらかをJSX内で選ぶ場合に向いている。

```jsx
function LoginButton({ isLoggedIn, onLogin, onLogout }) {
  return isLoggedIn ? (
    <button type="button" onClick={onLogout}>
      ログアウト
    </button>
  ) : (
    <button type="button" onClick={onLogin}>
      ログイン
    </button>
  );
}
```

次のように読む。

```text
isLoggedInが真 ? ログアウトボタン : ログインボタン
```

要素の一部分だけを切り替える場合にも使える。

```jsx
function StockStatus({ stock }) {
  return (
    <p>
      在庫状況: {stock > 0 ? `${stock}点` : '在庫切れ'}
    </p>
  );
}
```

クラス名や属性値も条件で切り替えられる。

```jsx
function StatusBadge({ isActive }) {
  return (
    <span
      className={isActive ? 'badge badge--active' : 'badge'}
      aria-label={isActive ? '有効' : '無効'}
    >
      {isActive ? '有効' : '無効'}
    </span>
  );
}
```

## 三項演算子をネストしすぎない

条件演算子を重ねると、どの条件と結果が対応するか分かりにくくなる。

```jsx
// 読みにくい
function OrderStatus({ status }) {
  return (
    <p>
      {status === 'pending'
        ? '受付中'
        : status === 'shipped'
          ? '発送済み'
          : status === 'delivered'
            ? '配達完了'
            : '不明'}
    </p>
  );
}
```

複数の状態がある場合は、`switch`、関数、対応表などへ分ける。

```jsx
function getOrderStatusLabel(status) {
  switch (status) {
    case 'pending':
      return '受付中';
    case 'shipped':
      return '発送済み';
    case 'delivered':
      return '配達完了';
    default:
      return '不明';
  }
}

function OrderStatus({ status }) {
  return <p>{getOrderStatusLabel(status)}</p>;
}
```

単純なA/Bの選択には条件演算子、3つ以上の状態や大きなJSXには別の方法を検討する。

## 論理AND演算子で必要なときだけ表示する

条件が真のときだけ何かを表示し、偽のときは何も表示しない場合は`&&`を使える。

```jsx
function FormField({ label, error }) {
  return (
    <label>
      {label}
      <input aria-invalid={Boolean(error)} />
      {error && <span role="alert">{error}</span>}
    </label>
  );
}
```

JavaScriptの`&&`は次のように評価される。

- 左辺がtruthyなら右辺を返す
- 左辺がfalsyなら左辺を返す

`error`が空文字列なら何も表示されない。文字列が入っていれば`span`が表示される。

### 0が表示される落とし穴

数値を`&&`の左辺へそのまま置くと、`0`が画面へ表示されることがある。

```jsx
function MessageList({ messages }) {
  return (
    <section>
      {messages.length && <p>新着メッセージがあります。</p>}
    </section>
  );
}
```

`messages.length`が`0`の場合、式全体の結果は`0`。Reactは数値の`0`を表示する。

条件を真偽値にする。

```jsx
function MessageList({ messages }) {
  return (
    <section>
      {messages.length > 0 && (
        <p>新着メッセージがあります。</p>
      )}
    </section>
  );
}
```

または`Boolean`で変換する。

```jsx
{Boolean(messages.length) && <p>新着メッセージがあります。</p>}
```

比較式の方が「1件以上なら表示する」という意図を読み取りやすい。

> 参照: [React — Conditional Rendering: Pitfall](https://react.dev/learn/conditional-rendering#pitfall)

## nullを返して何も表示しない

コンポーネントは、JSXの代わりに`null`を返せる。

```jsx
function AdminMenu({ canManageUsers }) {
  if (!canManageUsers) {
    return null;
  }

  return (
    <nav aria-label="管理者メニュー">
      <a href="/admin/users">ユーザー管理</a>
    </nav>
  );
}
```

`null`を返したコンポーネントはDOM要素を出力しない。ただし、コンポーネント関数自体はReactから呼び出されている。

表示するかどうかを親が判断できる場合は、親側で除外する方が意図を把握しやすいこともある。

```jsx
function Header({ canManageUsers }) {
  return (
    <header>
      <Logo />
      {canManageUsers && <AdminMenu />}
    </header>
  );
}
```

判断基準は責務の場所。

- 親がレイアウト全体の表示条件を知っているなら親で分岐する
- コンポーネント自身だけが条件を判断できるなら`null`を返す
- 権限判定など重要な条件を複数箇所へ重複させない

## JSXを変数へ代入する

条件をJSXの中へ詰め込まず、先に表示内容を決める方法もある。

```jsx
function SaveStatus({ isSaving, savedAt }) {
  let statusContent = <span>未保存の変更はありません。</span>;

  if (isSaving) {
    statusContent = <span>保存中...</span>;
  } else if (savedAt) {
    statusContent = (
      <span>
        {savedAt.toLocaleTimeString('ja-JP')}に保存しました。
      </span>
    );
  }

  return (
    <div className="save-status" aria-live="polite">
      {statusContent}
    </div>
  );
}
```

共通の外枠を一つに保ちながら、中身だけを柔軟に切り替えられる。

変数名は`content`だけでなく、`statusContent`や`actionButton`のように役割を含めると読みやすい。

## switchで複数の状態を扱う

状態が明確な有限個の値を取る場合は、`switch`が適している。

```jsx
function RequestState({ status, data, onRetry }) {
  switch (status) {
    case 'idle':
      return <p>まだ取得していません。</p>;

    case 'loading':
      return <p>読み込み中...</p>;

    case 'success':
      return <Result data={data} />;

    case 'error':
      return (
        <div role="alert">
          <p>データを取得できませんでした。</p>
          <button type="button" onClick={onRetry}>
            再試行
          </button>
        </div>
      );

    default:
      return null;
  }
}
```

`isLoading`、`hasError`、`hasData`のような複数の真偽値を別々に持つと、矛盾した組み合わせが生じる場合がある。

```js
{
  isLoading: true,
  hasError: true,
  hasData: true,
}
```

状態が互いに排他的なら、`'idle' | 'loading' | 'success' | 'error'`のような一つの値で表すと分岐が明確になる。

## 対応表から値を選ぶ

表示する文字列や小さな設定値だけが変わる場合は、オブジェクトの対応表を使える。

```jsx
const statusLabels = {
  draft: '下書き',
  published: '公開済み',
  archived: 'アーカイブ',
};

function ArticleStatus({ status }) {
  const label = statusLabels[status] ?? '不明';

  return <span>{label}</span>;
}
```

JSX全体を大量に対応表へ格納すると、表示の流れを追いにくくなることがある。文字列、アイコン名、クラス名など小さな値の対応に向いている。

## 条件付きで属性を変える

条件付きレンダリングは、要素の有無だけでなく属性値にも使える。

### disabledを切り替える

```jsx
function SubmitButton({ isSubmitting, isValid }) {
  const isDisabled = isSubmitting || !isValid;

  return (
    <button type="submit" disabled={isDisabled}>
      {isSubmitting ? '送信中...' : '送信'}
    </button>
  );
}
```

### aria属性を切り替える

```jsx
function AccordionButton({ isOpen, panelId, onToggle }) {
  return (
    <button
      type="button"
      aria-expanded={isOpen}
      aria-controls={panelId}
      onClick={onToggle}
    >
      詳細
    </button>
  );
}
```

`aria-expanded`は要素を開閉する状態と一致させる。見た目だけでなく、支援技術へ伝える状態も同じ条件から決める。

### クラス名を切り替える

```jsx
function Tab({ isSelected, children }) {
  const className = isSelected
    ? 'tab tab--selected'
    : 'tab';

  return (
    <button
      type="button"
      role="tab"
      aria-selected={isSelected}
      className={className}
    >
      {children}
    </button>
  );
}
```

条件が増える場合は、配列で組み立てる方法もある。

```jsx
const className = [
  'button',
  isPrimary && 'button--primary',
  isLarge && 'button--large',
  classNameFromProps,
].filter(Boolean).join(' ');
```

プロジェクトによっては`clsx`などのライブラリを利用する。単純な条件だけなら、標準のJavaScriptでも十分。

## 条件付きで属性を省略する

JSXの属性へ`undefined`を渡すと、通常はその属性がDOMへ出力されない。

```jsx
function ExternalLink({ href, isExternal, children }) {
  return (
    <a
      href={href}
      target={isExternal ? '_blank' : undefined}
      rel={isExternal ? 'noreferrer' : undefined}
    >
      {children}
    </a>
  );
}
```

真偽値属性では、`false`で無効にできる。

```jsx
<button disabled={isSubmitting}>送信</button>
```

文字列の`"false"`は真偽値の`false`とは異なるため注意する。

```jsx
// disabled属性が存在するため無効になる可能性がある
<button disabled="false">送信</button>
```

JavaScriptの真偽値を波括弧で渡す。

## 読み込み・エラー・空・成功を分ける

データを表示するコンポーネントでは、成功時だけでなく各状態を明示する。

```jsx
function SearchResults({ query, results, status, error }) {
  if (!query) {
    return <p>検索語を入力してください。</p>;
  }

  if (status === 'loading') {
    return <p aria-live="polite">検索中...</p>;
  }

  if (status === 'error') {
    return (
      <p role="alert">
        {error?.message ?? '検索に失敗しました。'}
      </p>
    );
  }

  if (results.length === 0) {
    return <p>「{query}」に一致する結果はありません。</p>;
  }

  return (
    <ul>
      {results.map((result) => (
        <li key={result.id}>{result.title}</li>
      ))}
    </ul>
  );
}
```

考慮する代表的な状態は次のとおり。

| 状態 | 表示例 |
|---|---|
| 初期状態 | 操作方法や入力を促す文言 |
| 読み込み中 | スピナー、スケルトン、進行中の文言 |
| エラー | 原因、再試行、問い合わせ方法 |
| 空状態 | データがないことと次の操作 |
| 成功 | 取得したデータ |

「何も表示されない」状態を意図せず作らない。利用者が次に何をすればよいか分かる表示を用意する。

## 複雑な条件に名前を付ける

JSX内へ長い条件式を書くと意図が伝わりにくい。

```jsx
// 条件の意味を読み取りにくい
{user && user.role === 'admin' && !user.isSuspended && (
  <AdminPanel />
)}
```

条件を変数にすると意味が明確になる。

```jsx
const canAccessAdminPanel =
  user?.role === 'admin' && !user.isSuspended;

return (
  <main>
    {canAccessAdminPanel && <AdminPanel />}
  </main>
);
```

同じ判定を複数箇所で使う場合は、純粋な関数へ切り出せる。

```jsx
function canEditArticle(user, article) {
  return (
    user.role === 'admin' ||
    user.id === article.authorId
  );
}

function ArticleActions({ user, article }) {
  const canEdit = canEditArticle(user, article);

  return (
    <div>
      {canEdit && <a href={`/articles/${article.id}/edit`}>編集</a>}
    </div>
  );
}
```

## 表示条件はセキュリティ対策ではない

権限によってボタンやリンクを非表示にしても、APIやサーバー側の認可を代替できない。

```jsx
function DeleteButton({ canDelete, onDelete }) {
  if (!canDelete) {
    return null;
  }

  return (
    <button type="button" onClick={onDelete}>
      削除
    </button>
  );
}
```

この条件はUIを整理するためのもの。利用者はブラウザから直接リクエストを送れるため、削除APIでも必ず認証と認可を検証する。

```text
フロントエンドの条件分岐 → 操作可能なUIを示す
サーバー側の認可         → 操作を本当に許可するか判断する
```

両方が必要。

## アクセシビリティを考慮する

### 状態変化を文言でも伝える

色やアイコンだけを切り替えず、状態を表すテキストを用意する。

```jsx
function ConnectionStatus({ isConnected }) {
  return (
    <p className={isConnected ? 'status--online' : 'status--offline'}>
      {isConnected ? '接続中' : '未接続'}
    </p>
  );
}
```

### 動的な更新を通知する

保存結果など、操作後に変わる重要な文言にはライブリージョンを検討する。

```jsx
function SaveMessage({ status }) {
  return (
    <p aria-live="polite">
      {status === 'saving' && '保存中です。'}
      {status === 'success' && '保存しました。'}
      {status === 'error' && '保存できませんでした。'}
    </p>
  );
}
```

エラーのように注意をすぐ伝える必要がある場合は、`role="alert"`が適切か検討する。すべての更新へ無条件に付けると通知が多くなりすぎる。

### フォーカスされている要素を突然消さない

条件付きレンダリングで要素をDOMから削除すると、その要素が持っていたフォーカスも失われる。

```jsx
{isDialogOpen && (
  <ConfirmDialog onClose={handleClose} />
)}
```

ダイアログを閉じた後は、開いたボタンなど適切な場所へフォーカスを戻す。単に表示を消すだけでなく、操作の前後を設計する。

### 非表示と無効を使い分ける

- 操作が存在しない、権限がない: 非表示を検討する
- 操作は存在するが一時的に実行できない: `disabled`と理由の説明を検討する
- 後で使えることを利用者へ伝えたい: 無効状態を見せる方が分かりやすい場合がある

どちらが常に正しいわけではない。利用者が状態と次の行動を理解できることを優先する。

## 条件分岐とコンポーネントのstate

条件によってコンポーネントを削除すると、そのコンポーネントのstateは失われる。

```jsx
function Settings({ showForm }) {
  return (
    <section>
      {showForm && <ProfileForm />}
    </section>
  );
}
```

`showForm`が`false`になると`ProfileForm`はアンマウントされる。再び`true`になったときは新しい`ProfileForm`としてマウントされ、内部stateは初期値から始まる。

一方、同じ位置に同じ種類のコンポーネントが残る場合は、propsが変わっても通常はstateが保持される。

```jsx
function Profile({ isCompany }) {
  return (
    <section>
      {isCompany ? (
        <ContactForm type="company" />
      ) : (
        <ContactForm type="personal" />
      )}
    </section>
  );
}
```

どちらの分岐も同じ位置の`ContactForm`なので、Reactは同じコンポーネントとして扱う。種類が変わったときにstateもリセットしたいなら、設計を見直すか`key`で識別する。

```jsx
<ContactForm
  key={isCompany ? 'company' : 'personal'}
  type={isCompany ? 'company' : 'personal'}
/>
```

`key`によるリセットは意図がある場合だけ使う。stateの保持とリセットについては、React公式の「Preserving and Resetting State」で詳しく説明されている。

> 参照: [React — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)

## サーバーレンダリング時の条件に注意する

サーバーで作ったHTMLと、ブラウザで最初に作るHTMLが異なると、ハイドレーションの不一致が起こる可能性がある。

```jsx
// サーバーにはwindowがないため、そのままでは使えない
function ViewportMessage() {
  const isMobile = window.innerWidth < 768;

  return <p>{isMobile ? 'モバイル' : 'デスクトップ'}</p>;
}
```

レンダリング中に`window`、`document`、現在時刻、ランダム値など環境ごとに異なる値へ依存すると、結果が一致しない場合がある。

- CSSのメディアクエリで解決できる表示差分はCSSを使う
- ブラウザAPIが必要な処理は利用するフレームワークの方針に従う
- 最初の描画結果がサーバーとクライアントで一致するようにする

単純なレスポンシブ表示のために、Reactの条件分岐で端末幅を判定する必要はないことが多い。

## 条件分岐のためにEffectを使わない

propsやstateから計算できる表示は、描画中に直接決める。

```jsx
// 不要に複雑
function WelcomeMessage({ user }) {
  const [message, setMessage] = useState('');

  useEffect(() => {
    setMessage(user ? `こんにちは、${user.name}さん` : 'ログインしてください');
  }, [user]);

  return <p>{message}</p>;
}
```

```jsx
function WelcomeMessage({ user }) {
  const message = user
    ? `こんにちは、${user.name}さん`
    : 'ログインしてください';

  return <p>{message}</p>;
}
```

表示用の値を直接計算すれば、余分なstate、Effect、追加の再レンダリングを避けられる。

> 参照: [React — You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

## TypeScriptで状態を網羅する

複数状態をユニオン型で表すと、存在しない組み合わせを防ぎやすい。

```tsx
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };
```

分岐すると、それぞれの状態で使える値が絞り込まれる。

```tsx
type User = {
  id: string;
  name: string;
};

type UserResultProps = {
  state: RequestState<User>;
};

function UserResult({ state }: UserResultProps) {
  switch (state.status) {
    case 'idle':
      return <p>検索してください。</p>;

    case 'loading':
      return <p>読み込み中...</p>;

    case 'success':
      return <p>{state.data.name}</p>;

    case 'error':
      return <p role="alert">{state.message}</p>;
  }
}
```

`success`でだけ`data`を使え、`error`でだけ`message`を使える。

分岐漏れを検出したい場合は、`never`を利用する方法がある。

```tsx
function assertNever(value: never): never {
  throw new Error(`未対応の状態: ${JSON.stringify(value)}`);
}

function StatusView({ state }: UserResultProps) {
  switch (state.status) {
    case 'idle':
      return <p>待機中</p>;
    case 'loading':
      return <p>読み込み中</p>;
    case 'success':
      return <p>{state.data.name}</p>;
    case 'error':
      return <p>{state.message}</p>;
    default:
      return assertNever(state);
  }
}
```

状態を追加したのに`case`を追加し忘れると、型エラーで気付きやすくなる。

## 実践例: 注文詳細の表示を切り替える

読み込み、エラー、データなし、注文状態、操作権限を組み合わせる。

```jsx
function OrderActions({ order, canCancel, onCancel }) {
  const isCancelable = order.status === 'pending';

  if (!canCancel || !isCancelable) {
    return null;
  }

  return (
    <button type="button" onClick={() => onCancel(order.id)}>
      注文をキャンセル
    </button>
  );
}

function OrderDetail({
  order,
  status,
  error,
  canCancel,
  onCancel,
  onRetry,
}) {
  if (status === 'loading') {
    return <p aria-live="polite">注文情報を読み込んでいます。</p>;
  }

  if (status === 'error') {
    return (
      <div role="alert">
        <p>{error ?? '注文情報を取得できませんでした。'}</p>
        <button type="button" onClick={onRetry}>
          再試行
        </button>
      </div>
    );
  }

  if (!order) {
    return <p>注文が見つかりません。</p>;
  }

  const statusLabel = {
    pending: '受付中',
    shipped: '発送済み',
    delivered: '配達完了',
    canceled: 'キャンセル済み',
  }[order.status] ?? '不明';

  return (
    <article>
      <h1>注文 {order.id}</h1>
      <dl>
        <div>
          <dt>状態</dt>
          <dd>{statusLabel}</dd>
        </div>
        <div>
          <dt>合計</dt>
          <dd>{order.total.toLocaleString('ja-JP')}円</dd>
        </div>
      </dl>
      <OrderActions
        order={order}
        canCancel={canCancel}
        onCancel={onCancel}
      />
    </article>
  );
}
```

この例では、次の方針で分岐している。

- 画面全体の状態は早期returnで分ける
- 注文状態の文言は対応表で選ぶ
- キャンセル操作の表示条件は`OrderActions`へまとめる
- エラーは`role="alert"`で伝え、再試行手段を用意する
- ボタンの非表示とは別に、サーバー側でもキャンセル権限を検証する

## パターンの選び方

| 状況 | 適した方法 |
|---|---|
| 画面全体を切り替える | `if`と早期return |
| AかBのどちらかを表示する | 条件演算子 `? :` |
| 真のときだけ追加表示する | `&&` |
| 共通の外枠で中身だけ変える | JSXを変数へ代入 |
| 3つ以上の明確な状態を扱う | `switch` |
| 文字列やクラス名を対応させる | オブジェクトの対応表 |
| 表示そのものを省略する | `null` |

短さだけで選ばず、条件の意図を最も理解しやすい書き方を選ぶ。

## よくある間違い

### JSX内へif文を直接書く

```jsx
// 誤り
return <div>{if (isOpen) <Panel />}</div>;
```

返す前に分岐するか、条件演算子や`&&`を使う。

### 数値を&&の左辺に置く

```jsx
// 0が表示される
{items.length && <ItemList items={items} />}
```

```jsx
{items.length > 0 && <ItemList items={items} />}
```

### 三項演算子を深くネストする

```jsx
// 対応関係を追いにくい
{a ? <A /> : b ? <B /> : c ? <C /> : <D />}
```

早期return、`switch`、子コンポーネントへの分割を検討する。

### 条件式の中で値を変更する

```jsx
// 描画中に外部の値を変更しない
{isOpen && (globalState.openCount += 1)}
```

条件付きレンダリングも描画処理の一部。副作用を起こさず、JSXを計算する。

### すべてを非表示にして理由を伝えない

読み込み中やデータなしのときに`null`だけを返すと、利用者は処理中なのか不具合なのか判断できない。

```jsx
if (isLoading) {
  return <p>読み込み中...</p>;
}
```

状態に合ったフィードバックを表示する。

### UIの非表示だけで権限を守る

フロントエンドの条件は改変できる。機密データの取得や更新権限はサーバー側でも必ず検証する。

## テストで確認する条件

条件付きレンダリングは、分岐ごとに動作を確認する。

```text
□ 条件がtrueのとき期待する要素が表示される
□ 条件がfalseのとき不要な要素が存在しない
□ 読み込み中の表示がある
□ エラー時に内容と回復手段がある
□ 0件時に空状態が表示される
□ 権限がない場合に操作UIが表示されない
□ 動的な状態変化が支援技術へ伝わる
□ 表示を消した後のフォーカス位置が適切
□ 条件の切り替えでstateが意図どおり保持・リセットされる
```

実装の内部構造ではなく、利用者が見たり操作したりできる結果を中心にテストする。

## 設計のチェックリスト

- [ ] 条件の意図が変数名から分かるか
- [ ] 分岐の優先順位が明確か
- [ ] 2択なら条件演算子、追加表示なら`&&`など用途に合っているか
- [ ] `0 && ...`によって`0`が表示されないか
- [ ] 三項演算子が深くネストしていないか
- [ ] 読み込み、エラー、空、成功の状態を考慮したか
- [ ] 重要な状態変化を文言や適切なARIAで伝えているか
- [ ] 要素を削除したときのフォーカスを考慮したか
- [ ] 条件の切り替えでstateが意図せず失われないか
- [ ] 権限をサーバー側でも検証しているか
- [ ] propsやstateから計算できる表示のために不要なEffectを使っていないか
- [ ] 各分岐をテストしているか

## まとめ

- Reactでは通常のJavaScriptを使って表示を条件分岐する
- 画面全体の状態は`if`と早期returnで分けると読みやすい
- AかBの選択には条件演算子、追加表示には`&&`が適している
- `&&`の左辺が`0`だと、画面にも`0`が表示されるため真偽値の条件にする
- 何も表示しない場合は`null`を返せるが、状態説明が必要か検討する
- 複数の排他的な状態は`switch`や一つの状態値で表す
- 複雑な条件には名前を付け、必要に応じて子コンポーネントへ分ける
- 条件付きレンダリングで要素を削除すると、フォーカスや内部stateも失われる場合がある
- UIの表示条件はセキュリティ上の認可を代替しない
- propsやstateから決まる表示はEffectではなく描画中に計算する

## 参考リンク

- [React — Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React — Quick Start](https://react.dev/learn)
- [React — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [React — You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React — Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)
