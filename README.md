# Productivity Pro — Android Task Manager

An Android productivity application built with Kotlin and Jetpack Compose. It lets users create and manage tasks, store them locally, and schedule on-device reminders.

> **Project status:** Android application project. A public Play Store listing or hosted interactive demo is not currently documented. Build and test the app locally before treating it as release-ready.

## Features

- Create tasks with a title and optional notes.
- Mark tasks complete or incomplete.
- Delete tasks.
- Persist task data locally using Room.
- Schedule reminders and restore scheduled reminders after device reboot.
- Material 3 interface with system light/dark theme support.
- Handle notification permission requirements on Android 13 and later.

## Screenshots

Add real emulator or device captures to `docs/screenshots/` and embed them below when available. Recommended captures:

- Task list / home screen
- Add or edit task screen
- Reminder or notification example
- Completed task state

Do not use mockups as evidence of implemented functionality.

## Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose, Material 3 |
| Local storage | Room 2.7.0 |
| Architecture | ViewModel, StateFlow |
| Notifications | Android notifications |
| Build | Android Gradle Plugin 8.9.2 |
| Java | 17 |
| SDK | Compile / Target 36, Minimum 24 |

## Project Structure

```text
Productivity-Pro-App/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/naveen/productivitypro/
│       │   ├── MainActivity.kt
│       │   ├── data/
│       │   ├── notifications/
│       │   ├── ui/theme/
│       │   └── viewmodel/
│       └── res/
├── .github/workflows/android-build.yml
├── gradle/libs.versions.toml
├── build.gradle.kts
└── settings.gradle.kts
```

## Requirements

- Android Studio with Android SDK 36 installed.
- JDK 17.
- Android emulator or physical device running Android 7.0 (API 24) or later.

## Build and Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Naveen022004/Productivity-Pro-App.git
   cd Productivity-Pro-App
   ```

2. Open the project root in Android Studio.
3. Allow Gradle sync to complete. Install any SDK components requested by Android Studio.
4. Select the `app` run configuration and choose an emulator or connected device.
5. Press **Run**.

You can also build a debug APK from the project root if the Gradle wrapper is present:

**Windows**
```powershell
.\gradlew.bat :app:assembleDebug
```

**macOS / Linux**
```bash
./gradlew :app:assembleDebug
```

The debug APK is normally generated under `app/build/outputs/apk/debug/`.

## Testing

The repository includes a GitHub Actions Android build workflow. Check the [Actions tab](https://github.com/Naveen022004/Productivity-Pro-App/actions) for the latest build and test status.

## Demo and Release

- **Source code:** [Productivity-Pro-App on GitHub](https://github.com/Naveen022004/Productivity-Pro-App)
- **Interactive demo:** Run the application on an Android emulator or device using the steps above.
- **Play Store:** No public listing link is currently available.

Before publishing, configure release signing securely, test a signed App Bundle, and prepare the Play Console store listing, privacy policy, Data Safety form, screenshots, and content rating. Never commit keystores or signing passwords.

## Privacy

The current project description and implementation are based on local task storage and on-device notifications. Review the actual app behavior and the privacy policy before release. If analytics, advertising, accounts, or cloud sync are added, update privacy disclosures accordingly.

## Author

**Naveen Sindhu** · [GitHub](https://github.com/Naveen022004)
