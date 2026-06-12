# The System — Solo Leveling Dashboard (Android app)

Your stats, quests, XP, and streak — saved on-device, works fully offline.

## Fastest way to get it on your phone (2 minutes, no APK needed)

1. Host this folder anywhere with HTTPS. Easiest options:
   - **Netlify Drop**: go to https://app.netlify.com/drop and drag this folder in. Done.
   - **GitHub Pages**: push the folder to a repo, enable Pages in settings.
2. Open the URL in **Chrome on your Android phone**.
3. Tap the **⋮ menu → "Add to Home screen" → Install**.

It installs like a real app: its own icon, full screen, no browser bar, works offline.
This is a PWA — for a personal tracker it's functionally identical to an APK.

## Want an actual .apk file?

### Option A — PWABuilder (no coding)
1. Host the folder as above.
2. Go to https://www.pwabuilder.com, paste your URL.
3. Click **Package for stores → Android**. It generates a signed APK/AAB you can
   sideload or publish to the Play Store.

### Option B — Capacitor (full native project)
Requires Node.js and Android Studio on your computer:

    npm install -g @capacitor/cli
    mkdir system-app && cd system-app
    npm init -y && npm install @capacitor/core @capacitor/android
    npx cap init "The System" com.yourname.thesystem --web-dir=www
    mkdir www && cp /path/to/this/folder/* www/
    npx cap add android
    npx cap open android      # opens Android Studio → Build → Build APK

## Files

- index.html — the entire app (UI + logic, zero dependencies)
- manifest.json — makes it installable
- sw.js — service worker, caches everything for offline use
- icon-192.png / icon-512.png — app icons

Data is stored in localStorage on your device. Nothing leaves your phone.
