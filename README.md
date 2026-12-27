# سیده یسری
Game: www/index.html (open it in a browser). Character art: assets/.

## Put it online
Drag the `www` folder onto app.netlify.com/drop, or publish it with GitHub Pages. Share the HTTPS link.
On a phone, use the browser menu > Add to Home screen.

## Build the APK with GitHub (no Android tools needed)
1. Create a GitHub repository and upload everything here, including the .github folder.
2. Open Actions > Build APK and wait for it to finish.
3. Download the `yosra-apk` artifact and unzip it.

## Or build on your computer (Node 20, JDK 17, Android Studio)
    npm install
    npx cap add android
    npx cap open android     # Build > Build APK(s)
After editing the game: npx cap sync

## Install
Copy app-debug.apk to the phone, open it, and allow installs from that source.
This is a debug build; Google Play needs a signed release build.
