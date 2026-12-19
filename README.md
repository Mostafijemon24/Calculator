<p align="center">
  <img src=".github/assets/banner.svg" alt="Calculator — a premium dark-mode calculator for Android, built with React and Capacitor" width="100%">
</p>

<h1 align="center">Calculator</h1>

<p align="center">
  <b>A premium dark-mode calculator for Android, built with React, Vite and Capacitor.</b>
</p>

<p align="center">
  <a href="https://github.com/Mostafijemon24/Calculator/releases/latest"><img src="https://img.shields.io/github/v/release/Mostafijemon24/Calculator?label=Download%20APK&logo=android&color=3DDC84" alt="Download the latest APK"></a>
  <a href="https://github.com/Mostafijemon24/Calculator/actions/workflows/release-apk.yml"><img src="https://github.com/Mostafijemon24/Calculator/actions/workflows/release-apk.yml/badge.svg" alt="Build and release APK"></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white" alt="Capacitor 7">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT licence"></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#download">Download</a> ·
  <a href="#run-it-locally">Run locally</a> ·
  <a href="#build-the-android-apk">Build the APK</a> ·
  <a href="#বাংলায়-দ্রুত-শুরু">বাংলা</a>
</p>

<p align="center">
  <img src=".github/assets/screenshot.png" alt="Calculator running on a phone: dark keypad with AC, backspace, percent and the four operators" width="300">
</p>

## Features

- **Four operations** — add, subtract, multiply and divide, with a live expression preview.
- **AC, backspace and percent (%)** keys, plus decimal input.
- **Calculation history** saved on the device (`localStorage`), opened from the history icon.
- **Safe maths** — division by zero shows `Error` instead of `Infinity`; results are rounded to 12 significant digits so `0.1 + 0.2` reads `0.3`.
- **Mobile-first layout** — large touch targets and safe-area padding for notched phones.
- **Native Android app** through Capacitor, with automatic APK releases from GitHub Actions.

## Download

Open the [latest release](https://github.com/Mostafijemon24/Calculator/releases/latest) on your phone, download **`Calculator.apk`** and install it. Android will ask you to allow installs from your browser the first time.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19 + TypeScript, Tailwind CSS 4, shadcn/ui button primitives |
| Build | Vite 7 |
| Native shell | Capacitor 7 (Android), app ID `com.premium.calculator` |
| CI / release | GitHub Actions builds a release APK for every `v*` tag |

## Run it locally

Requirements: Node.js 20+.

```bash
git clone https://github.com/Mostafijemon24/Calculator.git
cd Calculator
npm install
npm run dev          # http://localhost:5173
```

## Build the Android APK

Requirements: [Android Studio](https://developer.android.com/studio) with the Android SDK, and a JDK (Android Studio's bundled `jbr` works).

```bash
npm run cap:sync                 # build the web app and copy it into android/
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

On Windows, `npm run android:apk` finds Android Studio's JDK and SDK for you and writes `local.properties`. To open the project in Android Studio (for a signed release build), run `npm run cap:android`.

### Automatic releases

Pushing a version tag builds the APK on GitHub and attaches it to a release:

```bash
git tag v1.0.4
git push origin v1.0.4
```

Step-by-step notes are in [GITHUB-RELEASE.md](GITHUB-RELEASE.md).

<details>
<summary><b>Troubleshooting</b></summary>

**`JAVA_HOME is not set`** — point it at Android Studio's JDK for the current terminal:

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
```

**`SDK location not found`** — create `android/local.properties` with one line:

```properties
sdk.dir=C\:\\Users\\YOUR_USER\\AppData\\Local\\Android\\Sdk
```

</details>

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production |
| `npm run lint` | Run ESLint |
| `npm run cap:sync` | Build and sync the web app into the Android project |
| `npm run cap:android` | Sync, then open the project in Android Studio |
| `npm run android:apk` | Build a debug APK (Windows, PowerShell) |
| `npm run generate:icons` | Regenerate the app icons |

## Project structure

```text
src/
├── App.tsx               # screen layout, keypad and history panel
├── hooks/useCalculator.ts# calculator state machine
├── lib/calculator.ts     # pure maths and number formatting
└── components/ui/        # button primitives
android/                  # Capacitor Android project
scripts/                  # APK build, GitHub setup and icon scripts
.github/workflows/        # release-apk.yml
```

## বাংলায় দ্রুত শুরু

- **ফোনে ইনস্টল:** [Releases](https://github.com/Mostafijemon24/Calculator/releases/latest) পেজ থেকে `Calculator.apk` ডাউনলোড করে ইনস্টল করুন।
- **ওয়েবে চালাতে:** `npm install` তারপর `npm run dev`, ব্রাউজারে `http://localhost:5173` খুলুন।
- **APK বানাতে (Windows):** Android Studio ইনস্টল থাকলে `npm run android:apk` চালান।
- **নতুন রিলিজ:** `v*` ট্যাগ push করলে GitHub Actions নিজেই APK বানিয়ে রিলিজে যুক্ত করবে।

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
