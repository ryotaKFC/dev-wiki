# ADR-0002: Astroで静的生成しCloudflare Workersへ公開する

- Status: Accepted
- Date: 2026-12-02
- Decision owners: ryotaKFC

## Context

dev-wikiは、認証を必要としない読み取り中心の個人用サイトである。記事はGit管理されたMarkdownから生成され、更新はPull Requestのマージを起点に公開される。サーバー側のデータベースやリクエストごとの動的処理を持たず、運用負荷を抑える必要がある。

## Decision drivers

- Markdownから型検証された静的ページを生成できること。
- JavaScriptを必要な操作だけに限定できること。
- スマートフォンから高速に記事を閲覧できること。
- Pull RequestのCIと本番ビルドで同じ生成処理を使えること。
- 小規模な個人サイトとして運用を簡潔に保てること。

## Considered options

### AstroとCloudflare Workers Static Assets

- 利点: コンテンツ中心の静的生成に適し、クライアントJavaScriptを限定できる。生成物をCloudflare Workersから配信できる。
- 欠点: 動的なサーバー機能が必要になった場合は、構成の再検討またはWorkers処理の追加が必要になる。

### Next.jsとサーバーレンダリング

- 利点: 動的ルート、サーバー処理、React中心のUIを一つのフレームワークで実装できる。
- 欠点: 現在の読み取り中心の要件に対して実行時の構成とクライアントコードが増えやすい。

### 静的HTMLを独自スクリプトで生成

- 利点: 依存関係と生成処理を最小限にできる。
- 欠点: Markdown変換、ルーティング、メタデータ検証、開発サーバーを独自に保守する必要がある。

## Decision

Astroで記事とページを静的生成し、Cloudflare Workers Static Assetsとして公開する。基本UIはAstroコンポーネントで実装し、検索UIなど操作状態が必要な箇所だけクライアントハイドレーションを使用する。公開は `main` へのマージ後に自動実行する構成を目標とする。

## Consequences

### Positive

- 閲覧ページの実行時依存とクライアントJavaScriptを抑えられる。
- CIでビルドできた成果物と同じ静的ファイルを配信できる。
- Cloudflareの静的配信基盤を利用し、アプリサーバーを常時運用せずに済む。

### Negative

- 記事更新のたびにサイト全体の再ビルドが必要になる。
- ブラウザ内検索のインデックスサイズと処理時間を管理する必要がある。
- 将来、認証やユーザー別データが必要になった場合は追加の設計判断が必要になる。

## Follow-up

- `main` へのマージを起点にCloudflare Workersへ自動デプロイするワークフローを追加する。
- 1,000記事規模を想定してビルド時間と検索インデックスサイズを検証する。
