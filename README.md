# Shelfie

Track food expiry dates, scan grocery receipts and get recipes that use food before it goes off.
In English, French and Arabic, with Moroccan recipes (harira, zaalouk, msemen, loubia, taktouka).
Everything is saved on the phone.

## Install on Android

Open the repo on your phone, tap **Releases**, download `Shelfie.apk` and open it.
Android will ask you to allow installs from your browser: allow it once.

## Install on iPhone

Open `https://hibadoi.github.io/shelfie/` in **Safari**, tap **Share**, then **Add to Home Screen**.
It opens full screen like a normal app.
(A real App Store app needs a Mac and a paid Apple developer account, 99 USD a year.)

## Change the app

Edit `www/index.html` and commit. GitHub rebuilds the APK and the iPhone version every time.

## Files

- `www/` the app itself (HTML, icons, offline support)
- `capacitor.config.json`, `package.json` turn the web app into an Android app
- `.github/workflows/android.yml` builds the APK
- `.github/workflows/pages.yml` publishes the iPhone version
