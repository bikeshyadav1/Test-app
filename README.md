# Pre-Test Android app

This Android Studio project packages the existing Pre-Test web app into an offline-capable Android WebView app. Quiz content and local progress are stored on the device.

## Build an APK automatically with GitHub
1. Create a new GitHub repository (for example `pre-test-android`).
2. Upload all files in this folder to the repository root.
3. Open **Actions** and allow workflows if GitHub asks.
4. Select **Build Pre-Test APK** → **Run workflow**.
5. When it finishes, open the workflow run and download the `Pre-Test-Android-APK` artifact. Extract it to get `app-debug.apk`.

## Build locally
Open this folder in Android Studio and build the `app` module, or run `gradle assembleDebug` with Android SDK Platform 35 installed.

The generated debug APK is suitable for testing and direct installation. A Play Store release requires a separately configured release signing key.
