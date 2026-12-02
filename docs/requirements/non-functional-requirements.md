# 非機能要件

## 文書情報

- ステータス: 初版確定
- 確定日: 2026-10-28
- 想定利用者: 現在および将来の自分

## 対応ブラウザ

- デスクトップとAndroidでは最新版Google Chromeを最優先にする。
- 最新版Safari、Firefox、Microsoft Edgeでも記事の閲覧と検索を利用できる。
- 最新版iOS Safariでも記事の閲覧と検索を利用できる。
- Internet Explorerと古いブラウザは対象外とする。

## 公開と検索エンジン

- Wikiは認証なしでインターネットへ公開する。
- 検証済み記事は検索エンジンのクロールを許可する。
- 未検証記事には `noindex` を設定する。
- 検索エンジンからの流入は許可するが、初期版の主要目的にはしない。

## 品質

- フォーマット、Lint、型チェック、テスト、本番ビルドを必須CIとして実行する。
- 秘密情報や認証情報の混入を検出する。
- 1,000記事程度まで、外部検索サービスを使わずブラウザ上で全文検索できることを目標にする。
- Lighthouseのモバイル設定で、Performance 90以上、Accessibility 95以上、Best Practices 95以上を目標にする。
- Lighthouseの目標未達はマージを妨げない。

## 可用性と復旧

- GitHubリポジトリとGit履歴をバックアップとし、別のバックアップ先は設けない。
- 公開後に問題が発生した場合は、原因となったPR単位でリバートし、Cloudflare Workersへ再デプロイできるようにする。
- 復旧時は、対象PR、対象コミット、実施した復旧手順を記録する。

## 主要な技術制約

- フレームワーク: Astro
- コンテンツ: Astro Content Collections、Markdown
- UI: Astroを基本とし、必要な箇所だけReactとshadcn/uiを使用する。
- 図: Mermaid
- ホスティング: Cloudflare Workers
- ソース、履歴、バックアップ: GitHub
- 自動化: GitHub Actions、Codexレビュー、Codex修正、GitHub自動マージ

技術制約を変更する場合は、必要に応じて[ADR](../adr/README.md)を追加する。
