# Architecture Decision Records

Architecture Decision Record（ADR）は、複数の実装へ影響する重要な技術判断と、その背景を残す文書です。

## 一覧

| ADR                                                               | 状態     | 決定                                          |
| ----------------------------------------------------------------- | -------- | --------------------------------------------- |
| [0001](0001-use-markdown-as-source-of-truth.md)                   | Accepted | Markdownを記事の正本とする                    |
| [0002](0002-build-with-astro-and-deploy-to-cloudflare-workers.md) | Accepted | Astroで静的生成しCloudflare Workersへ公開する |

## 採番とファイル名

- 番号は `0001` から始まる4桁の連番とする。
- ファイル名は `<番号>-<英語のケバブケース>.md` とする。
- 一度使った番号は再利用しない。
- 新規ADRは[テンプレート](template.md)を基に作成する。

## 状態

- `Proposed`: 提案中で、まだ実装の前提にしない。
- `Accepted`: 採用済みで、現在の実装判断として有効。
- `Deprecated`: 現在は推奨しないが、明確な置き換え先はない。
- `Superseded`: 新しいADRに置き換えられた。置き換え先を本文に記載する。

## 更新ルール

- AcceptedになったADRの判断と背景は、後から都合よく書き換えない。
- 誤字、リンク切れ、意味を変えない補足は既存ADRで修正できる。
- 判断を変更するときは新しいADRを作り、両方のADRを相互リンクする。
- ADRの追加または状態変更時は、この一覧も同じPRで更新する。
