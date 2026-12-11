# 状態のリフトアップ — 親子間のデータ共有

## リフトアップとは

- リフトアップ：複数の子で揃えたい状態を、それぞれの`useState`から外し、共通の親へ移すこと
- 単一の情報源：一つの状態を持つコンポーネントは、一つに決める。同じ意味の値を兄弟で二重に持たない
- 親の役割：状態を保持し、子へ値と、更新を伝える関数をpropsで渡す
- 子の役割：渡された値を表示し、操作が起きたら親の関数を呼ぶ
- 全部をアプリの最上位へ集めない。共有が必要な値だけを、最も近い共通の親へ置く
- 置き場所は固定ではない。作りながら、下の子へ戻すことも、もう一段上へ上げることもある

> 参照: [React — Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)

## 別々のstateでは値が揃わない

- それぞれの入力が自分の`useState`を持つと、もう一方の欄は変わらない
- 揃えたい値は親が一つ持ち、両方の入力へ同じ`value`と`onChange`を渡す
- 子の`<input value={value}>`は、親の状態で表示が決まる。これを制御された入力と呼ぶ

```jsx
// 悪い例：欄ごとに状態があるので、片方を変えてももう片方は残る
function SearchField({ label }) {
  const [text, setText] = useState('');

  return (
    <label>
      {label}
      <input value={text} onChange={(event) => setText(event.target.value)} />
    </label>
  );
}
```

```jsx
import { useState } from 'react';

function SearchField({ label, value, onChange }) {
  return (
    <label>
      {label}
      <input value={value} onChange={onChange} />
    </label>
  );
}

export default function SyncedSearch() {
  const [query, setQuery] = useState('');

  function handleChange(event) {
    setQuery(event.target.value);
  }

  return (
    <>
      <SearchField label="検索" value={query} onChange={handleChange} />
      <SearchField label="確認用" value={query} onChange={handleChange} />
      <p>検索語: {query === '' ? '（未入力）' : query}</p>
    </>
  );
}
```

- 表示中の件数や空表示は、`query`から描画のたびに計算する。同じ意味の状態を増やさない
- 子が親の`setQuery`を直接持たなくてもよい。親が`handleChange`を渡し、子はそれを呼ぶ

> 参照: [React — Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)

## 一つだけ開くパネルは親が番号を持つ

- 各パネルが`isOpen`を持つと、複数が同時に開く
- 「いま開いているID」は親が一つ持つ。各パネルは、自分のIDと一致するかだけを受け取る

```jsx
import { useState } from 'react';

const faqs = [
  { id: 'hours', title: '営業時間', body: '平日 10:00から18:00です。' },
  { id: 'price', title: '料金', body: '月額980円からです。' },
];

function FaqItem({ item, isOpen, onOpen }) {
  return (
    <section>
      <h2>{item.title}</h2>
      {isOpen ? (
        <p>{item.body}</p>
      ) : (
        <button type="button" onClick={onOpen}>
          開く
        </button>
      )}
    </section>
  );
}

export default function Faq() {
  const [openId, setOpenId] = useState(faqs[0].id);

  return (
    <>
      {faqs.map((item) => (
        <FaqItem
          key={item.id}
          item={item}
          isOpen={item.id === openId}
          onOpen={() => setOpenId(item.id)}
        />
      ))}
    </>
  );
}
```

```jsx
// 悪い例：開閉が項目の中に閉じているので、他の項目を閉じられない
function FaqItem({ item }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <section>
      <h2>{item.title}</h2>
      {isOpen ? (
        <p>{item.body}</p>
      ) : (
        <button type="button" onClick={() => setIsOpen(true)}>
          開く
        </button>
      )}
    </section>
  );
}
```

- `isOpen`は親の`openId`からその描画で計算する。子に同じフラグの`useState`を持たせない
- 兄弟の状態を、子から直接読みにいかない。必要な比較は親が済ませてpropsで渡す

> 参照: [React — Managing State](https://react.dev/learn/managing-state)

## 受け取った値を子のstateにコピーしない

- `useState(value)`の初期値は、最初の描画でだけ使われる
- その後に親が`value`を変えても、子がコピーした状態は追従しない
- 表示と更新を親に合わせる入力は、`value`と`onChange`をそのまま使う

```jsx
// 悪い例：初期値のコピーなので、親の更新がこの欄に届かない
function SearchField({ value }) {
  const [text, setText] = useState(value);

  return (
    <input value={text} onChange={(event) => setText(event.target.value)} />
  );
}
```

```jsx
// 良い例：表示は親のvalue、変更の通知はonChange
function SearchField({ value, onChange }) {
  return <input value={value} onChange={onChange} />;
}
```

- その欄だけで完結する下書きは、子の`useState`のままでよい。兄弟も親も読まない値は持ち上げない

> 参照:
> - [React — Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
> - [React — useState](https://react.dev/reference/react/useState)

## どこまで上げるか

| 状況 | 状態の置き場所 |
|---|---|
| そのコンポーネントの中だけで使う | そのコンポーネント |
| 兄弟と揃えたい、親の表示も同じ値にしたい | 最も近い共通の親 |
| 間のコンポーネントは値を使わないが、さらに上の画面も使う | 実際に読むコンポーネントまで上げる。途中はpropsを渡すだけ |

- 使わない親まで上げると、関係のないコンポーネントまでpropsが増える。この通過はプロップドリリングと呼ばれる
- 通過が深くなったときの共有は、[useContextの基本 — プロップドリリングの解消](./usecontext.md)で扱う
- 更新の分岐が多い値を親へ上げたあとも、計算自体は`useState`か`useReducer`のどちらでもよい

> 参照: [React — Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)

## 関連して読むとよいテーマ

- [useStateの基本と状態更新のルール](./usestate-basics.md)
- [useReducerの使い方 — 複雑な状態管理](./usereducer.md)
- [childrenプロパティとコンポジションパターン](./children-and-composition.md)
- [useContextの基本 — プロップドリリングの解消](./usecontext.md)

## まとめ

- 複数の子で揃えたい値は、それぞれの`useState`をやめ、最も近い共通の親が一つ持つ
- 親は値と更新用の関数を渡し、子は表示と通知だけを担当する
- 親から受け取った値を、子の`useState`の初期値にコピーしない。追従するのはpropsの方
- そのコンポーネントだけで完結する値は、子に残す
- 置き場所は作りながら上下してよい。使わない階層まで上げすぎない
