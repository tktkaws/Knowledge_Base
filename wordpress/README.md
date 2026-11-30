# WordPress

## 記事リスト

### 基本

- [ ] WordPressの仕組みとディレクトリ構造
- [ ] テーマの基本構成とテンプレート階層
- [ ] 子テーマの作り方と使いどころ
- [ ] functions.phpの役割と書き方
- [ ] ループの仕組みとWP_Query
- [ ] カスタム投稿タイプとカスタムタクソノミー
- [ ] カスタムフィールドとAdvanced Custom Fields（ACF）

### ブロックエディタ（Gutenberg）

- [x] [ブロックエディタの基本と操作方法](./block-editor-basics.md)
- [x] [コアブロックの種類と使い分け](./core-blocks.md)
- [x] [カスタムブロックの作り方（@wordpress/scripts）](./custom-block-development.md)
- [x] [ACFブロック](./acf-blocks.md)
- [x] [ACF PROで標準スタイルとWordの貼り付け書式を両立する](./acf-word-paste-styles.md)
- [x] [ブロックパターンの登録と活用](./block-patterns.md)
- [x] [ブロックテーマとtheme.json](./block-theme-and-theme-json.md)
- [x] [theme.jsonによるデザイン設定とスタイル管理](./theme-json-design-settings.md)
- [ ] Full Site Editing（FSE）の仕組み
- [ ] InnerBlocksとブロックのネスト構造
- [ ] ブロックバリエーションとブロックスタイル

### テーマ開発

- [ ] テンプレートタグとテンプレートパーツ
- [ ] wp_enqueue_scriptとwp_enqueue_style
- [ ] ナビゲーションメニューの登録と表示
- [ ] ウィジェットエリアとサイドバー
- [ ] アイキャッチ画像（サムネイル）の設定
- [ ] ページネーションの実装
- [ ] パンくずリストの実装

### プラグイン開発

- [ ] プラグインの基本構成とヘッダー情報
- [ ] フックの仕組み（アクションとフィルター）
- [ ] ショートコードの作り方
- [ ] 管理画面へのメニュー追加（add_menu_page）
- [ ] Settings APIによるオプションページ作成

### REST API

- [ ] WordPress REST APIの基本
- [ ] カスタムエンドポイントの作成
- [ ] REST APIの認証と権限管理
- [x] [WordPressをヘッドレスCMSとして利用する](./headless-wordpress.md)

### セキュリティ

- [x] [WordPressの最低限のセキュリティ対策](./minimum-security.md)
- [ ] ノンス（nonce）によるCSRF対策
- [ ] データのサニタイズとエスケープ
- [ ] ユーザー権限とロール管理
- [ ] wp-config.phpのセキュリティ設定

### パフォーマンス

- [ ] WordPressの表示速度改善
- [ ] Transients APIによるキャッシュ
- [ ] 画像の最適化と遅延読み込み
- [ ] データベースクエリの最適化

### 運用・デプロイ

- [ ] ローカル開発環境の構築（wp-env / Local）
- [ ] WordPressのGit管理戦略
- [ ] 本番環境への安全なデプロイ
- [ ] マルチサイトの構成と管理
- [x] [WPのバックアッププラグインの比較](./backup-plugins.md)
- [x] [WPの移行をプラグインを使用せずに行う方法 — ファイルとDBを手動で移す](./manual-migration.md)

### 実践・外部データ連携

- [x] [内閣府の祝日CSVをJSONに変換する — WordPressのFullCalendarに祝日を表示する](./holidays-fullcalendar.md)
