# Padam Assistant - Android project

## Easiest: build the APK online (no Android Studio)
1. Create a free account at github.com and make a new repository.
2. Upload ALL files from this folder (keep the .github folder).
3. Open the repo > Actions tab > "Build APK" > Run workflow.
4. After ~5 min, open the finished run > Artifacts > download PadamAssistant-apk.
5. Unzip, copy app-debug.apk to your phone, tap it, allow "install unknown apps".

## Or with Android Studio
File > Open this folder > wait for Gradle sync > Build > Build APK(s).
Output: app/build/outputs/apk/debug/app-debug.apk

To update the app later, replace app/src/main/assets/index.html.
