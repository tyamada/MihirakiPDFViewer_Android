# Repository Rules (`MihirakiPDFViewer_Android`)

## アプリ公開後の必須更新ルール（README・GitHub Pages）

Google Play 製品版（またはサイドロード版）でアプリの新バージョン、新対応言語、または配信対象国・地域の追加を公開したときは、公開完了後に**必ず**以下を更新して `origin/main` へ反映すること。

1. **README の更新（`README.md` / `README_ja.md`）**
   - `Version History` / `バージョン履歴` の先頭に、公開したバージョン（`versionName`・`versionCode`）・公開日・追加言語数・配信対象国/地域数・主な変更内容を追記する。
   - 公開リンク（Google Play・GitHub Releases 等）や記載中の言語数・地域数に古い数値が残っていないか確認して更新する。

2. **GitHub Pages の更新（`docs/`）**
   - 対応言語を追加した場合は、対象言語の `docs/index_<lang>.html`・`docs/support_<lang>.html`・`docs/privacy_<lang>.html` を整備し、全公開 HTML ページの言語切替 `<select>`（各ファイル 1 つのみ）へ追加する。
   - 公開記録（`docs/RELEASE_PREPARATION_PLAN.ja.md` 等）の公開完了日・バージョン・配信地域数・公開後の国指定ストア表示確認結果を最新化する。
   - 反映前に必ず `python3 scripts/validate_public_pages.py` を実行し、エラー 0 件を確認する。
