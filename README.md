# FlickBattle Android app

Fullscreen Android WebView wrapper for https://flickbattle.xo.je/index2.html.

## Upload from Android
1. Extract this ZIP.
2. Upload the CONTENTS of the extracted folder to the ROOT of your GitHub repository, not the outer folder and not the ZIP.
3. The root of the repository must directly contain `settings.gradle`, `build.gradle`, `gradle.properties`, `app/`, and `.github/`.
4. Commit to the `main` branch.
5. Open Actions > Build FlickBattle APK > Run workflow.
6. When successful, download the `FlickBattle-debug-apk` artifact, extract it, and install `app-debug.apk`.

If the repository already contains the previous attempt, the safest approach is to create a new empty repository and upload these project contents there. Make sure the hidden `.github` folder is included.

The app needs internet access. Website login/features remain dependent on the website's compatibility and policies.
