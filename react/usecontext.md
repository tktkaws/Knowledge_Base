# useContextの基本 — プロップドリリングの解消

## プロップドリリングとは

- プロップドリリング：中間のコンポーネントが自分では使わない値を、さらに下へpropsで渡していくこと
- 数段の受け渡し：どのコンポーネントがどの値を使うかが、propsに残る。公式ドキュメントは、まずこの形を勧めている
- 中間が値を使わず、ただ下へ渡しているだけなら、部品の切り方を先に見直す
- 見直しても、テーマやログイン中の利用者のように、木の広い範囲が同じ値を読むなら、contextを検討する

```jsx
// 悪い例：PageもSectionもthemeを表示に使わず、Buttonまで渡している
function Page({ theme }) {
  return <Section theme={theme} />;
}

function Section({ theme }) {
  return <Button theme={theme}>保存</Button>;
}
```

```jsx
// 良い例：中間はchildrenを受け、themeを知るのは使う側だけ
function Page({ children }) {
  return <main>{children}</main>;
}

function Section({ children }) {
  return <section>{children}</section>;
}

export default function Settings() {
  return (
    <Page>
      <Section>
        <Button theme="dark">保存</Button>
      </Section>
    </Page>
  );
}
```

- `children`で間を抜けるのは、値の出どころと使う場所が近いとき
- 何段も下の、離れた部品が同じ値を読むときは、propsの列がまた長くなる

> 参照: [React — Passing Data Deeply with Context: Before you use context](https://react.dev/learn/passing-data-deeply-with-context)

## contextは下の木へ値を渡す

- `createContext(defaultValue)`：配る値の種類を一つ作る。コンポーネントの外で作り、exportする
- `defaultValue`：上に対応するProviderが一つもないときの最終手段。静的で、あとから変わらない
- 意味のある初期値がないとき：`null`を渡す
- 読み取り：`useContext(ThemeContext)`。呼び出すコンポーネントより上で、最も近いProviderの`value`が返る
- 渡し方：`<ThemeContext value={theme}>`で子を包む。中間のコンポーネントは`theme`のpropsを持たない
- 以前の書き方：`<ThemeContext.Provider value={theme}>`。今のドキュメントは、context自身に`value`を渡す
- 呼び出し位置：他のフックと同じで、コンポーネントのトップレベル

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext('light');

function Panel({ title, children }) {
  const theme = useContext(ThemeContext);

  return (
    <section className={`panel panel--${theme}`}>
      <h2>{title}</h2>
      {children}
    </section>
  );
}

function SaveButton() {
  const theme = useContext(ThemeContext);

  return (
    <button type="button" className={`button button--${theme}`}>
      保存
    </button>
  );
}

export default function Settings() {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext value={theme}>
      <label>
        <input
          type="checkbox"
          checked={theme === 'dark'}
          onChange={(event) => setTheme(event.target.checked ? 'dark' : 'light')}
        />
        暗い配色
      </label>
      <Panel title="表示">
        <SaveButton />
      </Panel>
    </ThemeContext>
  );
}
```

- 状態の所有者は、これまでどおり`useState`を呼ぶ親。contextは、その値を下へ配る経路
- `Panel`は`theme`をpropsで受け取らない。`SaveButton`が直接読む
- 値を変えると、そのProvider以下で`useContext`しているコンポーネントが再描画される。比較は`Object.is`

> 参照:
> - [React — createContext](https://react.dev/reference/react/createContext)
> - [React — useContext](https://react.dev/reference/react/useContext)
> - [React — Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)

## 既定値と、上にあるProvider

- 既定値が返る条件：上に、そのcontextのProviderが一つもないこと
- `<ThemeContext value={undefined}>`や、`value`の書き忘れ：Providerはある。返るのは`undefined`で、`createContext`の既定値ではない
- 同じコンポーネントが返すProviderは、そのコンポーネント自身の`useContext`からは見えない。読む側より上に置く
- 入れ子のProvider：内側の`value`が、その中の木では優先される
- 配る側と読む側は、同じ`ThemeContext`オブジェクトを使う。ファイルを二重に読み込むと、別物になって既定値のままになる

```jsx
// 悪い例：Providerが自分より下にあるので、useContextは既定値のlightを読む
function Settings() {
  const theme = useContext(ThemeContext);

  return (
    <ThemeContext value="dark">
      <p>{theme}</p>
    </ThemeContext>
  );
}
```

```jsx
// 良い例：読むコンポーネントは、Providerの中にある
function Settings() {
  return (
    <ThemeContext value="dark">
      <ThemeLabel />
    </ThemeContext>
  );
}

function ThemeLabel() {
  const theme = useContext(ThemeContext);
  return <p>{theme}</p>;
}
```

> 参照: [React — useContext: Caveats](https://react.dev/reference/react/useContext)

## オブジェクトを毎描画で新しくしない

- `value`が文字列や数値なら、中身が同じなら`Object.is`で同じ値になる
- `value={{ theme, setTheme }}`のように描画のたびにオブジェクトを作ると、中身が同じでも別の値になる
- 別の値になると、そのcontextを読んでいるコンポーネントは、テーマが変わっていなくても再描画される
- 一つの値だけを配るなら、オブジェクトにまとめず、その値を直接`value`に渡す
- 複数の値や更新関数を一つのオブジェクトにまとめるときの再描画の抑え方は、`useMemo`の記事で扱う

```jsx
// 悪い例：描画のたびに新しいオブジェクトになる
<ThemeContext value={{ theme, setTheme }}>
  <Panel title="表示" />
</ThemeContext>
```

```jsx
// 良い例：配るものが文字列一つなら、その文字列を渡す
<ThemeContext value={theme}>
  <Panel title="表示" />
</ThemeContext>
```

- `memo`でコンポーネントの再描画を省いても、contextの新しい値は読んだ側に届く
- contextは、再描画を減らす仕組みではない。propsの列を短くする仕組み

> 参照: [React — useContext: Caveats](https://react.dev/reference/react/useContext)

## いつcontextにするか

| 状況 | 渡し方 |
|---|---|
| 親子が近く、使う場所が読める | props |
| 中間が値を使わず、枠だけである | `children`で間を抜く |
| 離れた複数の部品が、同じ周囲の設定を読む | context |
| 兄弟とだけ揃えたい | 最も近い親へリフトアップし、propsで渡す |

- テーマ、言語、ログイン中の利用者のように、周囲に合わせて表示が変わる値に向く
- 一つの画面の入力欄や、開いている項目のIDは、contextに上げず、その画面のstateのままにする
- 通過が一段や二段だからといって、contextに移さなくてよい

> 参照: [React — Passing Data Deeply with Context: Before you use context](https://react.dev/learn/passing-data-deeply-with-context)

## 関連して読むとよいテーマ

- [状態のリフトアップ — 親子間のデータ共有](./lifting-state-up.md)
- [childrenプロパティとコンポジションパターン](./children-and-composition.md)
- [useStateの基本と状態更新のルール](./usestate-basics.md)
- React.memo / useMemo / useCallback の使い分け — contextのオブジェクトを描画間で安定させる（チェックリスト上の別テーマ）

## まとめ

- プロップドリリングは、中間が使わない値を下へ渡し続けること。まずpropsか`children`で短くする
- contextは、上のProviderの`value`を、深さに関係なく`useContext`で読む
- 既定値は、上にProviderが一つもないときだけ使われる。`value`の書き忘れは`undefined`になる
- 状態を持つのはこれまでどおり親の`useState`。contextは配る経路
- 描画のたびに新しいオブジェクトを`value`に渡すと、読んでいる側が毎回再描画される
