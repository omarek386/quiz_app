<div align="center">

<!-- Branded Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=200&section=header&text=Quiz%20App&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Interactive%20Timed%20Flutter%20Quiz%20Application&descAlignY=60&descColor=E6EDF3" width="100%" alt="Quiz App Header Banner" />

<br />

<!-- App Logo -->
<img src="assets/quizLogo.png" width="180" alt="Quiz App Logo" />

<br />
<br />

<!-- Tech & Project Badges -->
<p>
  <img src="https://img.shields.io/badge/Flutter-%3E%3D3.24.0-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter >=3.24.0" />
  <img src="https://img.shields.io/badge/Dart-%5E3.5.4-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart ^3.5.4" />
  <img src="https://img.shields.io/badge/Lottie-%5E3.2.0-396685?style=for-the-badge&logo=lottiefiles&logoColor=79ADAD&labelColor=21384A" alt="Lottie ^3.2.0" />
  <img src="https://img.shields.io/badge/Version-1.0.0%2B1-396685?style=for-the-badge&labelColor=21384A" alt="Version 1.0.0+1" />
  <img src="https://img.shields.io/badge/Platforms-Android%20%C2%B7%20iOS%20%C2%B7%20Web%20%C2%B7%20Desktop-21384A?style=for-the-badge&labelColor=396685" alt="Configured Platforms" />
</p>

<!-- Section Quick Navigation -->
<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a>
</p>

</div>

---

## Overview

**Quiz App** (`quiz_app`) is a Flutter application built with Dart (`^3.5.4`) and Material Design that delivers a timed multiple-choice general-knowledge quiz experience. The application guides players through a branded splash screen, a three-slide Lottie-animated onboarding sequence, a validated player name form, and a 10-question timed quiz complete with live countdown feedback and score dialogs.

| Aspect | Implementation Details |
| :--- | :--- |
| **Application Screens** | 4 screens (`SplashScreen`, `OnBoardingScreen`, `HomeScreen`, `QuizScreen`) |
| **Built-in Question Bank** | 10 general-knowledge multiple-choice questions (`lib/constants/questions.dart`) |
| **Per-Question Timer** | 10-second color-coded countdown (`TimerBox`) |
| **Onboarding Experience** | 3 swipeable slides with bundled Lottie animations (`assets/lottie1.json`–`lottie3.json`) |
| **Configured Platforms** | Android, iOS, Web, Windows, macOS, and Linux |

---

## Features

### Branded Splash Screen
- Displays the app logo (`assets/quizLogo.png`) and a white `CircularProgressIndicator` on a dark background (`SplashScreen`).
- Automatically navigates to `OnBoardingScreen` after a 3-second delay via `context.pushReplacement`.

### 3-Step Lottie Onboarding
- Swipeable `PageView` populated from `OnBoardingInfo.page` (*Welcome to QuizApp*, *Track Your Progress*, and *Compete with Friends*).
- Renders bundled Lottie vector animations (`assets/lottie1.json`, `assets/lottie2.json`, `assets/lottie3.json`).
- Transitions screen backgrounds dynamically across slides (`Colors.white` → `Colors.grey[800]` → `Colors.black`).
- Includes an interactive `SmoothPageIndicator` using `WormEffect` with tap-to-jump navigation and a bottom action button that switches from **Next** to **Start Quiz** on the final slide.

### Validated Player Name Entry
- `HomeScreen` presents the branded logo alongside `UserNameTextFormField` wrapped in a `Form`.
- Enforces input rules via `TextFormField.validator`:
  - Required (non-empty)
  - Length between **3 and 20 characters**
  - Disallows numeric digits (`0–9`) and special characters via regular expressions
- Displays inline validation error borders/messages and triggers a `SnackBar` (`Please enter your name`) on invalid submission.
- Strips whitespace from the entered name before launching `QuizScreen`.

### Timed Multiple-Choice Quiz
- **Personalized Header & Counter**: Displays `Do your best <userName> !` (`TitleText`) and live question progress `Question X / 10` (`QuestionCounter`).
- **10 Built-in Questions**: Covers world capitals, arithmetic, astronomy, oceans, mammals, birds, and geography (`Questions` and `Answers` models).
- **Interactive Answer Selection**: Highlights the active selection in green (`Colors.green`) versus grey (`Colors.grey`) for unselected options, and updates the action button label from **Next Question** to **Submit** on the final question.
- **10-Second Color-Coded Countdown (`TimerBox`)**: Floats over the question card and shifts color based on remaining time:
  - **Green** (`> 6 s`)
  - **Yellow** (`4–6 s`)
  - **Red** (`≤ 3 s`)
  - **Grey / `Stopped`** once the quiz is submitted
  - Resets to `10 s` upon advancing to the next question.
- **Non-Dismissible Result & Timeout Dialogs**:
  - **Time Up (`timeOutAlert`)**: Triggered if the timer reaches `0` while active, displaying `Your final score is <score> / <questions reached>`.
  - **Quiz Ended (`endMessage`)**: Triggered upon submitting the last question, displaying `Your final score is <score>`.
  - Both dialogs and `QuizScreen` use `PopScope(canPop: false)` to prevent accidental back navigation and provide a **Close** button to return to `HomeScreen`.

---

## Screenshots

<div align="center">

| Splash Screen | Onboarding — Step 1 | Onboarding — Step 2 | Onboarding — Step 3 |
| :---: | :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/5f9d77a4-e205-4ce3-9d69-bf505bab78a6" width="200" alt="Splash Screen" /> | <img src="https://github.com/user-attachments/assets/cd5a02a6-6585-401e-b3cb-fc8460bb0ae6" width="200" alt="Onboarding Step 1 - Welcome to QuizApp" /> | <img src="https://github.com/user-attachments/assets/38d539da-7518-4eb5-943e-0eadda4f799e" width="200" alt="Onboarding Step 2 - Track Your Progress" /> | <img src="https://github.com/user-attachments/assets/1df0d806-6576-4b64-8636-b7edfa6770e5" width="200" alt="Onboarding Step 3 - Compete with Friends" /> |

| Home — Name Entry | Active Quiz & Timer | Time Up Dialog | Quiz Ended Dialog |
| :---: | :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/51760ea1-456f-4547-81ed-0071fce513a7" width="200" alt="Home Screen - Name Entry" /> | <img src="https://github.com/user-attachments/assets/c93079f7-0157-416a-8838-34ea9041082b" width="200" alt="Active Quiz Screen with Timer" /> | <img src="https://github.com/user-attachments/assets/cbc59caf-c370-436d-a800-aba7db10b82c" width="200" alt="Time Up Alert Dialog" /> | <img src="https://github.com/user-attachments/assets/588d447a-9684-4ead-90ec-f4b608eba306" width="200" alt="Quiz Ended Final Score Dialog" /> |

</div>

---

## Tech Stack

| Category | Technology | Version / Constraint | Purpose in Repository |
| :--- | :--- | :--- | :--- |
| **Framework** | Flutter (Material Design) | `>=3.24.0` (`pubspec.lock`) | Cross-platform UI and navigation |
| **Language** | Dart | `^3.5.4` (`pubspec.yaml`) | Application logic, models, and extensions |
| **Animations** | [`lottie`](https://pub.dev/packages/lottie) | `^3.2.0` | Renders JSON animations across onboarding slides |
| **UI Indicator** | [`smooth_page_indicator`](https://pub.dev/packages/smooth_page_indicator) | `^1.2.0+3` | Animated `WormEffect` indicator on `OnBoardingScreen` |
| **Icons** | [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) | `^1.0.8` | Cupertino icon asset font |
| **State Management** | Flutter `StatefulWidget` (`setState`) | Built-in | Local UI state for onboarding pages, form input, quiz progress, score, and timer |
| **Linting & Testing** | `flutter_lints` / `flutter_test` | `^4.0.0` / SDK | Static analysis (`analysis_options.yaml`) and widget testing |

---

## Architecture

The codebase under `lib/` uses a lightweight layered organization that separates static data, data models, reusable `BuildContext` helpers, and feature-grouped presentation widgets.

### Navigation & Screen Flow

```mermaid
flowchart LR
    A["SplashScreen<br/>(Route: '/')<br/>3s Delay"] -->|pushReplacement| B["OnBoardingScreen<br/>(Route: '/onboarding')<br/>3 Lottie Slides"]
    B -->|pushReplacementNamed| C["HomeScreen<br/>(Route: '/home')<br/>Validated Name Form"]
    C -->|pushReplacement<br/>userName| D["QuizScreen<br/>10 Questions · 10s Timer"]
    D -->|Timer = 0| E["timeOutAlert<br/>Time Up Dialog"]
    D -->|Last Question Submit| F["endMessage<br/>Quiz Ended Dialog"]
    E -->|Close| C
    F -->|Close| C

    style A fill:#21384A,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF
    style B fill:#396685,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF
    style C fill:#21384A,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF
    style D fill:#396685,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF
    style E fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#E6EDF3
    style F fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#E6EDF3
```

### Layer Breakdown

| Layer | Directory | Responsibility |
| :--- | :--- | :--- |
| **Constants** | `lib/constants/` | Defines route name constants (`Routers`), onboarding slide metadata (`OnBoardingInfo`), and the 10-question bank (`questions`). |
| **Models** | `lib/models/` | Plain Dart models: `Questions` (`question`, `answers`) and `Answers` (`text`, `isCorrect`). |
| **Helpers** | `lib/helpers/` | Named route generation (`AppRouter.onGenerateRoute`), `BuildContext` navigation extensions (`NavigatorHelpers`: `push`, `pushReplacement`, `pop`), and `MediaQuery` breakpoint helpers (`MediaQuire`: `width`, `height`, `isMobile`, `isTablet`, `isDesktop`). |
| **Presentation** | `lib/presentation/` | Feature folders (`splash/`, `onBoarding/`, `home/`, `quiz/`) housing screen widgets and focused UI subcomponents (`TimerBox`, `QuestionCounter`, `TitleText`, `UserNameTextFormField`, `PageIndicator`, `OnBoardingPageWidget`, `endMessage`, `timeOutAlert`). |

---

## Project Structure

```text
quiz_app/
├── assets/
│   ├── lottie1.json                         # Onboarding slide 1 animation
│   ├── lottie2.json                         # Onboarding slide 2 animation
│   ├── lottie3.json                         # Onboarding slide 3 animation
│   └── quizLogo.png                         # Branded app logo (Splash & Home)
├── lib/
│   ├── main.dart                            # App entry point & MaterialApp route setup
│   ├── constants/
│   │   ├── on_boarding_info.dart            # Onboarding titles, descriptions, Lottie paths
│   │   ├── questions.dart                   # Static list of 10 quiz questions & answers
│   │   └── router.dart                      # Named route path constants
│   ├── helpers/
│   │   ├── app_router.dart                  # AppRouter.onGenerateRoute implementation
│   │   ├── media_quire.dart                 # BuildContext MediaQuery & breakpoint extension
│   │   └── navigator.dart                   # BuildContext Navigator extension helpers
│   ├── models/
│   │   ├── answers.dart                     # Answers model (text, isCorrect)
│   │   └── questions.dart                   # Questions model (question, List<Answers>)
│   └── presentation/
│       ├── splash/
│       │   └── splash_screen.dart           # 3-second splash screen
│       ├── onBoarding/
│       │   ├── on_boarding_screen.dart      # 3-page Lottie onboarding screen
│       │   └── widgets/
│       │       ├── on_boarding_page_widget.dart
│       │       └── page_indicator.dart
│       ├── home/
│       │   ├── home_screen.dart             # Player name entry & quiz launch screen
│       │   └── widget/
│       │       └── user_name_text_form_field.dart
│       └── quiz/
│           ├── quiz_screen.dart             # Active quiz state, scoring, & 10s timer loop
│           └── widgets/
│               ├── end_message.dart         # Quiz completion score dialog
│               ├── question_counter.dart    # "Question X / 10" indicator
│               ├── time_out_alert.dart      # Timeout score dialog
│               ├── timer_box.dart           # Color-coded countdown badge
│               └── title_text.dart          # Personalized player greeting
├── test/
│   └── widget_test.dart                     # Flutter widget test scaffold
├── android/  ios/  web/  linux/  macos/  windows/
├── analysis_options.yaml                    # flutter_lints configuration
└── pubspec.yaml                             # Dependencies, SDK constraints, & assets
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** `>=3.24.0` ([Install Flutter](https://docs.flutter.dev/get-started/install))
- **Dart SDK** `^3.5.4` (bundled with Flutter)
- A connected device, emulator, simulator, or desktop/web target for `flutter run`

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/omarek386/quiz_app.git
   cd quiz_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the application**
   ```bash
   flutter run
   ```

4. **Run static analysis (optional)**
   ```bash
   flutter analyze
   ```

### Customizing Quiz Content

- **Questions & Answers**: Edit the `questions` list in [`lib/constants/questions.dart`](lib/constants/questions.dart).
- **Onboarding Slides**: Update titles, descriptions, and Lottie asset paths in [`lib/constants/on_boarding_info.dart`](lib/constants/on_boarding_info.dart).

---

<div align="center">

<!-- Branded Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=100&section=footer" width="100%" alt="Quiz App Footer Banner" />

</div>
