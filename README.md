# Aether TV — Android TV Launcher (APK Project)

## How to Build the Installable APK
1. Extract this ZIP archive.
2. Open the `AetherTV-Launcher` folder in **Android Studio** (Jellyfish or newer).
3. Wait for Gradle Sync to finish.
4. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Your installable APK will be generated at:
   `app/build/outputs/apk/debug/app-debug.apk`

## How to Install on Android TV
Option A — Via ADB (from your PC):
  adb connect <YOUR_TV_IP>:5555
  adb install -r app/build/outputs/apk/debug/app-debug.apk

Option B — Via USB / Send Files to TV:
  Copy `app-debug.apk` to your TV and install it using a file manager.

## Setting as Default TV Launcher
Press the Home button on your TV remote (or use Projectivy / Launcher Manager) and choose **Aether TV**.
