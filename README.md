# Channel Media — Phase 01 starter

A mobile-first Android project starter for the Telegram channel media app.

## Current scope
- Kotlin
- Jetpack Compose
- Material 3 dark theme
- Android API 26 minimum, API 36 compile/target
- GitHub Actions debug APK workflow

Telegram TDLib, Room, Media3 and WorkManager are intentionally not included yet. They will be added in their dedicated phases after compatibility checks.

## Build configuration
- Android Gradle Plugin: 8.13.2
- Gradle: 8.13
- JDK: 17
- Kotlin: 2.3.21
- Compose BOM: 2026.09.00

## Build on GitHub
1. Upload this project to a GitHub repository.
2. Open the repository's **Actions** tab.
3. Enable Actions if GitHub asks.
4. Run **Android Debug APK** using **Run workflow**, or push a commit to `main`.
5. Open the completed workflow run.
6. Under **Artifacts**, download `channel-media-debug-apk`.
7. Extract the ZIP on your Android phone and install `app-debug.apk`.

The workflow uses standard GitHub-hosted runners. No billing or paid service is required for this workflow in a public repository. For a private repository, check your included Actions allowance before repeated builds.

## Important
- The APK has not been built or tested by this starter archive.
- No Telegram API credentials belong in this repository.
- Change the package ID only after deciding the final application identity.
