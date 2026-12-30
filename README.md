<div align="center">

# TaskFlow (زندگی‌ساز)
### Offline-First Mobile Productivity, Time-Blocking & Financial Ledger Engine

[![Flutter](https://img.shields.io/badge/Flutter-3.35+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.9+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Architecture](https://img.shields.io/badge/Architecture-Clean_Architecture-00C7B7?style=for-the-badge)](#2-clean-architecture-data-flow)
[![State](https://img.shields.io/badge/State-BLoC_8.1-blueviolet?style=for-the-badge)](#5-architectural-patterns--security-hardening)
[![Encryption](https://img.shields.io/badge/Database-SQLCipher_AES--256-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](#5-architectural-patterns--security-hardening)
[![KeyStore](https://img.shields.io/badge/Key_Storage-Hardware_KeyStore_%2F_Keychain-10B981?style=for-the-badge)](#5-architectural-patterns--security-hardening)
[![Tests](https://img.shields.io/badge/Tests-119_Passing_(33_Suites)-success?style=for-the-badge)](#1-executive-summary--verified-engineering-highlights)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](./LICENSE)

<p align="center">
  <a href="https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0"><b>📦 Download Release v1.0.0 (3-ABI Android APKs)</b></a> •
  <a href="https://mahdi-portfolio-cyan.vercel.app/"><b>🌐 Author Portfolio (Mahdi Mohebi Nia)</b></a>
</p>

<p align="center">
  <a href="#-live-ui-showcase"><b>📱 Live UI Showcase</b></a> •
  <a href="#-english-documentation"><b>🇬🇧 English Documentation</b></a> •
  <a href="#-مستندات-جامع-معماری-فارسی"><b>🇮🇷 مستندات جامع معماری (فارسی)</b></a>
</p>

---

</div>

> **TaskFlow (`زندگی‌ساز`)** is an open-source, offline-first mobile productivity, Pomodoro focus, habit-tracking, and integer-precision financial ledger application built with **Flutter**, **Clean Architecture**, **BLoC**, **GetIt DI**, and **SQLCipher AES-256** encrypted persistence backed by **Android KeyStore / iOS Keychain**.

---

## 📱 Live UI Showcase

<div align="center">
<table>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/01-dashboard-timeline.png" width="210" alt="RTL Dashboard & Time-Blocking Timeline" /><br />
      <sub><b>1. RTL Time-Blocking</b><br />Signature Dark Timeline, Streak & Segmented Progress</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/02-task-board.png" width="210" alt="Task Board & Status Filtering" /><br />
      <sub><b>2. Task Board & Filters</b><br />Status Chips, Priority Badges & Subtask Checklists</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/03-pomodoro-focus.png" width="210" alt="Pomodoro Deep Work Focus Sheet" /><br />
      <sub><b>3. Pomodoro Deep Work</b><br />Active Focus Countdown & Frosted Glass Sheet</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/04-financial-analytics.png" width="210" alt="Rial Financial Ledger & Analytics" /><br />
      <sub><b>4. Financial Analytics</b><br />Integer-Precision Rial Budget & 7-Day Expense Chart</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/05-settings-vault.png" width="210" alt="Settings, Light Theme & Offline SQLite Vault" /><br />
      <sub><b>5. Offline Vault & Light UI</b><br />60 FPS Smart Render, Cloud Backup & SQLite Status</sub>
    </td>
  </tr>
</table>
</div>

---

## 🇬🇧 English Documentation

### 1. Executive Summary & Verified Engineering Highlights

**TaskFlow (زندگی‌ساز)** eliminates cloud-latency dependencies for daily execution by maintaining an ACID-compliant local relational database (SQLite Schema `v10`) encrypted at rest with **SQLCipher AES-256**. Every layer enforces strict compile-time type safety, functional `Result<T, Failure>` error handling, integer minor-unit financial calculations, and native Right-to-Left (RTL) Persian localization with Shamsi Jalali calendar formatting.

#### Verified Engineering Scorecard

| Engineering Dimension | Implementation & Standard | Verified Baseline |
| :--- | :--- | :--- |
| **Architectural Pattern** | Pure **Clean Architecture** (`Presentation` · `Domain` · `Data`) | `0` framework/DB imports in Domain layer |
| **State Management** | **BLoC** (`flutter_bloc ^8.1.6`) unidirectional streams + FIFO sequential concurrency | Race-free state transitions |
| **Database Encryption** | **SQLCipher AES-256** (`sqflite_sqlcipher`) on SQLite Schema `v10` | Encrypted at rest + `PRAGMA foreign_keys = ON` |
| **Cryptographic Key Custody** | **Hardware KeyStore / Keychain** via `DatabaseKeyManager` (`flutter_secure_storage`) | 256-bit `Random.secure()` Base64Url key |
| **Dependency Injection** | **GetIt DI** (`get_it ^8.0.0`) with parallel `Future.wait` startup bootstrapping | Thread-safe Singleton & Factory lifecycles |
| **Automated Test Coverage** | Unit, BLoC, SQLite FFI Integration, and Widget contract suites | **`33` test files / `119` automated Dart tests (`EXIT 0`)** |
| **Static Analysis Gate** | Strict Dart analyzer (`strict-casts`, `strict-inference`, `strict-raw-types`) | **`flutter analyze` — `0` errors, `0` warnings, `0` infos** |
| **Release Distribution** | Multi-architecture native Android split APKs (`v1.0.0`) | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| **Open-Source License** | Permissive **MIT License** | [`LICENSE`](./LICENSE) (`Copyright (c) 2026 Mahdi Mohebi Nia`) |

#### Direct Downloads & Portfolio Links
- **Release Binaries (3-ABI Android APKs — `v1.0.0`):** [https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0](https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0)
  - `app-arm64-v8a-release.apk` (Modern 64-bit ARM devices)
  - `app-armeabi-v7a-release.apk` (Legacy 32-bit ARM devices)
  - `app-x86_64-release.apk` (64-bit x86 emulators & tablets)
- **Architect & Engineering Portfolio:** [https://mahdi-portfolio-cyan.vercel.app/](https://mahdi-portfolio-cyan.vercel.app/)

---

### 2. Clean Architecture Data Flow

```mermaid
flowchart TD
    subgraph UI_Layer["Presentation Layer (Flutter & BLoC)"]
        UI["UI Screens & Widgets (Dual-Layout Signature / Classic RTL)"]
        Bloc["BLoC State Machines (Unidirectional & Sequential)"]
        UI -->|"Dispatches Immutable Events"| Bloc
        Bloc -->|"Emits Immutable States"| UI
    end

    subgraph Domain_Layer["Pure Domain Layer (Business Rules)"]
        UseCases["UseCases (Result<T, Failure> Contracts)"]
        Entities["Entities & Value Objects (TaskEntity, Money)"]
        RepoContracts["Abstract Repository Interfaces"]
        Bloc -->|"Invokes"| UseCases
        UseCases -->|"Returns Result"| Bloc
        UseCases -->|"Enforces Invariants"| Entities
        UseCases -->|"Depends on"| RepoContracts
    end

    subgraph Data_Layer["Data & Security Layer (Encrypted Persistence)"]
        RepoImpl["Repository Implementations"]
        DataSources["Local DataSources (DTO / SQLite Mapping)"]
        KeyMgr["DatabaseKeyManager (Android KeyStore / iOS Keychain)"]
        SQLCipher["SQLCipher Engine (SQLite v10 · AES-256)"]
        RepoContracts -.->|"Implemented by"| RepoImpl
        RepoImpl --> DataSources
        KeyMgr -->|"Derives & Injects 256-bit Key"| SQLCipher
        DataSources -->|"ACID Transactions & Indexed Queries"| SQLCipher
    end

    classDef uiStyle fill:#0A84FF,stroke:#0056B3,color:#FFFFFF,stroke-width:2px;
    classDef domainStyle fill:#10B981,stroke:#059669,color:#FFFFFF,stroke-width:2px;
    classDef dataStyle fill:#6366F1,stroke:#4F46E5,color:#FFFFFF,stroke-width:2px;
    class UI,Bloc uiStyle;
    class UseCases,Entities,RepoContracts domainStyle;
    class RepoImpl,DataSources,KeyMgr,SQLCipher dataStyle;
```

---

### 3. Technology Stack Matrix

| Domain / Layer | Technology | Version | Architectural Purpose |
| :--- | :--- | :--- | :--- |
| **Client SDK** | Flutter / Dart | `>=3.35.0` / `>=3.9.0 <4.0.0` | Native AOT compilation with 60/120 FPS adaptive rendering (`SmartRenderEngine`). |
| **Architecture** | Clean Architecture | 3-Tier Strict | Decoupled Presentation, Domain, and Data boundaries with functional `Result` monads. |
| **State Engine** | `flutter_bloc` | `^8.1.6` | Event-driven state management for Tasks, Focus Timer, Analytics, Gamification, and Settings. |
| **Dependency Injection** | `get_it` | `^8.0.0` | Service Locator orchestrating parallel startup initialization and singleton/factory lifecycles. |
| **Encrypted Database** | `sqflite_sqlcipher` | `^3.1.3` | AES-256 encrypted SQLite Schema `v10` with cascading foreign keys and composite indexes. |
| **Hardware Key Custody** | `flutter_secure_storage` | `11.2.0` | Hardware-backed storage of the 256-bit SQLCipher key in Android KeyStore & iOS Keychain. |
| **Entity Identity** | `uuid` | `^4.5.0` | Collision-free cryptographic UUID v4 primary keys across all relational tables. |
| **Financial Precision** | `Money` Value Object | Pure Domain | Exact integer arithmetic (Toman / Rial conversion) eliminating IEEE-754 floating-point drift. |
| **Localization & RTL** | Flutter Localizations + Vazirmatn | Native RTL | Right-to-Left Persian UI, Jalali calendar formatting, and dual Signature/Classic theme layouts. |
| **Verification Suite** | `flutter_test` · `bloc_test` · `mocktail` · `sqflite_common_ffi` | `33` Suites | `119` automated unit, BLoC, SQLite integration, and widget tests running in-memory via FFI. |

---

### 4. Repository Directory Architecture

```text
taskflow-app/
├── .github/
│   └── workflows/
│       └── release.yml              # CI quality gate (analyze + 119 tests) & 3-ABI release pipeline
├── android/                         # Native Android Gradle (AGP 9.0 / JDK 21) configuration
├── assets/                          # Local brand assets & audio feedback directory
│   ├── app_logo.png                 # Application brand icon
│   └── sounds/                      # Graceful-degradation audio feedback directory
├── docs/
│   └── screenshots/                 # Verified high-DPI mobile UI showcase captures (01..05.png)
├── ios/                             # Native iOS runner & CocoaPods configuration
├── lib/                             # Core Dart/Flutter source code
│   ├── main.dart                    # App entry point, DI bootstrap & root MultiBlocProvider
│   ├── core/                        # Cross-cutting infrastructure & shared primitives
│   │   ├── concurrency/             # Parallel dashboard & startup loaders
│   │   ├── di/                      # GetIt dependency injection container
│   │   ├── error/                   # Typed AppException & Failure hierarchies
│   │   ├── notifications/           # Timezone-aware local notification scheduler
│   │   ├── observability/           # Global AppBlocObserver telemetry
│   │   ├── performance/             # 60 FPS adaptive SmartRenderEngine
│   │   ├── result/                  # Functional Result<T, Failure> monad
│   │   ├── security/                # DatabaseKeyManager (256-bit hardware-backed key custody)
│   │   ├── services/                # Backup/restore, audio/haptics & home-widget sync services
│   │   ├── sync/                    # Offline-first event queue & background sync service
│   │   ├── theme/                   # Signature pitch-dark, Dark, Zen & Light theme tokens
│   │   ├── usecases/                # Base UseCase<T, Params> interface
│   │   ├── utils/                   # JalaliDateFormatter & PersianNumberFormatter
│   │   └── widgets/                 # BouncingTap, DualLayoutTransition & empty states
│   └── features/                    # Modular Clean Architecture feature verticals
│       ├── analytics/               # Activity heatmaps, completion ratios & Rial financial analytics
│       ├── dashboard/               # Today timeline, overdue recovery, vacation blur & focus CTA
│       ├── gamification/            # Non-linear XP leveling, streak shields & celebratory loop
│       ├── navigation/              # Main shell & floating navigation bar
│       ├── notifications/           # Persistent SQLite notification center & unread badges
│       ├── onboarding/              # First-launch interactive walkthrough
│       ├── settings/                # Profile, theme switcher & technical diagnostics view
│       ├── splash/                  # Startup splash routing
│       └── tasks/                   # Tasks, nested subtasks, Pomodoro engine, XP ledger & expenses
├── test/                            # 33 automated test files (119 unit, BLoC, DB & widget tests)
├── analysis_options.yaml            # Strict static analysis & linter rules
├── LICENSE                          # MIT License (Copyright (c) 2026 Mahdi Mohebi Nia)
├── pubspec.yaml                     # Package manifest & dependency constraints
└── README.md                        # Bilingual architectural documentation
```

---

### 5. Architectural Patterns & Security Hardening

#### Clean Architecture & Race-Free BLoC Concurrency
- **Strict Layer Isolation:** UI widgets never invoke SQLite queries or platform storage APIs directly. Every mutation flows unidirectionally: `Widget -> Event -> BLoC -> UseCase -> Repository -> LocalDataSource -> SQLCipher`.
- **Sequential State Integrity:** `SettingsBloc` processes events through a FIFO sequential stream transformer (`asyncExpand`) so rapid user actions never race against initial asynchronous settings loads, while `NotificationBloc` operates as a single lazy singleton shared cleanly across `TaskBloc`, `GamificationBloc`, and the presentation tree.

#### Cryptographic Data Protection (`SQLCipher` + Hardware Key Custody)
- **AES-256 Encryption at Rest:** `AppDatabase` opens `task_flow_v1.db` through `sqflite_sqlcipher`, encrypting all tasks, subtasks, financial records, focus sessions, notifications, and gamification ledgers on disk.
- **Hardware-Backed Key Generation (`DatabaseKeyManager`):** On initial launch, `DatabaseKeyManager` generates 32 bytes (256 bits) of cryptographic entropy via `Random.secure()`, encodes it in URL-safe Base64, and persists it inside Android KeyStore (`AES/GCM/NoPadding` + `RSA/ECB/OAEPWithSHA-256`) and iOS Keychain (`KeychainAccessibility.first_unlock`).
- **Relational & Financial Invariants:** Foreign keys are enforced on every connection (`PRAGMA foreign_keys = ON`) with `ON DELETE CASCADE` for subtasks/expenses and `ON DELETE SET NULL` for focus sessions. All monetary amounts use integer minor units inside the `Money` value object, preventing floating-point rounding drift.

---

### 6. Automated CI/CD Pipeline

GitHub Actions (`.github/workflows/release.yml`) enforces a strict quality gate on every push and pull request to `main`, and builds 3-ABI Android release artifacts on semantic version tags (`v*.*.*`):

```yaml
name: Enterprise Release Pipeline

on:
  push:
    branches:
      - main
    tags:
      - 'v*.*.*'
  pull_request:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: write

jobs:
  quality-gate:
    name: Strict Quality Gate & Verification
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'zulu'
          java-version: '21'
      - uses: subosito/flutter-action@v2
        with:
          channel: 'stable'
          cache: true
      - run: sudo apt-get update && sudo apt-get install -y libsqlite3-0 libsqlite3-dev
      - run: flutter pub get
      - run: flutter analyze --no-fatal-infos
      - run: flutter test --coverage
```

---

### 7. Local Development Quick Start

#### Prerequisites
- **Flutter SDK:** `>= 3.35.0` (Stable channel)
- **Dart SDK:** `>= 3.9.0 < 4.0.0`
- **Platform Toolchains:** Android SDK 34+ with JDK 21 (or Xcode 15+ for iOS)

```bash
# 1. Clone the repository
git clone https://github.com/mahdimohebiiizm-stack/taskflow-app.git
cd taskflow-app

# 2. Install dependencies
flutter pub get

# 3. Run strict static analysis (0 issues)
flutter analyze

# 4. Run all 33 test suites (119 automated tests)
flutter test

# 5. Launch on a connected device or emulator
flutter run
```

---

### 8. Author, Portfolio & License

- **Author & Lead Architect:** **Mahdi Mohebi Nia**
- **Portfolio:** [https://mahdi-portfolio-cyan.vercel.app/](https://mahdi-portfolio-cyan.vercel.app/)
- **Releases (3-ABI APKs):** [https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0](https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0)
- **License:** Released under the [**MIT License**](./LICENSE) (`Copyright (c) 2026 Mahdi Mohebi Nia`).

---

<div dir="rtl">

## 🇮🇷 مستندات جامع معماری (فارسی)

### نمای زنده رابط کاربری (Live UI Showcase)

</div>

<div align="center" dir="rtl">
<table>
  <tr>
    <td align="center" valign="top">
      <img src="docs/screenshots/01-dashboard-timeline.png" width="210" alt="داشبورد راست‌به‌چپ و خط زمان روزانه" /><br />
      <sub><b>۱. داشبورد و خط زمان</b><br />چیدمان اختصاصی تاریک، استمرار و پیشرفت روزانه</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/02-task-board.png" width="210" alt="تخته مدیریت تسک‌ها و فیلتر وضعیت" /><br />
      <sub><b>۲. تخته تسک‌ها و فیلترها</b><br />فیلتر وضعیت، نشان اولویت و چک‌لیست زیرتسک‌ها</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/03-pomodoro-focus.png" width="210" alt="شیت تمرکز عمیق پومودورو" /><br />
      <sub><b>۳. موتور تمرکز پومودورو</b><br />تایمر معکوس کار عمیق با پنل شیشه‌ای</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/04-financial-analytics.png" width="210" alt="تراز مالی ریالی و نمودار هفتگی" /><br />
      <sub><b>۴. تراز مالی و بودجه</b><br />محاسبه دقیق ریالی و نمودار مخارج ۷ روز هفته</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/screenshots/05-settings-vault.png" width="210" alt="پوسته روشن، پشتیبان‌گیری و خزانه آفلاین SQLite" /><br />
      <sub><b>۵. خزانه آفلاین و پوسته روشن</b><br />رندر ۶۰ فریم، پشتیبان‌گیری امن و وضعیت SQLite</sub>
    </td>
  </tr>
</table>
</div>

<div dir="rtl">

---

### ۱. چکیده اجرایی و شاخص‌های مهندسی تأییدشده

**تسک‌فلو (زندگی‌ساز)** یک موتور متن‌باز و آفلاین‌محور برای مدیریت تسک‌ها، زمان‌بندی روزانه (Time-Blocking)، تمرکز عمیق پومودورو، ردیابی عادت‌ها و مدیریت هزینه‌های مالی است. این سیستم با تکیه بر **Clean Architecture**، مدیریت وضعیت **BLoC**، تزریق وابستگی **GetIt** و پایگاه داده رابطه‌ای **SQLite نسخه ۱۰** محافظت‌شده با **رمزنگاری SQLCipher AES-256** و کلیدهای سخت‌افزاری **Android KeyStore / iOS Keychain** طراحی شده است.

#### کارت امتیاز مهندسی تأییدشده

| بُعد مهندسی | استاندارد و پیاده‌سازی | وضعیت تأییدشده |
| :--- | :--- | :--- |
| **معماری سیستم** | معماری تمیز (**Clean Architecture**: لایه‌های `Presentation` · `Domain` · `Data`) | صفر وابستگی فریم‌ورک یا دیتابیس در لایه Domain |
| **مدیریت وضعیت** | الگوی **BLoC** (`flutter_bloc ^8.1.6`) با پردازش ترتیبی FIFO بدون شرایط مسابقه | گذارهای وضعیت کاملاً قطعی و تغییرناپذیر |
| **رمزنگاری پایگاه داده** | موتور **SQLCipher AES-256** (`sqflite_sqlcipher`) روی اسکیما نسخه ۱۰ | رمزنگاری کامل در حالت سکون + `PRAGMA foreign_keys = ON` |
| **نگهداری کلید رمزنگاری** | **KeyStore اندروید و Keychain آی‌اواس** توسط `DatabaseKeyManager` | تولید کلید ۲۵۶ بیتی با `Random.secure()` |
| **تزریق وابستگی** | کانتینر **GetIt DI** (`get_it ^8.0.0`) با راه‌اندازی موازی `Future.wait` | مدیریت دقیق چرخه حیات Singleton و Factory |
| **تست‌های خودکار** | تست‌های واحد، BLoC، یکپارچگی SQLite FFI و قراردادهای ویجت | **`33` فایل تست / `119` تست خودکار Dart (`EXIT 0`)** |
| **تحلیل استاتیک کد** | آنالایزر سخت‌گیرانه دارت (`strict-casts` · `strict-inference` · `strict-raw-types`) | **`flutter analyze` با صفر خطا و صفر هشدار (`EXIT 0`)** |
| **خروجی‌های انتشار** | بیلدهای بومی اندروید تفکیک‌شده برای ۳ معماری پردازنده (`v1.0.0`) | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| **مجوز انتشار** | متن‌باز تحت **MIT License** | فایل [`LICENSE`](./LICENSE) (`Copyright (c) 2026 Mahdi Mohebi Nia`) |

#### لینک‌های مستقیم دانلود و پورتفولیو
- **دانلود مستقیم نسخه `v1.0.0` (فایل‌های APK برای ۳ معماری پردازنده):** [https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0](https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0)
- **پورتفولیوی مهندسی و معماری نویسنده (مهدی محبی‌نیا):** [https://mahdi-portfolio-cyan.vercel.app/](https://mahdi-portfolio-cyan.vercel.app/)

---

### ۲. نمودار جریان داده در معماری تمیز

</div>

```mermaid
flowchart TD
    subgraph UI_Layer["لایه ارائه (Flutter & BLoC)"]
        UI["صفحات و ویجت‌ها (چیدمان دوگانه Signature / Classic RTL)"]
        Bloc["ماشین‌های وضعیت BLoC (جریان یک‌طرفه و ترتیبی)"]
        UI -->|"ارسال رویدادهای تغییرناپذیر"| Bloc
        Bloc -->|"انتشار وضعیت تغییرناپذیر"| UI
    end

    subgraph Domain_Layer["لایه خالص دامنه (قواعد تجاری)"]
        UseCases["UseCaseها (قراردادهای Result<T, Failure>)"]
        Entities["موجودیت‌ها و اشیاء ارزش (TaskEntity, Money)"]
        RepoContracts["رابط‌های انتزاعی ریپازیتوری"]
        Bloc -->|"فراخوانی"| UseCases
        UseCases -->|"بازگشت Result"| Bloc
        UseCases -->|"اعمال قواعد دامنه"| Entities
        UseCases -->|"وابسته به"| RepoContracts
    end

    subgraph Data_Layer["لایه داده و امنیت (پایداری رمزنگاری‌شده)"]
        RepoImpl["پیاده‌سازی ریپازیتوری‌ها"]
        DataSources["منابع داده محلی (نگاشت DTO و SQLite)"]
        KeyMgr["DatabaseKeyManager (KeyStore / Keychain)"]
        SQLCipher["موتور SQLCipher (اسکیما v10 · AES-256)"]
        RepoContracts -.->|"پیاده‌سازی توسط"| RepoImpl
        RepoImpl --> DataSources
        KeyMgr -->|"تولید و تزریق کلید ۲۵۶ بیتی"| SQLCipher
        DataSources -->|"تراکنش‌های ACID و کوئری‌های ایندکس‌شده"| SQLCipher
    end

    classDef uiStyle fill:#0A84FF,stroke:#0056B3,color:#FFFFFF,stroke-width:2px;
    classDef domainStyle fill:#10B981,stroke:#059669,color:#FFFFFF,stroke-width:2px;
    classDef dataStyle fill:#6366F1,stroke:#4F46E5,color:#FFFFFF,stroke-width:2px;
    class UI,Bloc uiStyle;
    class UseCases,Entities,RepoContracts domainStyle;
    class RepoImpl,DataSources,KeyMgr,SQLCipher dataStyle;
```

<div dir="rtl">

---

### ۳. ماتریس فناوری‌های سیستم

| لایه معماری | فناوری | نسخه | نقش معماری |
| :--- | :--- | :--- | :--- |
| **پلتفرم کلاینت** | Flutter / Dart | `>=3.35.0` / `>=3.9.0 <4.0.0` | کامپایل بومی AOT با رندرینگ تطبیقی ۶۰ و ۱۲۰ فریم بر ثانیه (`SmartRenderEngine`). |
| **معماری نرم‌افزار** | Clean Architecture | سه‌لایه ایزوله | جداسازی کامل Presentation، Domain و Data با مدیریت خطای تابعی `Result`. |
| **مدیریت وضعیت** | `flutter_bloc` | `^8.1.6` | مدیریت واکنشی تسک‌ها، تایمر پومودورو، تحلیل‌ها، گیمیفیکیشن و تنظیمات. |
| **تزریق وابستگی** | `get_it` | `^8.0.0` | Service Locator برای راه‌اندازی موازی سرویس‌ها و مدیریت چرخه حیات وابستگی‌ها. |
| **دیتابیس رمزنگاری‌شده** | `sqflite_sqlcipher` | `^3.1.3` | رمزنگاری AES-256 روی اسکیمای نسخه ۱۰ SQLite با کلیدهای خارجی آبشاری و ایندکس‌های ترکیبی. |
| **نگهداری امن کلید** | `flutter_secure_storage` | `11.2.0` | ذخیره‌سازی سخت‌افزاری کلید ۲۵۶ بیتی دیتابیس در Android KeyStore و iOS Keychain. |
| **شناسه‌های یکتا** | `uuid` | `^4.5.0` | کلیدهای اصلی تصادفی UUID v4 بدون تداخل در تمامی جداول رابطه‌ای. |
| **موتور مالی** | شیء ارزش `Money` | لایه Domain | محاسبات عدد صحیح ریال و تومان بدون خطای ممیز شناور IEEE-754. |
| **بومی‌سازی و RTL** | Vazirmatn + تقویم جلالی | بومی راست‌به‌چپ | رابط کاربری راست‌به‌چپ فارسی، فرمت‌کننده تاریخ شمسی و دو چیدمان Signature و Classic. |
| **تضمین کیفیت** | `flutter_test` · `bloc_test` · `mocktail` · `sqflite_common_ffi` | `33` فایل تست | اجرای خودکار `119` تست واحد، BLoC، دیتابیس در حافظه و ویجت. |

---

### ۴. ساختار درختی مخزن پروژه

</div>

```text
taskflow-app/
├── .github/
│   └── workflows/
│       └── release.yml              # CI quality gate (analyze + 119 tests) & 3-ABI release pipeline
├── android/                         # Native Android Gradle (AGP 9.0 / JDK 21) configuration
├── assets/                          # Local brand assets & audio feedback directory
│   ├── app_logo.png                 # Application brand icon
│   └── sounds/                      # Graceful-degradation audio feedback directory
├── docs/
│   └── screenshots/                 # Verified high-DPI mobile UI showcase captures (01..05.png)
├── ios/                             # Native iOS runner & CocoaPods configuration
├── lib/                             # Core Dart/Flutter source code
│   ├── main.dart                    # App entry point, DI bootstrap & root MultiBlocProvider
│   ├── core/                        # Cross-cutting infrastructure & shared primitives
│   │   ├── concurrency/             # Parallel dashboard & startup loaders
│   │   ├── di/                      # GetIt dependency injection container
│   │   ├── error/                   # Typed AppException & Failure hierarchies
│   │   ├── notifications/           # Timezone-aware local notification scheduler
│   │   ├── observability/           # Global AppBlocObserver telemetry
│   │   ├── performance/             # 60 FPS adaptive SmartRenderEngine
│   │   ├── result/                  # Functional Result<T, Failure> monad
│   │   ├── security/                # DatabaseKeyManager (256-bit hardware-backed key custody)
│   │   ├── services/                # Backup/restore, audio/haptics & home-widget sync services
│   │   ├── sync/                    # Offline-first event queue & background sync service
│   │   ├── theme/                   # Signature pitch-dark, Dark, Zen & Light theme tokens
│   │   ├── usecases/                # Base UseCase<T, Params> interface
│   │   ├── utils/                   # JalaliDateFormatter & PersianNumberFormatter
│   │   └── widgets/                 # BouncingTap, DualLayoutTransition & empty states
│   └── features/                    # Modular Clean Architecture feature verticals
│       ├── analytics/               # Activity heatmaps, completion ratios & Rial financial analytics
│       ├── dashboard/               # Today timeline, overdue recovery, vacation blur & focus CTA
│       ├── gamification/            # Non-linear XP leveling, streak shields & celebratory loop
│       ├── navigation/              # Main shell & floating navigation bar
│       ├── notifications/           # Persistent SQLite notification center & unread badges
│       ├── onboarding/              # First-launch interactive walkthrough
│       ├── settings/                # Profile, theme switcher & technical diagnostics view
│       ├── splash/                  # Startup splash routing
│       └── tasks/                   # Tasks, nested subtasks, Pomodoro engine, XP ledger & expenses
├── test/                            # 33 automated test files (119 unit, BLoC, DB & widget tests)
├── analysis_options.yaml            # Strict static analysis & linter rules
├── LICENSE                          # MIT License (Copyright (c) 2026 Mahdi Mohebi Nia)
├── pubspec.yaml                     # Package manifest & dependency constraints
└── README.md                        # Bilingual architectural documentation
```

<div dir="rtl">

---

### ۵. الگوهای معماری و سخت‌سازی امنیتی

- **جداسازی لایه‌ها و همروندی ایمن در BLoC:** هیچ ویجتی در لایه UI مستقیماً با SQLite یا حافظه پلتفرم تعامل ندارد. تمامی تغییرات از مسیر یک‌طرفه `Widget -> Event -> BLoC -> UseCase -> Repository -> LocalDataSource -> SQLCipher` عبور می‌کنند. پردازش رویدادها در `SettingsBloc` به صورت ترتیبی (FIFO) انجام می‌شود تا از بروز شرایط مسابقه هنگام بارگذاری اولیه و تغییر همزمان تنظیمات جلوگیری شود.
- **رمزنگاری داده‌ها در حالت سکون (`SQLCipher AES-256`):** فایل پایگاه داده `task_flow_v1.db` با کلید ۲۵۶ بیتی تولیدشده از `Random.secure()` رمزنگاری شده و کلید آن صرفاً در مخزن سخت‌افزاری Android KeyStore و iOS Keychain نگهداری می‌شود.
- **یکپارچگی رابطه‌ای و دقت مالی:** قیدهای کلید خارجی (`PRAGMA foreign_keys = ON`) در هر اتصال فعال بوده و تمامی محاسبات مالی با اعداد صحیح در شیء ارزش `Money` بدون خطای گرد کردن ممیز شناور انجام می‌گیرند.

---

### ۶. راهنمای راه‌اندازی سریع در محیط توسعه

</div>

```bash
# 1. Clone the repository
git clone https://github.com/mahdimohebiiizm-stack/taskflow-app.git
cd taskflow-app

# 2. Fetch dependencies
flutter pub get

# 3. Verify static analysis (EXIT 0)
flutter analyze

# 4. Run all 33 test suites / 119 tests (EXIT 0)
flutter test

# 5. Run on device or emulator
flutter run
```

<div dir="rtl">

---

### ۷. نویسنده، پورتفولیو و مجوز انتشار

- **معمار ارشد سیستم و مهندس DevOps:** **مهدی محبی‌نیا (Mahdi Mohebi Nia)**
- **وب‌سایت پورتفولیو:** [https://mahdi-portfolio-cyan.vercel.app/](https://mahdi-portfolio-cyan.vercel.app/)
- **دانلود نسخه‌های انتشار (`v1.0.0` — خروجی‌های ۳ معماری APK):** [https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0](https://github.com/mahdimohebiiizm-stack/taskflow-app/releases/tag/v1.0.0)
- **مجوز متن‌باز:** منتشرشده تحت مجوز [**MIT License**](./LICENSE) (`Copyright (c) 2026 Mahdi Mohebi Nia`).

</div>
