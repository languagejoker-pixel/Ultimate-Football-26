ULTIMATE FOOTBALL 26 - packaging notes
=====================================
This folder holds the game (index.html) plus what you need to install it as an app.
I could not build the APK file itself in my workspace (it has no Android SDK), so you build it with one of these.

A) INSTALL AS AN APP ON ANDROID (no APK needed)
   1. Upload this folder to any HTTPS web host (GitHub Pages, Netlify, etc.).
   2. Open the address in Chrome on the phone > menu > "Install app" / "Add to Home screen".
   It then runs fullscreen and works offline.

B) MAKE A REAL APK FROM THE WEB ADDRESS (easiest)
   1. Do step A.1 so the game has an https address.
   2. Go to pwabuilder.com, paste the address, press Start, choose Android and download the package.
      It gives you an .apk (and .aab) you can install.

C) MAKE AN APK FROM THIS FOLDER WITH CAPACITOR (needs Node.js and Android Studio on your computer)
   npm install
   npx cap add android
   npx cap sync
   npx cap open android      (then in Android Studio: Build > Build Bundle(s)/APK(s) > Build APK)
   The game files are in the "www" folder.

D) KAIOS PHONES (Telstra Lite 2 and similar)
   The file manifest.webapp is for KaiOS. Zip index.html, manifest.webapp and the icon-*.png files
   together (zip the files, not the folder) as application.zip and install it with the KaiOS
   WebIDE/sideloading tool, or open the hosted address in the phone browser.
   Keys: D-pad move/select, Right softkey sprint, 1 pass, 2 through ball, 3 cross, OK shoot,
   4 skill move, 5 camera, 6 switch player, 7 shield, 8 tackle, Back or Left softkey pause/back.
   Lite mode switches on automatically on small screens (it can be toggled on the main menu).
