# Free Fire Gaming Panel — Android UI Demo

This Android Studio project builds a standalone gaming-themed settings panel.
The requested cheat-related labels are UI placeholders only. The app does not
modify Free Fire, game memory, game files, network traffic, aiming, player
positions, or gameplay.

## Build an APK without Android Studio (GitHub Actions)

1. Create a new **public or private** GitHub repository.
2. On the repository page, choose **Add file → Upload files**.
3. Extract this ZIP on your PC, then upload the *contents* of the
   `FreeFireGamingPanel` folder (including the hidden `.github` folder).
4. Commit the upload to the `main` branch.
5. Open the repository's **Actions** tab.
6. Select **Build Android APK** / **Build Android APK** workflow and click
   **Run workflow** if it has not started automatically after the push.
7. Wait for the run to finish successfully.
8. Open the completed run, find **Artifacts**, and download
   `FreeFireGamingPanel-debug-apk`.
9. Extract the downloaded artifact; it contains `app-debug.apk`.

The workflow uses JDK 17, Android SDK, and Gradle 8.9 on GitHub-hosted runners.
No Android Studio installation is needed on your PC.

## Local build

Open this folder in Android Studio and build `app` if desired.
