# Mihiraki: Two-Page PDF Reader for Android

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-Get%20it%20on-%2301875f?style=flat&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.github.tyamada.MihirakiPDFViewer_Android)
[![Sideload Trial APK](https://img.shields.io/badge/GitHub%20Releases-Sideload%20Trial%20APK-blue?style=flat&logo=android&logoColor=white)](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.64-sideload-test.1)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Qiita Series](https://img.shields.io/badge/Qiita-Series-%2355c500?style=flat&logo=qiita&logoColor=white)](https://qiita.com/tyamada22/stocks/8aeb6d899f7e0257f1d2)

English | [日本語](README_ja.md)

**Mihiraki: Two-Page PDF Reader** (MihirakiPDFViewer) is a modern, privacy-focused local PDF viewer for Android designed specifically for an optimal reading experience of two-page spreads and right-to-left (R2L) documents like Japanese Manga and Light Novels.

Built with **Kotlin**, **Jetpack Compose**, and **Material 3** following the **MVVM** architecture.

## Video guides

These videos are in English and open on YouTube.

- [Introduction](https://www.youtube.com/shorts/ethgkyCJqbI)
- [Complete quick guide](https://www.youtube.com/watch?v=I5tp84abV5o)
- [Tutorial playlist (5 videos)](https://www.youtube.com/watch?v=KhCn6C-lw7I&list=PLBBAqnUOZR-A)

## ✨ Features

- 📖 **Two-Page Spread Support**: Seamlessly view two pages side-by-side.
- 📑 **PDF Table of Contents (Outline) Tree Navigation**: Extract bookmarks and chapters from PDF metadata for instant chapter jumping.
- ☰ **Top Bar Dropdown Menu & Dedicated Screens**: Quick access to Settings, Help, Version, Diagnostics, and Support directly from the top bar dropdown menu, featuring an accordion Help screen and dedicated Version & Diagnostics hub screens.
- 🔄 **Auto-Detection**: Automatically detects page layout (Single/Spread) and reading direction (L2R/R2L) from PDF metadata.
- 🇯🇵 **R2L Support**: Native support for right-to-left reading order and right-bound book layouts.
- 🔍 **Powerful Search**: Fast text search with precise hit highlighting (yellow background and red border).
- 🛡️ **Privacy First**: PDF processing takes place on your device. Uses Storage Access Framework (SAF) to only access files you choose.
- 🚀 **Performant Rendering**: Uses Android's native `PdfRenderer` with a fallback to `PDFBox-Android` for maximum compatibility and features.
- 🎨 **Adaptive UI & Foldable Support**: Responsive design with `BoxWithConstraints` that adapts seamlessly across phones, tablets, and foldables.
- ♿ **Accessibility (A11y) & Automated Audits**: TalkBack semantics and automated Espresso AccessibilityChecks integrated into test suites.
- 🖱️ **Desktop Mouse & Edge-Click Navigation**: Intuitive page turning by clicking the left and right edges on desktop/mouse navigation mode, configurable in Settings.
- 📱 **Adaptive Portrait Display**: Automatically switches to single-page display in portrait orientation (defaulting to single-page on smartphones and spread on tablets, configurable in Settings).
- 📋 **Diagnostics & Persistent Logging**: In-app device diagnostic testing and local app log management (stored securely locally for up to 24 hours, with zero personal/file data logging and no automatic external transmission).

> [!NOTE]
> **Internet Connectivity**: Reading PDFs stored on your device works offline. Sample downloads, cloud storage, update checks, support purchases and purchase restoration require network access; opening external links also uses the network.

## 📱 Screenshots

| Viewer | Search | Reading settings | Page navigation | Display settings |
| :---: | :---: | :---: | :---: | :---: |
| ![Viewer](store_listing/screenshots/Smartphone_6.3/en_02_spread_landscape.png) | ![Search](store_listing/screenshots/Smartphone_6.3/en_04_search_portrait.png) | ![Reading settings](store_listing/screenshots/Smartphone_6.3/en_03_reading_settings_portrait.png) | ![Page navigation](store_listing/screenshots/Smartphone_6.3/en_05_page_navigation_portrait.png) | ![Display settings](store_listing/screenshots/Smartphone_6.3/en_06_display_settings_portrait.png) |

## 🛠 Tech Stack

- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **Design System**: [Material 3](https://m3.material.io/)
- **Architecture**: MVVM (Model-View-ViewModel)
- **PDF Engine**: Native `PdfRenderer` + [PDFBox-Android](https://github.com/TomRoush/PdfBox-Android)
- **Local Storage**: [Jetpack DataStore](https://developer.android.com/topic/libraries/architecture/datastore) (Preferences)
- **Navigation**: [Jetpack Navigation Compose](https://developer.android.com/jetpack/compose/navigation)
- **In-App Billing**: [Google Play Billing Library](https://developer.android.com/google/play/billing) (for developer support tips)

## 🚀 Getting Started

### Trial Sideload APK (Pre-release)

For users who cannot use Google Play or want to test direct APK installation, a trial sideload APK is published on [GitHub Releases (`v2.1.57-sideload-test.1`)](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.57-sideload-test.1) with `SHA256SUMS` and signing certificate verification details.

- Uses a separate package ID (`com.github.tyamada.MihirakiPDFViewer_Android.sideload`) and dedicated signing key, so it coexists cleanly with the Google Play edition.
- All PDF viewing features and the free Koyomi badge work identically; optional Google Play support purchases and Play in-app updates are disabled.

### Development setup, build and installation

- JDK 21. The Gradle daemon selects JetBrains JDK 21; the toolchain resolver downloads it if needed.
- Android SDK Platform 37.0, Build Tools 36.0.0 and Platform Tools.
- For IDE use, select Android Studio compatible with this repository's Gradle/AGP versions.
- Install the SDK using Android Studio's SDK Manager or the [official command-line tools](https://developer.android.com/tools/sdkmanager), and accept the SDK licenses.

```bash
git clone https://github.com/tyamada/MihirakiPDFViewer_Android.git
cd MihirakiPDFViewer_Android
# Set JAVA_HOME to JDK 21 and ANDROID_HOME to your Android SDK directory.
sdkmanager "platforms;android-37.0" "build-tools;36.0.0" "platform-tools"
sdkmanager --licenses
./gradlew assembleDebug lintDebug testDebugUnitTest
# Connect one test device with USB debugging enabled, or start one emulator.
./gradlew installDebug
```

Use `gradlew.bat` on Windows. Set the SDK location through `ANDROID_HOME` or `sdk.dir=/absolute/path/to/Android/sdk` in the ignored `local.properties`. In Android Studio, open the project, sync Gradle and select Run. Android 8.0 (API 26) or later is required.

The APK is `app/build/outputs/apk/debug/app-debug.apk`. Debug builds use an automatically generated development key; the author's signing key is unnecessary. A Debug APK cannot replace the Play app with the same application ID and a different signature. Use a dedicated test device.

### Release signing

Generate your own distribution key. The author's private key is not distributed.

```bash
keytool -genkeypair -v -keystore /absolute/private/path/release-key.jks -alias release -keyalg RSA -keysize 3072 -validity 10000
```

Enter passwords interactively. Add the following to the ignored `local.properties`, replacing password placeholders with your own values:

```properties
signing.storeFile=/absolute/private/path/release-key.jks
signing.storePassword=YOUR_STORE_PASSWORD
signing.keyAlias=release
signing.keyPassword=YOUR_KEY_PASSWORD
```

Run `./gradlew bundleRelease` to create `app/build/outputs/bundle/release/app-release.aab`. Keep keys, passwords, `local.properties` and signed artifacts out of Git. Optional Python tooling dependencies are listed in `requirements-play-console.txt`; normal app builds do not require Play Console credentials.

## 📚 Sample PDFs

[Download sample PDFs](SAMPLE_PDF.md)

The sample guide links to the current catalog, with episodes and language editions listed on the download page. Each PDF uses a pinned release URL from the catalog.

## 🧪 Testing & Diagnostics
Run unit tests and instrumented UI tests. Test PDF files are available [here](https://1drv.ms/f/c/7a27b2713c2c2c38/IgDLhBYHJMKbRrvH92OpdA6jAQ4VUZNjFrJhqSYs9W4-BTo?e=JaNqSa).
```bash
./gradlew test
./gradlew connectedAndroidTest
```
- **Installed Play app evidence (no installation or app-data changes)**: `python3 scripts/run_device_tests_and_save.py --serial DEVICE_SERIAL` records the installed version and selected device properties in `logs/`. This is evidence collection, not a functional test pass. Follow the [manual update checklist](docs/DEVICE_TEST_CHECKLIST.ja.md) for settings retention, purchases and TalkBack.
- **Debug automation on a dedicated test device**: `python3 scripts/run_device_tests_and_save.py --serial DEVICE_SERIAL --mode debug` builds and installs Debug with data retention, then runs startup, unit, instrumentation and Python checks. A Play installation is protected from replacement. For a clean Debug test only, add `--clean-install --confirm-clean DEVICE_SERIAL`; this deletes the test app’s data. Every required failure returns a nonzero status. Manual checks remain pending and the compatibility list is never automatically overwritten.
- See the [device testing guide](DEV_TESTING_GUIDE.md) for environment setup, reports and limitations. Review logs before sharing.
- **In-App Diagnostics**: Access "Testing & Diagnostics" in Settings to inspect real-time memory usage and rolling application logs (`AppLogger`).
- **Performance & Stress Tests**: Includes automated memory tracking, rapid page navigation stress tests, and multi-document switching stability tests.

## 🤖 CI (Continuous Integration)
An automated build and test verification pipeline is established using GitHub Actions (`.github/workflows/ci.yml`).
- **Target Branches**: `main`, `testing` (on push and pull requests)
- **Checks Performed**:
  - JDK 21 environment setup
  - Debug APK build (`./gradlew assembleDebug`)
  - Android Lint (`./gradlew lintDebug`)
  - JVM unit tests execution (`./gradlew testDebugUnitTest`)
  - Translation/resource, store metadata and public-page validation; device runner regression tests
  - Test and Lint reports saved as CI artifacts; no signing keys are required

## 📋 Verification List
Device compatibility and verification results tested by developers and users are documented in [VERIFICATION_LIST.md](VERIFICATION_LIST.md).

## 💖 Support the Developer
Optional Bronze, Silver and Gold tips support development and provide commemorative badges. New sales of the Koyomi badge ended on November 19, 2026; existing badges are retained. Automatic free grants through December 31, 2027 (Japan time) and badge details were introduced in 2.1.9 (52), published on November 20, 2026 at 06:59 JST, and remain available in the current 2.1.64 (107). See [the Koyomi policy and verification record](docs/KOYOMI_FREE_BADGE_2026-11-19.ja.md).

## 🐛 Reporting Issues & Bug Reports
If you encounter any bugs, crashes, or unexpected behavior, please open an issue on [GitHub Issues](https://github.com/tyamada/MihirakiPDFViewer_Android/issues). 
When reporting an issue, please include:
1. **App Version & Build Code** (e.g., v2.1.4, Code 43)
2. **Device Model & Android Version** (e.g., Pixel 8, Android 15)
3. **Steps to Reproduce** the problem
4. **Diagnostic Logs**: Copy or share app logs from **Settings > Testing & Diagnostics** Review logs and remove private information before attaching them.

## 📖 Qiita Series / Articles
Development articles and series logs are available in the [Qiita Series Stock List](https://qiita.com/tyamada22/stocks/8aeb6d899f7e0257f1d2).

## 🤖 Developed with AI
This project was developed with the assistance of AI:
- **Initial Code Generation**: [ChatGPT](https://chat.openai.com/)
- **Modifications, Feature Implementation & Bug Fixes**: [Gemini 3.0 Flash Preview](https://deepmind.google/technologies/gemini/flash/) (via Android Studio)

## 📜 Version History

- **Store Listing Update — published December 25, 2026 (v2.1.64 / Code 107 unchanged)**
  - Added all remaining 10 Google Play Console regional store listing variants (`en-AU`, `en-CA`, `en-GB`, `en-IN`, `en-SG`, `en-ZA`, `fr-CA`, `es-US`, `zh-HK`, `ms-MY`) with localized screenshots, reaching **84 Google Play store listing locales (100% of Google Play Console locales)** alongside **74 app UI languages**, **222 localized GitHub Pages**, and **177 countries/regions** (China mainland remains excluded). Auto-published with managed publishing off. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.64 (Code 107) — published December 23, 2026**
  - Added all remaining 8 distinct Google Play Console languages: Russian (`ru` / `ru-RU`), Afrikaans (`af`), Amharic (`am`), Basque (`eu` / `eu-ES`), Galician (`gl` / `gl-ES`), Icelandic (`is` / `is-IS`), Zulu (`zu`), and Romansh (`rm`) — including app UI, GitHub Pages help/privacy pages, and Google Play store listings + screenshots (reaching **74 app UI languages**, **74 Google Play store listings**, and **222 localized GitHub Pages**, covering every distinct language supported by Google Play Console plus Uzbek).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.63 (Code 106) — published December 23, 2026**
  - Added Belarusian (`be`, `Беларуская`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **66 app UI languages**, **66 Google Play store listing languages**, and **198 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.62 (Code 105) — published December 23, 2026**
  - Added Kyrgyz (`ky` / `ky-KG`, `Кыргызча`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (reaching the **65 app UI languages**, **65 Google Play store listing languages**, and **195 localized GitHub Pages** milestone).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.61 (Code 104) — published December 23, 2026**
  - Added Mongolian (`mn` / `mn-MN`, `Монгол`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **64 app UI languages**, **64 Google Play store listing languages**, and **192 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.60 (Code 103) — published December 22, 2026**
  - Added Armenian (`hy` / `hy-AM`, `Հայերեն`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **63 app UI languages**, **63 Google Play store listing languages**, and **189 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.59 (Code 102) — published December 22, 2026**
  - Added Georgian (`ka` / `ka-GE`, `ქართული`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **62 app UI languages**, **62 Google Play store listing languages**, and **186 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.58 (Code 101) — published December 22, 2026**
  - Added Uzbek (`uz`, `O'zbekcha`) app UI and GitHub Pages help/privacy pages (now **61 app UI languages** and **183 localized GitHub Pages**; Google Play Store listings remain at **61 languages** because Play Console does not offer `uz` as a store listing locale).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.57 (Code 100) — published December 22, 2026**
  - Added Azerbaijani (`az` / `az-AZ`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (reaching the **60 app UI languages** & **180 localized GitHub Pages** milestone, **61 Google Play store listing languages**, and **versionCode 100**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.56 (Code 99) — published December 21, 2026**
  - Added Kazakh (`kk`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **59 app UI languages**, **60 Google Play store listing languages** milestone, and **177 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.55 (Code 98) — published December 21, 2026**
  - Added Albanian (`sq`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **58 app UI languages**, **59 Google Play store listing languages**, and **174 localized GitHub Pages**).
  - Maintained Google Play distribution across **177 countries/regions** (China mainland remains excluded; no region or price changes). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.54 (Code 97) — published December 19, 2026**
  - Added Macedonian (`mk` / `mk-MK`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **57 app UI languages**, **58 Google Play store listing languages**, and **171 localized GitHub Pages**).
  - Expanded Google Play distribution to **177 countries/regions** (all regions except China mainland, which is intentionally excluded) by adding North Macedonia (`mk-MK`) and Rest of the World (`その他の地域`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.53 (Code 96) — published December 19, 2026**
  - Added Lao (`lo` / `lo-LA`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **56 app UI languages**, **57 Google Play store listing languages**, and **168 localized GitHub Pages**).
  - Expanded Google Play distribution to **175 countries/regions** (3 undelivered remaining out of 178) by adding Mongolia (`en-US`), Laos (`lo-LA`), and Russia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.52 (Code 95) — published December 19, 2026**
  - Added Burmese (`my` / `my-MM`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **55 app UI languages**, **56 Google Play store listing languages**, and **165 localized GitHub Pages**).
  - Expanded Google Play distribution to **172 countries/regions** (6 undelivered remaining out of 178) by adding Belarus (`en-US`), Bosnia and Herzegovina (`hr`), and Myanmar (Burma) (`my-MM`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.51 (Code 94) — published December 18, 2026**
  - Added Khmer (`km` / `km-KH`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **54 app UI languages**, **55 Google Play store listing languages**, and **162 localized GitHub Pages**).
  - Expanded Google Play distribution to **169 countries/regions** (9 undelivered remaining out of 178) by adding Turkmenistan (`en-US`), Vatican City (`it-IT`), and Venezuela (`es-419`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.50 (Code 93) — published December 18, 2026**
  - Added Sinhala (`si` / `si-LK`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **53 app UI languages**, **54 Google Play store listing languages**, and **159 localized GitHub Pages**).
  - Expanded Google Play distribution to **166 countries/regions** (12 undelivered remaining out of 178) by adding Sri Lanka (`si-LK`), Sudan (`ar`), and Somalia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.49 (Code 92) — published December 18, 2026**
  - Added Punjabi (`pa`, Gurmukhi) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **52 app UI languages**, **53 Google Play store listing languages**, and **156 localized GitHub Pages**).
  - Expanded Google Play distribution to **163 countries/regions** (15 undelivered remaining out of 178) by adding Cambodia (`en-US`), Cuba (`es-419`), and Suriname (`nl-NL`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.48 (Code 91) — published December 18, 2026**
  - Added Malayalam (`ml` / `ml-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **51 app UI languages**, **52 Google Play store listing languages**, and **153 localized GitHub Pages**).
  - Expanded Google Play distribution to **160 countries/regions** (reaching the 160-region milestone) by adding Gibraltar (`en-US`), Aruba (`nl-NL`), and Iran (`fa`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.47 (Code 90) — published December 18, 2026**
  - Added Kannada (`kn` / `kn-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (reaching the **50 app UI languages** milestone, **51 Google Play store listing languages**, and **150 localized GitHub Pages**).
  - Expanded Google Play distribution to **157 countries/regions** by adding San Marino (`it-IT`), Monaco (`fr-FR`), and Liechtenstein (`de-DE`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.46 (Code 89) — published December 17, 2026**
  - Added Gujarati (`gu`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **49 app UI languages**, **50 Google Play store listing languages**, and **147 localized GitHub Pages**).
  - Expanded Google Play distribution to **154 countries/regions** by adding the Solomon Islands (`en-US`), Micronesia (`en-US`), and the Maldives (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.45 (Code 88) — published December 17, 2026**
  - Added Marathi (`mr` / `mr-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **48 app UI languages**, **49 Google Play store listing languages**, and **144 localized GitHub Pages**).
  - Expanded Google Play distribution to **151 countries/regions** (passing the 150-region milestone) by adding Vanuatu (`en-US`), Samoa (`en-US`), and Tonga (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.44 (Code 87) — published December 16, 2026**
  - Added Urdu (`ur`, RTL) app UI (with RTL mirroring verified), `dir="rtl"` GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **47 app UI languages**, **48 Google Play store listing languages**, and **141 localized GitHub Pages**).
  - Expanded Google Play distribution to **148 countries/regions** by adding Pakistan (`ur`), Eritrea (`en-US`), and Papua New Guinea (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.43 (Code 86) — published December 16, 2026**
  - Added Persian (`fa`, RTL) app UI (with RTL mirroring verified), `dir="rtl"` GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **46 app UI languages**, **47 Google Play store listing languages**, and **138 localized GitHub Pages**, starting Phase 4).
  - Expanded Google Play distribution to **145 countries/regions** by adding Tajikistan (`fa`), Djibouti (`fr-FR`), and Comoros (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.42 (Code 85) — published December 15, 2026**
  - Added Hebrew (`iw` / `he` / `iw-IL`, RTL) app UI (with 4 CLDR plural forms and RTL mirroring verified), `dir="rtl"` GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **45 app UI languages**, **46 Google Play store listing languages**, and **135 localized GitHub Pages**, completing Phase 3 RTL support).
  - Expanded Google Play distribution to **142 countries/regions** by adding Israel (`iw-IL`), Yemen (`ar`), and Libya (`ar`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.41 (Code 84) — published December 15, 2026**
  - Added Arabic (`ar`, RTL) app UI (with 6 CLDR plural forms and RTL mirroring verified alongside independent R2L/L2R PDF reading direction), `dir="rtl"` GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **44 app UI languages**, **45 Google Play store listing languages**, and **132 localized GitHub Pages**, kicking off Phase 3 RTL support).
  - Expanded Google Play distribution to **139 countries/regions** by adding Algeria (`ar`), Iraq (`ar`), and Lebanon (`ar`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.40 (Code 83) — published December 14, 2026**
  - Added European Portuguese (`pt-PT` / `values-pt-rPT`) app UI, GitHub Pages help/privacy pages (with dedicated `samples/pt/#pt_pt` links), and Google Play store listing + screenshots (now **43 app UI languages**, **44 Google Play store listing languages**, and **129 localized GitHub Pages**, completing all 6 Phase 2 languages).
  - Expanded Google Play distribution to **136 countries/regions** by adding Cape Verde (`pt-PT`), Guinea-Bissau (`pt-PT`), and the Gambia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.39 (Code 82) — published December 14, 2026**
  - Added Catalan (`ca`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **42 app UI languages**, **43 Google Play store listing languages**, and **126 localized GitHub Pages**).
  - Expanded Google Play distribution to **133 countries/regions** by adding the Democratic Republic of the Congo (`fr-FR`), Sierra Leone (`en-US`), and Liberia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.38 (Code 81) — published December 14, 2026**
  - Added Telugu (`te` / `te-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **41 app UI languages**, **42 Google Play store listing languages**, and **123 localized GitHub Pages**).
  - Expanded Google Play distribution to **130 countries/regions** by adding Guinea (`fr-FR`), the Republic of the Congo (`fr-FR`), and Chad (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.37 (Code 80) — published December 14, 2026**
  - Added Tamil (`ta` / `ta-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **40 app UI languages**, **41 Google Play store listing languages**, and **120 localized GitHub Pages**).
  - Expanded Google Play distribution to **127 countries/regions** by adding Mali (`fr-FR`), Burkina Faso (`fr-FR`), and Niger (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.36 (Code 79) — published December 13, 2026**
  - Added Bengali (`bn` / `bn-BD`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **39 app UI languages**, **40 Google Play store listing languages**, and **117 localized GitHub Pages**).
  - Expanded Google Play distribution to **124 countries/regions** by adding Bangladesh (`bn-BD`), Togo (`fr-FR`), and Gabon (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.35 (Code 78) — published December 11, 2026**
  - Added Swahili (`sw`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **38 app UI languages**, **39 Google Play store listing languages**, and **114 localized GitHub Pages**, kicking off Phase 2).
  - Expanded Google Play distribution to **121 countries/regions** by adding Ethiopia (`en-US`), Angola (`pt-BR`), and Benin (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.34 (Code 77) — published December 11, 2026**
  - Added Serbian (`sr`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **37 app UI languages**, **38 Google Play store listing languages**, and **111 localized GitHub Pages**, completing all 7 Phase 1 European languages).
  - Expanded Google Play distribution to **118 countries/regions** by adding Serbia (`sr`), Moldova (`ro`), and Albania (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.33 (Code 76) — published December 10, 2026**
  - Added Estonian (`et`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **36 app UI languages**, **37 Google Play store listing languages**, and **108 localized GitHub Pages**, completing all 3 Baltic languages).
  - Expanded Google Play distribution to **115 countries/regions** by adding Armenia (`en-US`), Uzbekistan (`en-US`), and Kyrgyzstan (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.32 (Code 75) — published December 10, 2026**
  - Added Latvian (`lv`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **35 app UI languages**, **36 Google Play store listing languages**, and **105 localized GitHub Pages**).
  - Expanded Google Play distribution to **112 countries/regions** by adding Kazakhstan (`en-US`), Azerbaijan (`en-US`), and Georgia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.31 (Code 74) — published December 10, 2026**
  - Added Lithuanian (`lt`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **34 app UI languages**, **35 Google Play store listing languages**, and **102 localized GitHub Pages** with normalized single-select language pickers).
  - Expanded Google Play distribution to **109 countries/regions** by adding Oman (`en-US`), Bahrain (`en-US`), and Jordan (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.30 (Code 73) — published December 10, 2026**
  - Added Slovenian (`sl`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **33 app UI languages**, **34 Google Play store listing languages**, and **99 localized GitHub Pages**).
  - Expanded Google Play distribution to **106 countries/regions** by adding Saudi Arabia (`en-US`), Qatar (`en-US`), and Kuwait (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.29 (Code 72) — published December 10, 2026**
  - Added Bulgarian (`bg`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **32 app UI languages**, **33 Google Play store listing languages**, and **96 localized GitHub Pages**).
  - Expanded Google Play distribution to **103 countries/regions** by adding Mozambique (`pt-BR`), Egypt (`en-US`), and the United Arab Emirates (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.28 (Code 71) — published December 10, 2026**
  - Added Croatian (`hr`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **31 app UI languages**, **32 Google Play store listing languages**, and **93 localized GitHub Pages**), and resolved 2 Kotlin compiler warnings in `TipScreen.kt` and `DeviceTestRunner.kt`.
  - Expanded Google Play distribution to **100 countries/regions** by adding Cameroon (`fr-FR`), Côte d'Ivoire (`fr-FR`), Zimbabwe (`en-US`), Morocco (`fr-FR`), and Tunisia (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.27 (Code 70) — published December 9, 2026**
  - Added Slovak (`sk`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **30 app UI languages**, **31 Google Play store listing languages**, and **90 localized GitHub Pages**).
  - Expanded Google Play distribution to **95 countries/regions** by adding Zambia (`en-US`), Senegal (`fr-FR`), and Rwanda (`en-US`). Also updated the trial sideload pre-release to [`v2.1.27-sideload-test.1`](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.27-sideload-test.1). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.26 (Code 69) — published December 9, 2026**
  - Added Ukrainian (`uk`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **29 app UI languages**, **30 Google Play store listing languages**, and **87 localized GitHub Pages**).
  - Expanded Google Play distribution to **92 countries/regions** by adding Ukraine (`uk`), Tanzania (`en-US`), and Uganda (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.25 (Code 68) — published December 9, 2026**
  - Added Turkish (`tr` / `tr-TR`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **28 app UI languages**, **29 Google Play store listing languages**, and **84 localized GitHub Pages**).
  - Expanded Google Play distribution to **89 countries/regions** by adding Turkey (`tr-TR`), Kenya (`en-US`), and Nigeria (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.24 (Code 67) — published December 8, 2026**
  - Added Finnish (`fi` / `fi-FI`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **27 app UI languages**, **28 Google Play store listing languages**, and **81 localized GitHub Pages**).
  - Expanded Google Play distribution to **86 countries/regions** by adding Ghana (`en-US`), Seychelles (`en-US`), and Namibia (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.23 (Code 66) — published December 8, 2026**
  - Added Norwegian Bokmål (`nb` / `no-NO`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **26 app UI languages**, **27 Google Play store listing languages**, and **78 localized GitHub Pages**).
  - Expanded Google Play distribution to **83 countries/regions** by adding Fiji (`en-US`), Botswana (`en-US`), and Mauritius (`en-US`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.22 (Code 65) — published December 7, 2026**
  - Added Danish (`da` / `da-DK`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **25 app UI languages**, **26 Google Play store listing languages**, and **75 localized GitHub Pages**).
  - Expanded Google Play distribution to **80 countries/regions** by adding Dominica (`en-US`), the British Virgin Islands (`en-US`), and Haiti (`fr-FR`). Auto-published with managed publishing off; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.21 (Code 64) — published December 7, 2026**
  - Added Greek (`el` / `el-GR`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **24 app UI languages**, **25 Google Play store listing languages**, and **72 localized GitHub Pages**).
  - Expanded Google Play distribution to **77 countries/regions** by adding Grenada (`en-US`), Saint Kitts and Nevis (`en-US`), and the Turks and Caicos Islands (`en-US`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.20 (Code 63) — published December 7, 2026**
  - Added Romanian (`ro`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **23 app UI languages**, **24 Google Play store listing languages**, and **69 localized GitHub Pages**).
  - Expanded Google Play distribution to **74 countries/regions** by adding Antigua and Barbuda (`en-US`), the Cayman Islands (`en-US`), and Saint Lucia (`en-US`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.19 (Code 62) — published December 5, 2026**
  - Added Hungarian (`hu` / `hu-HU`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **22 app UI languages**, **23 Google Play store listing languages**, and **66 localized GitHub Pages**).
  - Expanded Google Play distribution to **71 countries/regions** by adding the Bahamas (`en-US`), Bermuda (`en-US`), and Belize (`en-US`). Also updated the trial sideload pre-release to [`v2.1.19-sideload-test.1`](https://github.com/tyamada/MihirakiPDFViewer_Android/releases/tag/v2.1.19-sideload-test.1). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.18 (Code 61) — published December 4, 2026**
  - Added Czech (`cs` / `cs-CZ`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **21 app UI languages**, **22 Google Play store listing languages**, and **63 localized GitHub Pages**).
  - Expanded Google Play distribution to **68 countries/regions** by adding Iceland (`en-US`), Jamaica (`en-US`), and Trinidad and Tobago (`en-US`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.17 (Code 60) — published December 4, 2026**
  - Added Swedish (`sv` / `sv-SE`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **20 app UI languages**, **21 Google Play store listing languages**, and **60 localized GitHub Pages**).
  - Expanded Google Play distribution to **65 countries/regions** by adding El Salvador (`es-419`), Honduras (`es-419`), and Nicaragua (`es-419`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.16 (Code 59) — published December 4, 2026**
  - Added Malay (`ms`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **19 app UI languages**, **20 Google Play store listing languages**, and **57 localized GitHub Pages**).
  - Expanded Google Play distribution to **62 countries/regions** by adding Guatemala (`es-419`), Paraguay (`es-419`), and Bolivia (`es-419`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.15 (Code 58) — published December 3, 2026**
  - Added Dutch (`nl` / `nl-NL`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **18 app UI languages**, **19 Google Play store listing languages**, and **54 localized GitHub Pages**).
  - Expanded Google Play distribution to **59 countries/regions** by adding South Africa (`en-US`), Panama (`es-419`), and the Dominican Republic (`es-419`). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.14 (Code 57) — published December 3, 2026**
  - Added Hindi (`hi` / `hi-IN`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **17 app UI languages**, **18 Google Play store listing languages**, and **51 localized GitHub Pages**).
  - Expanded Google Play distribution to **56 countries/regions** by adding Ecuador, Uruguay, and Costa Rica (with `es-419` store listing). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.13 (Code 56) — published December 3, 2026**
  - Added Polish (`pl` / `pl-PL`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots (now **16 app UI languages** and **48 localized GitHub Pages**).
  - Expanded Google Play distribution to **53 countries/regions** by adding Argentina and Peru (with `es-419` store listing). Managed publishing remains on; local-account install checks remain skipped. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md)

- **v2.1.12 (Code 55) — published December 3, 2026**
  - Added Thai (`th`) app UI, GitHub Pages help/privacy pages, and Google Play store listing + screenshots, plus Latin American Spanish (`es-419`) store listing.
  - Expanded Google Play distribution from 48 to **51 countries/regions** by adding Brazil, Chile, and Colombia.

- **v2.1.11 (Code 54) — published November 28, 2026 at 17:03 JST**
  - The Japanese Google Play listing showed version 2.1.11, the November 28 update date, the English Koyomi badge title clipping fix in What's new, and the install option. [Google Play (Japan)](https://play.google.com/store/apps/details?id=com.github.tyamada.MihirakiPDFViewer_Android&hl=ja&gl=JP)
  - Managed publishing remains on. Install verification with local accounts remains on hold. [Release record](docs/RELEASE_PREPARATION_PLAN.ja.md) · [X announcement by @tyamada22](https://x.com/tyamada22/status/2126588099912511610)

- **v2.1.10 (Code 53) — published November 20, 2026 at 18:28 JST**
  - Improved internal resource optimization to reduce the app package size.
  - Released at 100% in the existing seven countries/regions: Japan, the United States, South Korea, Taiwan, Hong Kong, Macau and Canada. Managed publishing remains on.
  - Expanded distribution on November 26–27, 2026 to **48 countries/regions** (adding the United Kingdom, Australia, New Zealand, Singapore, Germany, France, Italy, 18 remaining Eurozone countries, 8 non-EUR European countries, Mexico, and 7 Asian countries) alongside unified USD-based regional pricing and updated multilingual store listings/screenshots.
  - Actual installations using local-country accounts in Taiwan, Hong Kong, Macau and Canada remain **on hold and unverified**.
  - [Publication status, verification scope and follow-up](docs/RELEASE_READINESS_2.1.10_53.ja.md).

- **v2.1.9 (Code 52) — published November 20, 2026 at 06:59 JST**
  - Online sample PDF catalog updates, free Koyomi badge grants through December 31, 2027 (Japan time), refreshed Play prices/purchase status, and TalkBack focus restoration after rotation.
  - The English, Japanese and Italian store descriptions no longer advertise Koyomi purchases or promotional codes.
  - Taiwan, Hong Kong, Macau and Canada remain distribution targets. Actual installations using local-country accounts are **on hold**, not verified.
  - [Release status and verification scope](docs/RELEASE_READINESS_2.1.9_52.ja.md).

The entries below retain the status recorded at the time of each historical check.


- **v2.1.5 (Code 45) — local release candidate, not published**
  - Updated sample manga to 51 PDFs in 17 language/region variants; verified downloads and retained legacy PDFs.
  - [Release preparation and device checks](docs/SAMPLE_PDF_V2_RELEASE_45.ja.md).

- **v2.1.4 (Code 44) — internal testing, 2026-11-02**
  - Fixed the enlarged-font Support screen: scroll through all tiers, with product details and purchase controls arranged vertically. The support scrolling, TalkBack and purchased-status retest passed on Pixel 8a (Android 17), as reported by the tester.

- **v2.1.4 (Code 43) — internal testing, 2026-11-02**
  - Saved sample PDF sorting, translation and icon updates, improved screen reader labels, compact search controls, external PDF navigation and settings persistence.
  - Physical-device update retention, purchase restoration and TalkBack checks are in progress. This is not a production release announcement.
- **v2.1.3 (Code 42) — production baseline**
  - The production version recorded before the internal test rollout. See [GitHub Releases](https://github.com/tyamada/MihirakiPDFViewer_Android/releases) for older published tags.

Older README entries repeated version 2.1.3 for unrelated changes. They have been removed rather than assigning unsupported historical version numbers. The Git history retains the original records. Support purchases are non-consumable Google Play products; they do not unlock reading features.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Note: This app is optimized for local file viewing and does not upload your documents to any server.*
