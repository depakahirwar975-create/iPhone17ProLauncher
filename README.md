# iPhone 17 Pro Launcher (Android — Auto APK Build)

Ek real Android Home Screen Launcher project jo aapke Android phone ke sabhi installed apps ko iPhone 17 Pro style UI (Dynamic Island, Glass Widgets, Spotlight Search, 4-column Squircle Grid aur Frosted Dock) mein dikhata hai.

## Bina PC ke Free APK Kaise Banayein (GitHub Actions)
1. Is ZIP file ko extract karein.
2. [github.com](https://github.com) par login karein aur ek naya repository banayein (jaise `iPhone17ProLauncher`).
3. `iPhone17ProLauncher` folder ke andar ki **saari files aur folders** (including `.github/workflows/build-apk.yml`) ko repository mein upload/push kar dein.
4. GitHub repository ke upar **Actions** tab mein jayein — wahan **Build Android APK** workflow apne aap chalega (2–3 minute lagenge).
5. Build green (✔) hone par us run par click karein aur neeche **Artifacts** section se **`iPhone17ProLauncher-APK`** download karein.
6. Downloaded ZIP ke andar `app-debug.apk` milega — use apne Android phone par install karein aur **Settings → Apps → Default apps → Home app** se **iPhone 17 Pro Launcher** select kar lein.

## Android Studio se APK Kaise Banayein (Optional — PC)
1. Android Studio mein `iPhone17ProLauncher` folder open karein.
2. Gradle sync ke baad **Build → Build Bundle(s) / APK(s) → Build APK(s)** par click karein.
