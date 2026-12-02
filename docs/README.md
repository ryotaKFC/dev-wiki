# プロジェクトドキュメント

dev-wikiの要件と、実装上の重要な意思決定を管理します。

## ドキュメント構成

- [機能要件](requirements/functional-requirements.md): 利用者が実行できること、記事の振る舞い、MVPの完成条件
- [非機能要件](requirements/non-functional-requirements.md): 対応環境、品質、公開方針、技術上の制約
- [Architecture Decision Records](adr/README.md): 採用した技術判断、その背景、代替案、結果

## 更新方針

- プロダクトの振る舞いを変更するときは、実装と同じPRで該当する要件を更新する。
- 複数の実装へ影響する重要な技術判断はADRへ記録する。
- 採用済みのADRを覆す場合は、既存ADRを書き換えず、新しいADRから置き換え先を示す。
- 実装状況は要件本文へ混在させず、コードとIssueまたはPRで管理する。
