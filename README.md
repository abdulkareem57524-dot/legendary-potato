# MyApplication

A clean Android Studio starter project using Kotlin, AndroidX, Material Components, and View Binding.

> **Important:** This is a starter/demo app, not an existing custom app. Its sample screen shows a greeting and a button-tap counter. Replace the sample screen, app name, package ID, icon, and store listing details with your actual app details before publishing.

## Project structure

- `app/` — Android application module and source code
- `app/src/main/` — Kotlin activity, manifest, layouts, and resources
- `app/src/test/` — local unit tests
- `app/src/androidTest/` — instrumented Android tests
- `.github/workflows/` — GitHub Actions build and optional upload-keystore workflows
- `gradle/libs.versions.toml` — dependency and Android Gradle Plugin versions

## Requirements

- Android Studio compatible with Android Gradle Plugin (AGP) 9.5.0
- JDK 17
- Android SDK Platform 36
- Gradle 9.6.0 (the GitHub Actions workflow installs this version)

This archive intentionally does not include a Gradle Wrapper JAR. The GitHub Actions workflow installs Gradle directly, and Android Studio can use a locally installed compatible Gradle version.

## Open and run in Android Studio

1. Extract this ZIP file.
2. In Android Studio, choose **Open** and select the extracted project folder containing `settings.gradle.kts`.
3. Allow Gradle sync to finish. Install Android SDK Platform 36 if Android Studio asks.
4. Run the `app` configuration on an emulator or Android device.

## Upload to GitHub

Upload the **contents of this folder** to the repository root. Do not upload an extra enclosing `MyApplication/` folder. The repository root should directly contain `README.md`, `.gitignore`, `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `gradle/`, `app/`, and `.github/`.

## GitHub Actions

The **Build Debug and Signed Release** workflow runs on pushes and can also be started manually. It builds and uploads a debug APK. It builds signed release APK/AAB files only when all four repository Actions secrets are configured:

- `KEYSTORE_BASE64` — Base64-encoded upload keystore
- `KEYSTORE_PASSWORD` — keystore password
- `KEY_ALIAS` — key alias
- `KEY_PASSWORD` — key password

The **Create Upload Keystore** workflow can generate an upload keystore. Save the generated keystore and credentials securely. Never commit keystores, passwords, API keys, or secret values to GitHub.

If release secrets are missing, the workflow skips signed release builds and still uploads the debug APK.

## Build locally

With Gradle 9.6.0, JDK 17, and Android SDK Platform 36 configured, run from the project root:

```bash
gradle --no-daemon clean :app:assembleDebug :app:testDebugUnitTest
```

The debug APK is written to `app/build/outputs/apk/debug/`.
