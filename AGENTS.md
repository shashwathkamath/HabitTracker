# HabitTracker agent guide

HabitTracker is a Kotlin Android app built with Jetpack Compose and Material 3. The Android application lives in the `:app` module.

## Project layout

- `app/src/main/` contains application code, resources, and the Android manifest.
- `app/src/test/` is the location for local JVM tests.
- `app/src/androidTest/` is the location for device and emulator tests.

## Build and test

Run these from the repository root with the Gradle wrapper and the Android SDK configured:

```sh
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

For changes that need device or emulator coverage, run `./gradlew :app:connectedDebugAndroidTest` with a device connected or an emulator running.

## Working in this repo

- Follow the existing Kotlin, Compose, and Material 3 patterns. Reuse existing components and theme values where practical.
- Keep changes focused on the task. Use the Gradle version catalog when changing dependencies.
- Keep credentials, signing keys, and machine-specific SDK configuration out of Git.
- Run the checks relevant to the change and report which checks ran and any blockers.
