JTGFlix Android WebView app

Android compatibility: Android 9 and newer (minimum SDK 28).
The app opens https://jtgflix.xyz/ in a full-screen WebView. Top-level links to other hostnames are blocked. The site may load media and other resources from its own or third-party servers.

BUILD THE APK ONLINE WITH GITHUB ACTIONS

1. Sign in to https://github.com/ or create a free account.
2. Create a new repository. Name it JTGFlix. Choose Public or Private, then create it.
3. On the repository page, choose Add file > Upload files.
4. Extract this ZIP on your computer. Open the extracted JTGFlix folder.
5. Upload the CONTENTS of that folder, including the hidden .github folder. Do not upload the outer JTGFlix folder as an extra nested folder.
6. Commit the uploaded files to the main branch.
7. Open the Actions tab in the repository. Select "Build JTGFlix APK" and click "Run workflow" if it has not started automatically.
8. Wait for the workflow to finish with a green check mark.
9. Open the completed workflow run. Scroll to Artifacts and download "JTGFlix-Android-9-to-11-APK".
10. Extract the downloaded artifact ZIP. It contains app-debug.apk. Transfer that APK to your Android 9, 10, 11 or newer device and install it.

The APK is unsigned for Play Store distribution but suitable for direct installation on your own device. Android may ask you to allow your browser or file manager to install unknown apps.

The workflow uses Java 17, Gradle 8.9, and Android SDK build tools in GitHub's cloud runner. No Android Studio installation is needed on your PC.
