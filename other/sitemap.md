# サイトマップ(sitemap.xml)の基礎

## サイトマップとは

- Webサイトのページ一覧をXML形式で記述したファイル
- 検索エンジンのクローラーにサイト構造を伝えるための仕組み
- ファイル名は慣例的に`sitemap.xml`で、サイトルート直下に配置
- Google、Bing、Yandexなど主要な検索エンジンが対応

```
https://example.com/sitemap.xml
```

- 参照: [sitemaps.org — プロトコル仕様](https://www.sitemaps.org/protocol.html)

## なぜ必要か

- クローラーはリンクを辿ってページを発見するが、リンクが少ないページは見つけにくい
- 新規サイトや大規模サイトではクローラーがすべてのページを発見できない場合がある
- サイトマップを提供することで、クロール対象のURLを明示的に伝えられる
- 更新頻度や最終更新日を伝えることで、効率的なクロールを促せる

### 特にサイトマップが重要なケース

- ページ数が多い大規模サイト（数百ページ以上）
- ページ間のリンクが少ないサイト
- 新しく公開されたサイト（外部からのリンクが少ない）
- 動的に生成されるコンテンツが多いサイト
- リッチメディア（画像・動画）を多用するサイト

- 参照: [Google — サイトマップについて](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)

## 基本的なXML構文

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2025-03-01</lastmod>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2025-01-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://example.com/blog/first-post</loc>
    <lastmod>2025-02-20</lastmod>
    <changefreq>yearly</changefreq>
    <priority>0.6</priority>
  </url>
</urlset>
```

### 各タグの意味

| タグ | 必須 | 説明 |
|---|---|---|
| `<urlset>` | 必須 | ルート要素。名前空間を指定 |
| `<url>` | 必須 | 各ページのエントリ |
| `<loc>` | 必須 | ページの完全なURL |
| `<lastmod>` | 任意 | 最終更新日（W3C Datetime形式） |
| `<changefreq>` | 任意 | 更新頻度のヒント（Googleは無視する） |
| `<priority>` | 任意 | サイト内の相対的な優先度（0.0〜1.0。Googleは無視する） |

### changefreqの値

| 値 | 意味 |
|---|---|
| `always` | アクセスのたびに変更 |
| `hourly` | 毎時 |
| `daily` | 毎日 |
| `weekly` | 毎週 |
| `monthly` | 毎月 |
| `yearly` | 毎年 |
| `never` | 変更なし（アーカイブなど） |

- **Googleは`changefreq`と`priority`を無視する**と公式に明言している
- `lastmod`は正確に設定すればGoogleのクロール効率化に寄与する

- 参照: [Google — サイトマップの作成と送信](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

## サイトマップの制限

| 制限 | 値 |
|---|---|
| 1ファイルあたりの最大URL数 | 50,000件 |
| 1ファイルの最大サイズ | 50MB（非圧縮時） |
| 文字エンコーディング | UTF-8 |

- 制限を超える場合はサイトマップインデックスを使用

## サイトマップインデックス

- 複数のサイトマップファイルをまとめるための上位ファイル
- 大規模サイトで50,000URLを超える場合に使用
- カテゴリ別にサイトマップを分割する用途にも活用

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://example.com/sitemap-posts.xml</loc>
    <lastmod>2025-03-01</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://example.com/sitemap-pages.xml</loc>
    <lastmod>2025-02-15</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://example.com/sitemap-products.xml</loc>
    <lastmod>2025-03-05</lastmod>
  </sitemap>
</sitemapindex>
```

- 参照: [sitemaps.org — サイトマップインデックス](https://www.sitemaps.org/protocol.html#index)

## robots.txtとの関係

- `robots.txt`にサイトマップの場所を記述することでクローラーに通知
- サイトルート直下の`robots.txt`に`Sitemap:`ディレクティブを追加

```txt
# robots.txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

- `Sitemap:`の値は完全なURL（絶対URL）で指定
- 複数のサイトマップがある場合は複数行記述

```txt
Sitemap: https://example.com/sitemap-posts.xml
Sitemap: https://example.com/sitemap-pages.xml
```

- 参照: [Google — robots.txt の仕様](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)

## 画像サイトマップ

- 画像を検索エンジンに認識させるための拡張
- 通常のサイトマップに画像情報を追加

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:image="http://www.google.com/schemas/sitemap-image/1.1">
  <url>
    <loc>https://example.com/blog/css-grid</loc>
    <image:image>
      <image:loc>https://example.com/images/css-grid-layout.png</image:loc>
      <image:title>CSS Gridのレイアウト例</image:title>
    </image:image>
    <image:image>
      <image:loc>https://example.com/images/css-grid-areas.png</image:loc>
      <image:title>CSS Gridのエリア定義</image:title>
    </image:image>
  </url>
</urlset>
```

- 1つの`<url>`に最大1,000個の`<image:image>`を含められる

- 参照: [Google — 画像サイトマップ](https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps)

## 動画サイトマップ

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:video="http://www.google.com/schemas/sitemap-video/1.1">
  <url>
    <loc>https://example.com/videos/tutorial</loc>
    <video:video>
      <video:thumbnail_loc>https://example.com/thumbs/tutorial.jpg</video:thumbnail_loc>
      <video:title>CSS Gridチュートリアル</video:title>
      <video:description>CSS Gridの基本を15分で解説</video:description>
      <video:content_loc>https://example.com/videos/tutorial.mp4</video:content_loc>
    </video:video>
  </url>
</urlset>
```

- 参照: [Google — 動画サイトマップ](https://developers.google.com/search/docs/crawling-indexing/sitemaps/video-sitemaps)

## フレームワーク別の生成方法

### Next.js (App Router)

```js
// app/sitemap.js
export default function sitemap() {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
    },
    {
      url: 'https://example.com/about',
      lastModified: new Date('2025-01-15'),
    },
  ];
}
```

- `app/sitemap.js`（または`.ts`）を配置するだけで`/sitemap.xml`が自動生成される

### Next.js — 動的なサイトマップ

```js
// app/sitemap.js
export default async function sitemap() {
  const posts = await fetch('https://api.example.com/posts').then(r => r.json());

  const postUrls = posts.map(post => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
  }));

  return [
    { url: 'https://example.com', lastModified: new Date() },
    { url: 'https://example.com/about', lastModified: new Date('2025-01-15') },
    ...postUrls,
  ];
}
```

- 参照: [Next.js — Metadata Files: sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)

### Astro

```js
// src/pages/sitemap.xml.js
export async function GET() {
  const pages = [
    { url: '/', lastmod: '2025-03-01' },
    { url: '/about', lastmod: '2025-01-15' },
  ];

  const xml = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${pages.map(p => `  <url>
    <loc>https://example.com${p.url}</loc>
    <lastmod>${p.lastmod}</lastmod>
  </url>`).join('\n')}
</urlset>`;

  return new Response(xml, {
    headers: { 'Content-Type': 'application/xml' },
  });
}
```

- Astro公式の`@astrojs/sitemap`インテグレーションを使うとビルド時に自動生成も可能

```bash
npx astro add sitemap
```

- 参照: [Astro — @astrojs/sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/)

## Google Search Consoleへの送信

1. [Google Search Console](https://search.google.com/search-console/) にサイトを登録
2. 左メニュー「サイトマップ」を選択
3. サイトマップのURLを入力して「送信」
4. ステータスが「成功」になれば完了

### 送信後に確認すべき項目

- ステータスが「成功」であること
- 「検出されたURL」の件数が想定通りであること
- エラーがある場合は詳細を確認して修正

- 参照: [Google — Search Console でのサイトマップの管理](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap#addsitemap)

## よくある間違い

### 1. noindexのページをサイトマップに含める

- `noindex`メタタグがあるページをサイトマップに含めると矛盾が生じる
- 「インデックスしないで」と「このURLをクロールして」が競合する
- サイトマップにはインデックスさせたいページのみ含める

### 2. lastmodを常に現在日時にする

```xml
<!-- 悪い例：実際には更新していないのに毎回日付を変える -->
<url>
  <loc>https://example.com/about</loc>
  <lastmod>2025-03-07</lastmod> <!-- 毎日更新される -->
</url>
```

- 実際にコンテンツが更新された日付を設定する
- 不正確な`lastmod`はクローラーの信頼を失い、無視される原因になる

### 3. 相対URLを使う

```xml
<!-- 悪い例 -->
<loc>/about</loc>

<!-- 良い例 -->
<loc>https://example.com/about</loc>
```

- `<loc>`には必ず完全なURL（プロトコル + ドメイン + パス）を指定

### 4. リダイレクトされるURLを含める

- 301/302リダイレクトされるURLは含めない
- リダイレクト先の最終URLを記述する

## まとめ

- サイトマップはサイトのURL一覧をXMLで記述し、検索エンジンに伝えるファイル
- `<loc>`（URL）が必須、`<lastmod>`（最終更新日）は正確に設定すると効果的
- `changefreq`と`priority`はGoogleに無視されるため重要度は低い
- 50,000URL超の場合はサイトマップインデックスで分割
- `robots.txt`に`Sitemap:`ディレクティブで場所を通知
- Next.jsやAstroではフレームワーク機能で自動生成が可能
- Google Search Consoleから送信してインデックス状況を監視
