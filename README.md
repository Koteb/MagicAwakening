# Magic Awakening

Android prototype for a camera-controlled fantasy magic game.

## Build an APK using GitHub Actions
1. Upload this project to the root of your GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK**, then **Run workflow** (or push a commit).
4. Open the completed workflow run and download the `MagicAwakening-debug-apk` artifact.
5. Extract the ZIP artifact to get `app-debug.apk`, then install it on Android.

## Notes
- Camera access requires granting Android camera permission.
- Microphone permission is declared, but voice input is not implemented.
- MediaPipe and Three.js are downloaded from CDNs; internet is required.
- This is an early prototype, not a finished production game.
