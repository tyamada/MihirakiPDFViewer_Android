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

## 新規言語追加時の必須更新ルール（CI 整合）

新しい対応言語（UI 文字列・GitHub Pages・ストア掲載）を追加するバッチでは、コミット・プッシュ前に**必ず**以下も合わせて更新すること。

1. **英語残留監査の例外登録（`docs/ENGLISH_RESIDUE_AUDIT_v6.json`）**
   - 追加した `values-<lang>/strings.xml` に技術用語や同綴りの正当な語（例：`OK`、`PDF Renderer API`、`Google Play Billing API`、`ContentResolver (SAF)`、`Status`、`Version` 等）が含まれる場合は、`docs/ENGLISH_RESIDUE_AUDIT_v6.json` の `retained` へ理由付きで明示登録する。
   - `python3 scripts/audit_english_residue.py` を実行し、未分類の英語残留・空文字が 0 件であることを確認する。

2. **サンプル PDF 公開カタログ検査の同期（`scripts/sample_public_catalog.py`・`docs/support_<lang>.html`）**
   - `scripts/sample_public_catalog.py` の対象言語マップ（専用サンプル未整備言語は `BASE + 'en/'` へ誘導）へ新規言語コードを追加する。
   - `docs/support_<lang>.html` にサンプル PDF ダウンロードページ（`https://tyamada.github.io/manga-prompt-kit/samples/en/` 等）へのリンク（`<p class="sample-download-link">...</p>`）を含める。
   - `python3 scripts/verify_sample_release_assets.py` および `python3 -m unittest discover -s scripts -p 'test_sample*.py'` を実行し、エラー 0 件を確認する。

## Play Console の公開方式ルール（管理対象の公開: オフ）

- 以降の Google Play リリース（製品版 AAB・配信国/地域追加・ストア掲載情報更新）は、**「管理対象の公開: オフ」（Google の審査通過しだい自動公開）** の状態で登録・審査提出すること。
- 自動公開が確認でき次第、上記の「アプリ公開後の必須更新ルール（README・GitHub Pages）」に従い、国指定ストア表示確認・`README.md` / `README_ja.md` / `docs/RELEASE_PREPARATION_PLAN.ja.md` の更新および `origin/main` 反映を実施すること。
