APP ICONS PREVIEW - Abhivorn Technologies

Open index.html in Chrome or Edge. Choose a tab at the top right.

SOURCE CODE TAB (for the developer)
1. Click "Choose icon" and pick one 1024 x 1024 PNG. It shows on iPhone and Android.
2. Switch between iPhone and Android to check both.
3. On Android, choose "An Android layer" if your PNG was made for Android (108 dp).
   It is then used exactly as uploaded. For all other icons keep "A normal icon".
4. Use "Icon size" to make the icon bigger or smaller. Each phone keeps its own size.
5. Click "Download for Xcode" or "Download for Android Studio".

   XCODE ZIP           Replace Assets.xcassets/AppIcon.appiconset in the project (Xcode 14 or newer).
   ANDROID STUDIO ZIP  Copy the contents of "res" into app/src/main/res/
                       Delete old ic_launcher files of another type (.webp) and any second
                       ic_launcher_background colour.

STORE TAB (for App Store and Google Play)
1. The app icon is used automatically. To use another one, click "Use a different icon for the store".
2. Type the app name and developer name.
3. Click + to add your screenshots, or drop the files on the page. Drag the row in the phone to slide it. App Store and Google Play have separate lists.
4. On Google Play, add the 1024 x 500 feature graphic.
5. Look at "Store checks". A red cross tells you what to fix.
6. Click "Download Google Play icon (512)" or "Download App Store icon (1024)".
   Apple takes the App Store icon from the app build, so its 1024 file is for preview and sharing.

Ratings, size and age on the store pages are examples, not real store data.
The checks follow the store rules read in December 2026. The stores make the final decision.

GOOD TO KNOW
- Click your app icon on the phone to see it large. "What gets cut" shows the part the phone removes.
- When you save over the same PNG in your design app, the preview updates by itself.
- The preview is a close copy of a phone, not a real build. Nothing is uploaded anywhere.

RUN AS A LOCAL SERVER (optional, needs Python)
In PowerShell, inside this folder:
  python -m http.server 8090 --bind 127.0.0.1
Then open http://localhost:8090   Press Ctrl+C to stop.
