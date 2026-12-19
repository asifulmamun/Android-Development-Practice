# Android-Development-Practice - agent guide

Android Studio practice app in Java (one module, `:app`, package `info.asifulmamun.app1`). Each lesson is one Activity + one layout. Learning code, not production.

## Stack

- Java 8, AGP 7.3.1, Gradle 7.4 wrapper, compileSdk/targetSdk 32, minSdk 21
- AndroidX AppCompat 1.4.1, Material 1.5.0, ConstraintLayout 2.1.3
- Tests: template JUnit / Espresso examples only

## Rules

1. Keep each practice screen self-contained: `XxxActivity.java` + `res/layout/activity_xxx.xml` + a `<activity>` entry in `AndroidManifest.xml`.
2. Only one activity has the `MAIN`/`LAUNCHER` intent filter (now `ButtonWithListener`).
3. No secrets or `local.properties` in git.
4. Code comments and technical docs in English.
5. Default branch: `master`.

## Commands

| Task | Command |
|---|---|
| Build debug APK | `./gradlew assembleDebug` |
| Install on device | `./gradlew installDebug` |
| Unit tests | `./gradlew test` |
| Start a screen | `adb shell am start -n info.asifulmamun.app1/.ActivityName` |

## Docs and workflow

- Analysis: [docs/analysis.md](docs/analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Structure: [docs/structure.md](docs/structure.md)
- Plans: `docs/plans/`
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, and writing a log |
