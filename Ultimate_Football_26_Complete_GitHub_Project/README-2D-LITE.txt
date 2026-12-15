ULTIMATE FOOTBALL 26 — 2D LITE EDITION
=====================================

This edition changes the match view from 3D to lightweight 2D overhead gameplay.
The original game menus, teams, match simulation, controls and other screens are retained.
Players are drawn as colourful, large-headed cartoon footballers inspired by the supplied reference image.

IMPORTANT
This is the optimized web-game source package, NOT a compiled APK. This workspace does not have the Android SDK/Gradle build chain needed to produce and sign an APK.

FILES
- index.html: game
- manifest.webmanifest / icons: app metadata and icons
- capacitor.config.json / package.json: Capacitor Android project settings

APK BUILD (requires a computer with Node.js + Android Studio + Android SDK)
1. Extract this ZIP.
2. Open a terminal in the extracted folder.
3. Run: npm install
4. Run: npx cap add android
5. Run: npx cap sync android
6. Run: npx cap open android
7. In Android Studio choose Build > Build Bundle(s) / APK(s) > Build APK(s).
8. Transfer the resulting app-debug.apk to the phone and install it.

The Telstra Lite 2's exact Android/API compatibility still needs to be verified on-device.
