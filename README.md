# Productivity Pro — Android Task Manager

Productivity Pro is a native Android task-management app built with Kotlin and Jetpack Compose. It provides a simple task list with local persistence and date-and-time reminders.

## Project overview

The app is designed to help users keep a lightweight list of tasks on their device. Tasks contain a title, optional notes, an optional due/reminder time, and a completion state.

**Current project status:** The repository contains the Android application source and a GitHub Actions build workflow. No public Google Play listing or hosted interactive demo is documented. The repository currently does not include Gradle wrapper scripts, so use Android Studio for the simplest setup or install the Gradle version used by CI for command-line builds.

## Implemented functionality

- **Create tasks:** Add a task with a required title, optional notes, and an optional date/time.
- **View tasks:** Display saved tasks in a list, with completion progress and due-time information.
- **Complete tasks:** Mark a task as complete or incomplete.
- **Delete tasks:** Remove a task from the list.
- **Local persistence:** Store task records in a Room database on the device.
- **Scheduled reminders:** Schedule a device alarm for a future task due time and display a notification when it fires.
- **Reboot recovery:** Re-schedule pending task reminders after the device reports that it has completed booting.
- **Notification permission:** Request the Android 13+ runtime notification permission.

The current UI is a single task-list screen with an add-task dialog. Task editing, cloud synchronization, user accounts, categories, priorities, and analytics are not implemented in the inspected source.

## Problem statement

People often need a straightforward way to record tasks, remember due times, and track completion without depending on an online account. Productivity Pro addresses this basic use case by combining a local task list, Room persistence, and on-device reminder notifications in one Android application.

## How it works

1. The user creates a task in the Compose interface and may select a due date and time.
2. The ViewModel calls the repository to insert the task into the Room database.
3. Room exposes task changes as a Kotlin Flow; the ViewModel converts this stream to a StateFlow consumed by the UI.
4. If a due time is provided, the app schedules an Android alarm. The reminder receiver creates a notification when the alarm is delivered.
5. When the device reboots, the boot receiver queries incomplete tasks with due times and schedules their reminders again.

Reminders use `AlarmManager.setAndAllowWhileIdle`; the implementation does not request the special exact-alarm permission. Delivery timing can therefore be affected by Android power-management behavior. On Android 13 and later, notifications also depend on the user granting notification permission.

## Architecture

The current source is organized around a small MVVM-style flow:

| Layer | Implementation |
|---|---|
| UI | Jetpack Compose screen, task cards, and add-task dialog in `MainActivity.kt` |
| State / presentation | `ProductivityViewModel`, exposing task data as `StateFlow` |
| Repository | `TaskRepository`, providing task operations over the DAO |
| Persistence | Room `Task` entity, `TaskDao`, and `AppDatabase` |
| Reminders | `ReminderScheduler`, `ReminderReceiver`, and `BootReceiver` |

This describes the code currently present; a separate domain layer, dependency-injection framework, and dedicated navigation graph are not present in the inspected source.

## Technology stack

| Component | Technology / version |
|---|---|
| Programming language | Kotlin 2.0.21 |
| Android UI | Jetpack Compose |
| Design system | Material 3 |
| Architecture components | AndroidX ViewModel, Lifecycle Compose |
| State and asynchronous data | Kotlin Coroutines and Flow |
| Local database | Room 2.7.0 with KSP |
| Notifications and scheduling | Android AlarmManager, BroadcastReceiver, NotificationCompat |
| Android Gradle Plugin | 8.9.2 |
| Gradle used by CI | 8.11.1 |
| Java toolchain target | Java 17 |
| Compile SDK | 36 |
| Target SDK | 36 |
| Minimum SDK | 24 (Android 7.0) |

Dependency versions are maintained in `gradle/libs.versions.toml`.

## Repository structure

```text
Productivity-Pro-App/
├── .github/
│   └── workflows/
│       └── android-build.yml
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/naveen/productivitypro/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/
│       │   │   │   ├── AppDatabase.kt
│       │   │   │   ├── Task.kt
│       │   │   │   ├── TaskDao.kt
│       │   │   │   └── TaskRepository.kt
│       │   │   ├── notifications/
│       │   │   │   ├── BootReceiver.kt
│       │   │   │   ├── ReminderReceiver.kt
│       │   │   │   └── ReminderScheduler.kt
│       │   │   ├── ui/theme/
│       │   │   │   └── Theme.kt
│       │   │   └── viewmodel/
│       │   │       └── ProductivityViewModel.kt
│       │   └── res/
│       └── test/
│           └── java/com/naveen/productivitypro/data/
│               └── TaskTest.kt
├── docs/
│   └── PRIVACY_POLICY.md
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
└── settings.gradle.kts
```

> **Build tooling note:** `gradlew`, `gradlew.bat`, and `gradle/wrapper/` are not currently present in the repository tree.

## Requirements

- Android Studio with Android SDK Platform 36 and Android SDK Build-Tools 36.0.0.
- JDK 17.
- For command-line builds, Gradle 8.11.1 installed and available on `PATH` (the CI workflow uses this version).
- An Android emulator or physical device running Android 7.0 / API 24 or later.

## Setup and run

1. Clone the repository:

   ```bash
   git clone https://github.com/Naveen022004/Productivity-Pro-App.git
   cd Productivity-Pro-App
   ```

2. Open the cloned project directory in Android Studio.
3. Allow Android Studio to sync the Gradle project. Install the SDK components it requests, including Android SDK 36.
4. Select the `app` run configuration and an emulator or connected Android device.
5. Run the app.

### Build from the command line

Because the repository does not currently include a Gradle wrapper, first install Gradle 8.11.1 and configure it on your system `PATH`. Then run these commands from the repository root.

**Windows PowerShell**

```powershell
gradle --version
gradle :app:assembleDebug
```

**macOS / Linux**

```bash
gradle --version
gradle :app:assembleDebug
```

The debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

The debug build uses the `.debug` application ID suffix configured in the app module.

## Tests and continuous integration

The repository includes [Android CI](.github/workflows/android-build.yml), triggered by pushes and pull requests targeting `main`. The workflow configures JDK 17, Gradle 8.11.1, and Android SDK 36, then runs:

- `gradle test`
- `gradle lint`
- `gradle :app:assembleDebug`
- `gradle :app:bundleRelease`

The current unit-test source contains basic checks for the task completion state. See the [GitHub Actions page](https://github.com/Naveen022004/Productivity-Pro-App/actions) for run results; a workflow definition alone does not establish that the latest run passed.

## Screenshots and demo

No verified application screenshots or hosted interactive demo are currently included in the repository. Add genuine emulator or device screenshots here when available; do not substitute mockups for captures of the running app.

To try the application, build and run it locally using the instructions above.

## Privacy

The app source stores task data in a local Room database and schedules reminders on the device. The repository also includes a [privacy policy](docs/PRIVACY_POLICY.md). Review the implementation and policy together before distribution, and update the disclosures if data collection, analytics, advertising, accounts, or cloud synchronization are introduced.

## Release status and next steps

No public Play Store listing or signed release artifact is documented. Before publishing, verify the current build on supported Android versions, test notification behavior with and without permission, validate reminder behavior across reboot and power-management conditions, configure release signing securely, and complete the Play Console listing and required disclosures. Do not commit signing keys or passwords.

Potential future improvements (not claims about current functionality):

- Add task editing and more flexible task organization.
- Add automated tests for database operations, ViewModel behavior, and reminder scheduling.
- Add verified screenshots and a release/demo link when available.
- Add and commit the Gradle wrapper to make builds reproducible without a pre-installed Gradle distribution.

## Author

**Naveen Sindhu** · [GitHub](https://github.com/Naveen022004)
