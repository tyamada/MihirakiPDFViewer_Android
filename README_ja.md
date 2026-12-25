# 見開きPDFビューア (MihirakiPDFViewer) for Android

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89-%2301875f?style=flat&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.github.tyamada.MihirakiPDFViewer_Android)
[![サイドロード試験公開 APK](https://img.shields.io/badge/GitHub%20Releases-%E8%A9%A6%E9%A8%93%E5%85%AC%E9%96%8B%20APK-blue?style=flat&logo=android&logoColor=white)](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.64-sideload-test.1)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Qiita Series](https://img.shields.io/badge/Qiita-Series-%2355c500?style=flat&logo=qiita&logoColor=white)](https://qiita.com/tyamada22/stocks/8aeb6d899f7e0257f1d2)

[English](README.md) | 日本語

**見開きPDFビューア** (**MihirakiPDFViewer**) は、日本特有の「右綴じ」や「見開き」ドキュメント（漫画やライトノベルなど）を快適に閲覧するために設計された、プライバシー重視のモダンな Android 用ローカル PDF ビューアです。

**Kotlin**、**Jetpack Compose**、**Material 3** を使用し、**MVVM** アーキテクチャに基づいて構築されています。

## 動画ガイド

英語の動画です。YouTubeで開きます。

- [紹介動画](https://www.youtube.com/shorts/ethgkyCJqbI)
- [操作の総合ガイド（日本語）](https://www.youtube.com/watch?v=73bJ0osJYWo)
- [日本語操作ガイドの再生リスト（4本＋総合版）](https://www.youtube.com/playlist?list=PLWD24JL0mav8)

## ✨ 主な機能

- 📖 **見開き表示対応**: 2つのページを横に並べてシームレスに表示します。
- 📑 **PDF目次（アウトライン）ツリーナビゲーション**: PDFに埋め込まれた目次やブックマークを自動抽出し、ワンタップで任意の章・節へジャンプできます。
- ☰ **プルダウンメニュー & 専用画面**: トップバーの設定アイコンから「設定」「ヘルプ」「バージョン」「診断」「応援」へスムーズにアクセス。アコーディオン形式のヘルプ画面や専用のバージョン・診断ハブ画面を完備。
- 🔄 **自動構成検出**: PDF のメタデータからページレイアウト（単一/見開き）と読書方向（左綴じ/右綴じ）を自動的に検出し、最適な設定を適用します。
- 🇯🇵 **右綴じ（R2L）完全対応**: 日本の書籍特有の右から左への読書順序や、右綴じの製本レイアウトをネイティブにサポート。
- 🔍 **強力な検索機能**: 高速なテキスト検索に加え、ヒット箇所を精密にハイライト（黄色背景と赤枠）表示します。
- 🛡️ **プライバシー重視**: PDF 処理にインターネット接続は不要です。Storage Access Framework (SAF) を使用し、ユーザーが明示的に選択したファイルのみにアクセスします。
- 🚀 **高性能レンダリング**: Android 標準の `PdfRenderer` を使用し、互換性と機能向上のために `PDFBox-Android` をフォールバックとして併用します。
- 🎨 **アダプティブ UI & 折りたたみ端末対応**: `BoxWithConstraints` を活用し、スマートフォンからタブレット、折りたたみ端末まで画面サイズに最適化されたレスポンシブデザイン。
- ♿ **アクセシビリティ（A11y）対応 & 自動診断テスト**: TalkBack読み上げセマンティクスおよび Espresso AccessibilityChecks による自動テスト検証を統合。
- 🖱️ **デスクトップ・マウス端クリックページ送り**: デスクトップまたはマウス操作モードにおいて、PDF画像の左右端をクリックすることで直感的にページ送り可能（設定画面で切り替え可能）。
- 📱 **縦向きでは単一ページ表示**: 縦長画面（Portrait）のときに自動で単一ページ表示にする機能を搭載（デフォルトで有効、設定画面で切替可能）。
- 📋 **診断・アプリログ管理**: 端末診断テストの実行や、ローカルでのアプリログ保存・共有機能を搭載。ログは端末内に最大24時間安全に保存され、個人情報やファイルの内容は一切記録されません（自動外部送信なし）。

> [!NOTE]
> **インターネット接続について**: 端末内のPDF閲覧はオフラインで利用できます。サンプル取得、クラウドストレージ、更新確認、応援購入・購入情報の復元には通信が必要です。外部リンクを開く場合も通信を利用します。

## 📱 スクリーンショット

| 閲覧 | 検索 | 読書設定 | ページ移動 | 表示設定 |
| :---: | :---: | :---: | :---: | :---: |
| ![閲覧](store_listing/screenshots/Smartphone_6.3/ja_02_spread_landscape.png) | ![検索](store_listing/screenshots/Smartphone_6.3/ja_04_search_portrait.png) | ![読書設定](store_listing/screenshots/Smartphone_6.3/ja_03_reading_settings_portrait.png) | ![ページ移動](store_listing/screenshots/Smartphone_6.3/ja_05_page_navigation_portrait.png) | ![表示設定](store_listing/screenshots/Smartphone_6.3/ja_06_display_settings_portrait.png) |

## 🛠 技術スタック

- **言語**: [Kotlin](https://kotlinlang.org/)
- **UI フレームワーク**: [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **デザインシステム**: [Material 3](https://m3.material.io/)
- **アーキテクチャ**: MVVM (Model-View-ViewModel)
- **PDF エンジン**: 標準 `PdfRenderer` + [PDFBox-Android](https://github.com/TomRoush/PdfBox-Android)
- **ローカルストレージ**: [Jetpack DataStore](https://developer.android.com/topic/libraries/architecture/datastore) (Preferences)
- **ナビゲーション**: [Jetpack Navigation Compose](https://developer.android.com/jetpack/compose/navigation)
- **アプリ内課金**: [Google Play Billing Library](https://developer.android.com/google/play/billing) (開発者応援チップ用)

## 🚀 はじめに

### サイドロード試験公開 APK（Pre-release）

Google Play を利用できない環境や直接 APK インストールを試したい方向けに、[GitHub Releases（`v2.1.57-sideload-test.1`）](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.57-sideload-test.1) でサイドロード用 APK と `SHA256SUMS`・署名証明書フィンガープリントを試験公開しています。

- Google Play 版とは別のパッケージ ID（`com.github.tyamada.MihirakiPDFViewer_Android.sideload`）および専用署名鍵を使用しているため、Play 版と共存できます。
- PDF 閲覧機能および無料こよみバッジはすべて同様に利用できます（任意の Play 応援購入・Play アプリ内更新は無効）。

### 開発環境とビルド・インストール

- JDK 21（Gradle DaemonはJetBrains製JDK 21を使用。未導入時はGradleのtoolchain resolverが取得します）
- Android SDK Platform 37.0、Build Tools 36.0.0、Platform Tools
- Android Studioで開く場合は、このリポジトリのGradle/AGPバージョンに対応する版を使用してください。
- SDKはAndroid StudioのSDK Manager、または[公式のコマンドラインツール](https://developer.android.com/tools/sdkmanager)で導入します。SDKライセンスへの同意が必要です。

```bash
git clone https://github.com/tyamada/MihirakiPDFViewer_Android.git
cd MihirakiPDFViewer_Android
# JAVA_HOMEはJDK 21、ANDROID_HOMEは自身のAndroid SDKディレクトリに設定
sdkmanager "platforms;android-37.0" "build-tools;36.0.0" "platform-tools"
sdkmanager --licenses
./gradlew assembleDebug lintDebug testDebugUnitTest
# USBデバッグを許可した端末、または起動済みエミュレータ1台にインストール
./gradlew installDebug
```

Windowsでは`gradlew.bat`を使用します。SDKの場所は`ANDROID_HOME`、または追跡対象外の`local.properties`の`sdk.dir=/absolute/path/to/Android/sdk`で指定します。Android Studioではプロジェクトを開いてGradle Sync後、Runを実行できます。Android 8.0（API 26）以上が必要です。

APKの出力先は`app/build/outputs/apk/debug/app-debug.apk`です。Debugは自動生成の開発用鍵で署名され、作者の秘密鍵は不要です。Play版と署名が異なるため、同じアプリIDで上書きできません。試験用端末を使用してください。

### Release署名

自分の配布用鍵を作成します。作者の鍵は公開・配布しません。

```bash
keytool -genkeypair -v -keystore /absolute/private/path/release-key.jks -alias release -keyalg RSA -keysize 3072 -validity 10000
```

パスワードは対話入力します。追跡対象外の`local.properties`に以下を追加してください（パスワード欄は自分の値に置換）。

```properties
signing.storeFile=/absolute/private/path/release-key.jks
signing.storePassword=YOUR_STORE_PASSWORD
signing.keyAlias=release
signing.keyPassword=YOUR_KEY_PASSWORD
```

`./gradlew bundleRelease`で`app/build/outputs/bundle/release/app-release.aab`を生成します。鍵・パスワード・`local.properties`・署名済み成果物をGitへ登録しないでください。補助Pythonスクリプトの依存は必要に応じて`requirements-play-console.txt`を参照してください。通常のアプリビルドにPlay Console認証は不要です。

## 📚 サンプルPDF

[サンプルPDFのダウンロード](SAMPLE_PDF_ja.md)

サンプルPDFの案内ページから、最新カタログの話数・言語・地域版を確認できます。各PDFの取得先はカタログに記載された固定リリースURLです。

## 🧪 テストと診断機能
ユニットテストおよびインストルメンテーション UI テストを実行できます。テスト用の PDF ファイルは [こちら](https://1drv.ms/f/c/7a27b2713c2c2c38/IgDLhBYHJMKbRrvH92OpdA6jAQ4VUZNjFrJhqSYs9W4-BTo?e=JaNqSa) から入手可能です。
```bash
./gradlew test
./gradlew connectedAndroidTest
```
- **Play版の情報収集（インストール・データ変更なし）**: `python3 scripts/run_device_tests_and_save.py --serial DEVICE_SERIAL` で、選択端末の実インストール版と限定した端末情報を `logs/` に保存します。情報収集の成功は機能試験の合格を意味しません。設定保持・購入権利・TalkBackは[更新確認手順](docs/DEVICE_TEST_CHECKLIST.ja.md)で手動確認します。
- **専用テスト端末のDebug自動試験**: `python3 scripts/run_device_tests_and_save.py --serial DEVICE_SERIAL --mode debug` で、Debugビルド・データ保持インストール・起動・単体・端末・Python試験を実行します。Playからインストールしたアプリの置換は拒否します。クリーン試験のみ `--clean-install --confirm-clean DEVICE_SERIAL` を追加します（テストアプリのデータ削除）。必須工程の失敗は非ゼロ終了となり、手動確認は未完了のまま記録。動作確認一覧は自動上書きしません。
- 環境設定・保存結果・制約は[実機テストガイド](DEV_TESTING_GUIDE.md)を参照。ログは共有前に内容を確認してください。
- **アプリ内診断ログ**: 設定画面の「Testing & Diagnostics」から、リアルタイムのメモリ使用量や、インメモリバッファに記録されたアプリケーションログ (`AppLogger`) を確認できます。
- **パフォーマンス・ストレステスト**: 大容量PDFのメモリトラッキングテスト、高速ページめくりストレステスト、連続ドキュメント切り替え安定性テストが含まれています。

## 🤖 CI (継続的インテグレーション)
GitHub Actions (`.github/workflows/ci.yml`) を利用した自動ビルドおよびテスト検証パイプラインを構築しています。
- **対象ブランチ**: `main`, `testing` (プッシュおよびプルリクエスト時)
- **検証内容**:
  - JDK 21 環境のセットアップ
  - デバッグ APK のビルド (`./gradlew assembleDebug`)
  - Android Lint (`./gradlew lintDebug`)
  - JVM 単体テストの実行 (`./gradlew testDebugUnitTest`)
  - 翻訳リソース・ストア原稿・公開ページ検査と実機スクリプトの回帰試験
  - テスト・Lint結果をCI成果物として保存（署名鍵は不要）

## 📋 動作確認リスト
開発者およびユーザーによって検証されたデバイス互換性や動作確認の結果は、[VERIFICATION_LIST.md](VERIFICATION_LIST.md) に記載されています。

## 💖 開発者の応援
Bronze・Silver・Goldの任意の応援購入で開発を支援でき、記念バッジを表示できます。こよみバッジの新規販売は2026年11月19日に終了し、既存バッジは保持します。2027年12月31日（日本時間）までの無料自動付与とバッジ詳細は、2026年11月20日6:59（日本時間）公開の2.1.9（52）で導入し、現行の2.1.64（107）でも維持しています。[こよみの方針・検証記録](docs/KOYOMI_FREE_BADGE_2026-11-19.ja.md)をご覧ください。

## 🐛 不具合・問題の報告 (GitHub Issues)
アプリの不具合や予期せぬ動作、クラッシュなどが発生した場合は、[GitHub Issues](https://github.com/tyamada/MihirakiPDFViewer_Android/issues) よりご報告ください。
ご報告の際は以下の情報を記載していただくとスムーズです：
1. **アプリのバージョン & ビルドコード**（例: v2.1.4, Code 43）
2. **端末モデル & Androidバージョン**（例: Pixel 8, Android 15）
3. **問題を再現する手順**
4. **診断ログ**: 設定画面の「Testing & Diagnostics」からアプリログをコピーまたは共有して添付してください。添付前にログを確認し、個人情報を除いてください。

## 📖 Qiita 連載・記事
本アプリの開発に関する連載・技術記事は [Qiita 連載ストックリスト](https://qiita.com/tyamada22/stocks/8aeb6d899f7e0257f1d2) にまとめています。

## 🤖 AI による開発
このプロジェクトは、AI アシスタントを活用して開発されています：
- **初期コード作成**: [ChatGPT](https://chat.openai.com/)
- **コードの変更・機能追加・バグ修正**: [Gemini 3.0 Flash Preview](https://deepmind.google/technologies/gemini/flash/) (Android Studio 経由)

## 📜 バージョン履歴

- **ストア掲載情報更新 — 2026年12月25日 自動公開完了（アプリ本体 v2.1.64 / コード107 は変更なし）**
  - Google Play Console の残り全 10 地域バリエーション（`en-AU`, `en-CA`, `en-GB`, `en-IN`, `en-SG`, `en-ZA`, `fr-CA`, `es-US`, `zh-HK`, `ms-MY`）のストア掲載文・スクリーンショットを一括追加し、**Google Play ストア掲載全 84 ロケール（Play Console 対応ロケール 100%）** を完全網羅（アプリ UI 74 言語・公開 222 ページ・配信 177 か国/地域〔中国本土除外〕維持、管理対象の公開オフによる自動公開）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.64（コード107）— 2026年12月23日 自動公開完了**
  - Google Play Console 未対応の残り全 8 言語（ロシア語 `ru`/`ru-RU`・アフリカーンス語 `af`・アムハラ語 `am`・バスク語 `eu`/`eu-ES`・ガリシア語 `gl`/`gl-ES`・アイスランド語 `is`/`is-IS`・ズールー語 `zu`・ロマンシュ語 `rm`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを一括追加（計 **74 アプリUI言語到達**・**74 Play ストア掲載言語到達**・**222 公開ページ到達**、Google Play Console 対応の全主要言語＋ウズベク語を網羅）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.63（コード106）— 2026年12月23日 自動公開完了**
  - ベラルーシ語（`be`・`Беларуская`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **66 アプリUI言語**・**66 Play ストア掲載言語**・**198 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.62（コード105）— 2026年12月23日 自動公開完了**
  - キルギス語（`ky` / `ky-KG`・`Кыргызча`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **65 アプリUI言語到達**・**65 Play ストア掲載言語到達**・**195 公開ページ到達**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.61（コード104）— 2026年12月23日 自動公開完了**
  - モンゴル語（`mn` / `mn-MN`・`Монгол`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **64 アプリUI言語**・**64 Play ストア掲載言語**・**192 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.60（コード103）— 2026年12月22日 自動公開完了**
  - アルメニア語（`hy` / `hy-AM`・`Հայերեն`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **63 アプリUI言語**・**63 Play ストア掲載言語**・**189 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.59（コード102）— 2026年12月22日 自動公開完了**
  - ジョージア語（`ka` / `ka-GE`・`ქართული`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **62 アプリUI言語**・**62 Play ストア掲載言語**・**186 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.58（コード101）— 2026年12月22日 自動公開完了**
  - ウズベク語（`uz` / `O'zbekcha`）のアプリUIおよび GitHub Pages を追加（計 **61 アプリUI言語**・**183 公開ページ**。Google Play Console が `uz` をストア掲載言語として非対応のため Play ストア掲載は **61 言語** を維持）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.57（コード100）— 2026年12月22日 自動公開完了**
  - アゼルバイジャン語（`az` / `az-AZ`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **60 アプリUI言語到達**・**61 Play ストア掲載言語**・**180 公開ページ到達**・ビルドコード 100）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.56（コード99）— 2026年12月21日 自動公開完了**
  - カザフ語（`kk`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **59 アプリUI言語**・**60 Play ストア掲載言語到達**・**177 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.55（コード98）— 2026年12月21日 自動公開完了**
  - アルバニア語（`sq`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **58 アプリUI言語**・**59 Play ストア掲載言語**・**174 公開ページ**）。
  - Google Play 配信対象は **177か国・地域**（中国本土は除外）を維持（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.54（コード97）— 2026年12月19日 自動公開完了**
  - マケドニア語（`mk` / `mk-MK`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **57 アプリUI言語**・**58 Play ストア掲載言語**・**171 公開ページ**）。
  - 北マケドニアおよび「その他の地域」を追加し、Google Play 配信対象を **177か国・地域**（中国本土は意図的に配信対象外）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.53（コード96）— 2026年12月19日 自動公開完了**
  - ラーオ語（`lo` / `lo-LA`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **56 アプリUI言語**・**57 Play ストア掲載言語**・**168 公開ページ**）。
  - モンゴル・ラオス・ロシアの 3 地域を追加し、Google Play 配信対象を **175か国・地域**（全 178 地域中・残り 3 地域）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.52（コード95）— 2026年12月19日 自動公開完了**
  - ビルマ語（`my` / `my-MM`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **55 アプリUI言語**・**56 Play ストア掲載言語**・**165 公開ページ**）。
  - ベラルーシ・ボスニア・ヘルツェゴビナ・ミャンマー (ビルマ) の 3 地域を追加し、Google Play 配信対象を **172か国・地域**（全 178 地域中・残り 6 地域）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.51（コード94）— 2026年12月18日 自動公開完了**
  - クメール語（`km` / `km-KH`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **54 アプリUI言語**・**55 Play ストア掲載言語**・**162 公開ページ**）。
  - トルクメニスタン・バチカン市国・ベネズエラの 3 地域を追加し、Google Play 配信対象を **169か国・地域**（全 178 地域中・残り 9 地域）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.50（コード93）— 2026年12月18日 自動公開完了**
  - シンハラ語（`si` / `si-LK`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **53 アプリUI言語**・**54 Play ストア掲載言語**・**159 公開ページ**）。
  - スリランカ・スーダン・ソマリアの 3 地域を追加し、Google Play 配信対象を **166か国・地域**（全 178 地域中・残り 12 地域）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.49（コード92）— 2026年12月18日 自動公開完了**
  - パンジャーブ語（`pa`・グルムキー文字）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **52 アプリUI言語**・**53 Play ストア掲載言語**・**156 公開ページ**）。
  - カンボジア・キューバ・スリナムの 3 地域を追加し、Google Play 配信対象を **163か国・地域**（全 178 地域中・残り 15 地域）へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.48（コード91）— 2026年12月18日 自動公開完了**
  - マラヤーラム語（`ml` / `ml-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **51 アプリUI言語**・**52 Play ストア掲載言語**・**153 公開ページ**）。
  - ジブラルタル・アルバ・イランの 3 地域を追加し、Google Play 配信対象が **160か国・地域** に到達（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.47（コード90）— 2026年12月18日 自動公開完了**
  - カンナダ語（`kn` / `kn-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **50 アプリUI言語到達**・**51 Play ストア掲載言語**・**150 公開ページ到達**）。
  - サンマリノ・モナコ・リヒテンシュタインの 3 地域を追加し、Google Play 配信対象を **157か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.46（コード89）— 2026年12月17日 自動公開完了**
  - グジャラート語（`gu`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **49 アプリUI言語**・**50 Play ストア掲載言語到達**・**147 公開ページ**）。
  - ソロモン諸島・ミクロネシア連邦・モルディブの 3 地域を追加し、Google Play 配信対象を **154か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.45（コード88）— 2026年12月17日 自動公開完了**
  - マラーティー語（`mr` / `mr-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **48 アプリUI言語**・**49 Play ストア掲載言語**・**144 公開ページ**）。
  - バヌアツ・サモア・トンガの 3 地域を追加し、Google Play 配信対象が **151か国・地域**（150 地域突破）に到達（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.44（コード87）— 2026年12月16日 自動公開完了**
  - ウルドゥー語（`ur`・RTL）のアプリUI（RTL ミラーリング確認済み）・`dir="rtl"` GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **47 アプリUI言語**・**48 Play ストア掲載言語**・**141 公開ページ**）。
  - パキスタン・エリトリア・パプアニューギニアの 3 地域を追加し、Google Play 配信対象を **148か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.43（コード86）— 2026年12月16日 自動公開完了**
  - ペルシャ語（`fa`・RTL）のアプリUI（RTL ミラーリング確認済み）・`dir="rtl"` GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **46 アプリUI言語**・**47 Play ストア掲載言語**・**138 公開ページ**、フェーズ 4 開始）。
  - タジキスタン・ジブチ・コモロの 3 地域を追加し、Google Play 配信対象を **145か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.42（コード85）— 2026年12月15日 自動公開完了**
  - ヘブライ語（`iw` / `he` / `iw-IL`・RTL）のアプリUI（4 複数形対応・RTL ミラーリング確認済み）・`dir="rtl"` GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **45 アプリUI言語**・**46 Play ストア掲載言語**・**135 公開ページ**、フェーズ 3 RTL 対応コンプリート）。
  - イスラエル・イエメン・リビアの 3 地域を追加し、Google Play 配信対象が **142か国・地域** に到達（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.41（コード84）— 2026年12月15日 自動公開完了**
  - アラビア語（`ar`・RTL）のアプリUI（6 複数形対応・RTL ミラーリングおよび PDF 読書方向との独立制御を確認済み）・`dir="rtl"` GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **44 アプリUI言語**・**45 Play ストア掲載言語**・**132 公開ページ**、フェーズ 3 RTL 対応開始）。
  - アルジェリア・イラク・レバノンの 3 地域を追加し、Google Play 配信対象を **139か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.40（コード83）— 2026年12月14日 自動公開完了**
  - 欧州ポルトガル語（`pt-PT` / `values-pt-rPT`）のアプリUI・GitHub Pages（`samples/pt/#pt_pt` 専用サンプルリンク連携）・Google Play ストア掲載文およびスクリーンショットを追加（計 **43 アプリUI言語**・**44 Play ストア掲載言語**・**129 公開ページ**、フェーズ 2 全 6 言語コンプリート）。
  - カーボベルデ・ギニアビサウ・ガンビアの 3 地域を追加し、Google Play 配信対象を **136か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.39（コード82）— 2026年12月14日 自動公開完了**
  - カタルーニャ語（`ca`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **42 アプリUI言語**・**43 Play ストア掲載言語**・**126 公開ページ**）。
  - コンゴ民主共和国（キンシャサ）・シエラレオネ・リベリアの 3 地域を追加し、Google Play 配信対象を **133か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.38（コード81）— 2026年12月14日 自動公開完了**
  - テルグ語（`te` / `te-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **41 アプリUI言語**・**42 Play ストア掲載言語**・**123 公開ページ**）。
  - ギニア・コンゴ共和国（ブラザビル）・チャドの 3 地域を追加し、Google Play 配信対象が **130か国・地域** に到達（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.37（コード80）— 2026年12月14日 自動公開完了**
  - タミル語（`ta` / `ta-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **40 アプリUI言語**・**41 Play ストア掲載言語**・**120 公開ページ**到達）。
  - マリ・ブルキナファソ・ニジェールの 3 地域を追加し、Google Play 配信対象を **127か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.36（コード79）— 2026年12月13日 自動公開完了**
  - ベンガル語（`bn` / `bn-BD`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **39 アプリUI言語**・**40 Play ストア掲載言語**・**117 公開ページ**）。
  - バングラデシュ・トーゴ・ガボンの 3 地域を追加し、Google Play 配信対象を **124か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.35（コード78）— 2026年12月11日 自動公開完了**
  - スワヒリ語（`sw`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **38 アプリUI言語**・**39 Play ストア掲載言語**・**114 公開ページ**、フェーズ 2 開始）。
  - エチオピア・アンゴラ・ベナンの 3 地域を追加し、Google Play 配信対象を **121か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.34（コード77）— 2026年12月11日 自動公開完了**
  - セルビア語（`sr`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **37 アプリUI言語**・**38 Play ストア掲載言語**・**111 公開ページ**、フェーズ 1 全 7 言語コンプリート）。
  - セルビア・モルドバ・アルバニアの 3 地域を追加し、Google Play 配信対象を **118か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.33（コード76）— 2026年12月10日 自動公開完了**
  - エストニア語（`et`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **36 アプリUI言語**・**37 Play ストア掲載言語**・**108 公開ページ**、バルト 3 国言語コンプリート）。
  - アルメニア・ウズベキスタン・キルギスの 3 地域を追加し、Google Play 配信対象を **115か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.32（コード75）— 2026年12月10日 自動公開完了**
  - ラトビア語（`lv`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **35 アプリUI言語**・**36 Play ストア掲載言語**・**105 公開ページ**）。
  - カザフスタン・アゼルバイジャン・ジョージアの 3 地域を追加し、Google Play 配信対象を **112か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.31（コード74）— 2026年12月10日 自動公開完了**
  - リトアニア語（`lt`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **34 アプリUI言語**・**35 Play ストア掲載言語**・**102 公開ページ**、全 102 ページの言語切替 `<select>` を完全正規化）。
  - オマーン・バーレーン・ヨルダンの 3 地域を追加し、Google Play 配信対象を **109か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.30（コード73）— 2026年12月10日 自動公開完了**
  - スロベニア語（`sl`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **33 アプリUI言語**・**34 Play ストア掲載言語**・**99 公開ページ**）。
  - サウジアラビア・カタール・クウェートの 3 地域を追加し、Google Play 配信対象を **106か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.29（コード72）— 2026年12月10日 自動公開完了**
  - ブルガリア語（`bg`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **32 アプリUI言語**・**33 Play ストア掲載言語**・**96 公開ページ**）。
  - モザンビーク・エジプト・アラブ首長国連邦の 3 地域を追加し、Google Play 配信対象を **103か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.28（コード71）— 2026年12月10日 自動公開完了**
  - クロアチア語（`hr`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **31 アプリUI言語**・**32 Play ストア掲載言語**・**93 公開ページ**）、あわせて `TipScreen.kt`・`DeviceTestRunner.kt` の Kotlin コンパイラ警告 2 件を解消（警告 0 件化）。
  - カメルーン・コートジボワール・ジンバブエ・モロッコ・チュニジアの 5 地域を追加し、Google Play 配信対象が **100か国・地域** に到達（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.27（コード70）— 2026年12月9日 自動公開完了**
  - スロバキア語（`sk`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **30 アプリUI言語**・**31 Play ストア掲載言語**・**90 公開ページ**達成）。
  - ザンビア・セネガル・ルワンダを追加し、Google Play 配信対象を **95か国・地域** へ拡大。あわせてサイドロード試験公開版も [`v2.1.27-sideload-test.1`](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.27-sideload-test.1) へ更新（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.26（コード69）— 2026年12月9日 自動公開完了**
  - ウクライナ語（`uk`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **29 アプリUI言語**・**30 Play ストア掲載言語**・**87 公開ページ**）。
  - ウクライナ・タンザニア・ウガンダを追加し、Google Play 配信対象を **92か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.25（コード68）— 2026年12月9日 自動公開完了**
  - トルコ語（`tr` / `tr-TR`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **28 アプリUI言語**・**29 Play ストア掲載言語**・**84 公開ページ**）。
  - トルコ・ケニア・ナイジェリアを追加し、Google Play 配信対象を **89か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.24（コード67）— 2026年12月8日 自動公開完了**
  - フィンランド語（`fi` / `fi-FI`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **27 アプリUI言語**・**28 Play ストア掲載言語**・**81 公開ページ**、北欧 4 言語コンプリート）。
  - ガーナ・セーシェル・ナミビアを追加し、Google Play 配信対象を **86か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.23（コード66）— 2026年12月8日 自動公開完了**
  - ノルウェー語ブークモール（`nb` / `no-NO`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **26 アプリUI言語**・**27 Play ストア掲載言語**・**78 公開ページ**）。
  - フィジー・ボツワナ・モーリシャスを追加し、Google Play 配信対象を **83か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.22（コード65）— 2026年12月7日 自動公開完了**
  - デンマーク語（`da` / `da-DK`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **25 アプリUI言語**・**26 Play ストア掲載言語**・**75 公開ページ**）。
  - ドミニカ国・英領ヴァージン諸島・ハイチを追加し、Google Play 配信対象を **80か国・地域** へ拡大（管理対象の公開オフによる審査通過後自動公開・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.21（コード64）— 2026年12月7日 公開完了**
  - ギリシャ語（`el` / `el-GR`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **24 アプリUI言語**・**25 Play ストア掲載言語**・**72 公開ページ**）。
  - グレナダ・セントクリストファー・ネーヴィス・タークス・カイコス諸島を追加し、Google Play 配信対象を **77か国・地域** へ拡大（`en-US` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.20（コード63）— 2026年12月7日 公開完了**
  - ルーマニア語（`ro`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **23 アプリUI言語**・**24 Play ストア掲載言語**・**69 公開ページ**）。
  - アンティグア・バーブーダ・ケイマン諸島・セントルシアを追加し、Google Play 配信対象を **74か国・地域** へ拡大（`en-US` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.19（コード62）— 2026年12月5日 公開完了**
  - ハンガリー語（`hu` / `hu-HU`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **22 アプリUI言語**・**23 Play ストア掲載言語**・**66 公開ページ**）。
  - バハマ・バミューダ・ベリーズを追加し、Google Play 配信対象を **71か国・地域** へ拡大。あわせてサイドロード試験公開版も [`v2.1.19-sideload-test.1`](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.19-sideload-test.1) へ更新（管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.18（コード61）— 2026年12月4日 公開完了**
  - チェコ語（`cs` / `cs-CZ`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **21 アプリUI言語**・**22 Play ストア掲載言語**・**63 公開ページ**）。
  - アイスランド・ジャマイカ・トリニダード・トバゴを追加し、Google Play 配信対象を **68か国・地域** へ拡大（`en-US` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.17（コード60）— 2026年12月4日 公開完了**
  - スウェーデン語（`sv` / `sv-SE`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **20 アプリUI言語**・**21 Play ストア掲載言語**・**60 公開ページ**）。
  - エルサルバドル・ホンジュラス・ニカラグアを追加し、Google Play 配信対象を **65か国・地域** へ拡大（`es-419` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.16（コード59）— 2026年12月4日 公開完了**
  - マレー語（`ms`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **19 アプリUI言語**・**20 Play ストア掲載言語**・**57 公開ページ**）。
  - グアテマラ・パラグアイ・ボリビアを追加し、Google Play 配信対象を **62か国・地域** へ拡大（`es-419` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.15（コード58）— 2026年12月3日 公開完了**
  - オランダ語（`nl` / `nl-NL`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **18 アプリUI言語**・**19 Play ストア掲載言語**・**54 公開ページ**）。
  - 南アフリカ・パナマ・ドミニカ共和国を追加し、Google Play 配信対象を **59か国・地域** へ拡大（管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.14（コード57）— 2026年12月3日 公開完了**
  - ヒンディー語（`hi` / `hi-IN`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **17 アプリUI言語**・**18 Play ストア掲載言語**・**51 公開ページ**）。
  - エクアドル・ウルグアイ・コスタリカを追加し、Google Play 配信対象を **56か国・地域** へ拡大（`es-419` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.13（コード56）— 2026年12月3日 公開完了**
  - ポーランド語（`pl` / `pl-PL`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショットを追加（計 **16 アプリUI言語**・**48 公開ページ**）。
  - アルゼンチン・ペルーを追加し、Google Play 配信対象を **53か国・地域** へ拡大（`es-419` 掲載対応・管理対象の公開オン維持・現地アカウント実インストール確認は公開条件外）。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.12（コード55）— 2026年12月3日 公開完了**
  - タイ語（`th`）のアプリUI・GitHub Pages・Google Play ストア掲載文およびスクリーンショット、ならびにラテンアメリカ・スペイン語（`es-419`）ストア掲載文を追加。
  - ブラジル・チリ・コロンビアを追加し、Google Play 配信対象を 48 → **51か国・地域** へ拡大。

- **v2.1.11（コード54）— 2026年11月28日17:03（日本時間）に製品版を公開**
  - 日本向けGoogle Playでバージョン2.1.11、更新日11月28日、英語のこよみバッジ名の表示切れ修正を伝える更新情報、インストール導線を確認しました。[Google Play（日本）](https://play.google.com/store/apps/details?id=com.github.tyamada.MihirakiPDFViewer_Android&hl=ja&gl=JP)
  - 管理対象の公開はオン。現地アカウントによる実インストール確認は保留です。[公開記録](docs/RELEASE_PREPARATION_PLAN.ja.md) · [Xの公開案内（@tyamada22）](https://x.com/tyamada22/status/2126588099912511610)

- **v2.1.10（コード53）— 2026年11月20日18:28（日本時間）公開済み**
  - アプリ内部のリソース最適化を改善し、配布ファイルを軽量化。
  - 既存7か国・地域（日本・米国・韓国・台湾・香港・マカオ・カナダ）へ100%公開。管理対象の公開はオンを維持。
  - 2026年11月26日〜27日に配信対象を **48か国・地域** へ拡大（英・豪・NZ・SG・独・仏・伊、残りEUユーロ圏18か国、欧州非ユーロ圏8か国、メキシコ、アジア7か国を追加）し、USD基準の地域別価格ルールおよび多言語ストア掲載・スクリーンショットを整備・公開完了。
  - 台湾・香港・マカオ・カナダの現地アカウントによる実インストール確認は**保留・未実施**です。
  - [公開状況・検証範囲と公開後の確認](docs/RELEASE_READINESS_2.1.10_53.ja.md)。

- **v2.1.9（コード52）— 2026年11月20日6:59（日本時間）公開済み**
  - サンプルPDF一覧のオンライン更新、2027年12月31日（日本時間）までのこよみ無料付与、Play価格・購入状態の再取得、回転後のTalkBackフォーカス復帰を改善。
  - 英語・日本語・イタリア語の掲載文から、旧こよみ購入・プロモーションコード案内を削除。
  - 台湾・香港・マカオ・カナダは配布対象を維持。現地アカウントによる実インストール確認は**保留・未実施**です。
  - [公開状況と確認範囲](docs/RELEASE_READINESS_2.1.9_52.ja.md)。

以下は各検証当時の状態を保持した履歴です。


- **v2.1.5（コード45）— ローカルのリリース候補・未公開**
  - サンプル漫画を17言語地域区分・全51冊へ更新。ダウンロード検証を強化し、旧PDFを保持。
  - [リリース準備と実機確認手順](docs/SAMPLE_PDF_V2_RELEASE_45.ja.md)。

- **v2.1.4（コード44）— 2026-11-02 内部テスト配信**
  - 文字拡大時の応援画面の表示切れ・スクロール不可を修正。商品説明と購入ボタンを縦に配置。Pixel 8a（Android 17）でスクロール・TalkBack・購入済み表示の再確認合格報告を受領。

- **v2.1.4（コード43）— 2026-11-02 内部テスト配信**
  - サンプルPDFの順序保存、翻訳・アイコン更新、読み上げ説明、狭い画面の検索、外部PDF遷移、設定保存を改善。
  - 実機での更新前後の保持・購入権利・TalkBackは確認中。製品版の公開告知ではありません。
- **v2.1.3（コード42）— 製品版の基準**
  - 内部テスト配信前に記録した製品版。過去の公開タグは[GitHub Releases](https://github.com/tyamada/MihirakiPDFViewer_Android/releases)を参照してください。

過去のREADMEでは異なる変更に2.1.3が繰り返し付いていたため、根拠のない旧版番号は割り当てず整理しました。元の記録はGit履歴で確認できます。応援購入はGoogle Playの非消耗型商品で、閲覧機能を制限するものではありません。

## 📄 ライセンス
このプロジェクトは MIT License の下でライセンスされています。詳細は [LICENSE](LICENSE) ファイルを参照してください。

---
*注: このアプリはローカルファイル閲覧用に最適化されており、ドキュメントをサーバーにアップロードすることはありません。*
