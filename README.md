# Grand Hotel Royale

A browser-based 3D hotel game, packaged for Android with Capacitor.

## Android APK (GitHub Actions)

1. Push this repository to GitHub.
2. Open **Actions** in the repository.
3. Select **Build Android APK** and choose **Run workflow**, or push to `main` / `master`.
4. When the workflow finishes, open its run and download the artifact named **grand-hotel-royale-debug-apk**.
5. Extract the artifact and install `app-debug.apk` on your Android device. You may need to allow installation from your browser/file manager.

The workflow creates the native Android project, packages the game from `docs/`, builds a debug APK, and uploads it as an artifact.

## Build locally

Requires Node.js 20+, JDK 21, and Android SDK:

```bash
npm install
npm install --save-exact @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

## Gameplay fix

The **🔔 KLOPFEN** button is now restored automatically whenever the player is no longer trapped in the kidnap room or hiding in a closet. It remains hidden only when knocking is not available (before the game starts, while trapped/hidden, or after game over).
