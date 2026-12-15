# CaffeineClue (DuurveX-Tech)

One glance: coffee or not? This one codebase gives you three things:

| What | Folder | Who it's for |
|---|---|---|
| Installable web app (PWA) | `www/` | Testing on iPhone and Android right away, no app store |
| Android app | `android/` | Real APK for your phone, then Google Play |
| iPhone app (later) | added with `npx cap add ios` | Needs a Mac or a cloud Mac build |

All three run the same `www/index.html`. Change the app there, then run `npx cap sync` to copy it into the Android project.

---

## 1. Web app: test on both phones today

**Share link for testers (Android + iPhone):** https://caffeineclue.duurvextech.com/try/

**Live link:** https://caffeineclue.duurvextech.com/ (redeployed automatically whenever `www/` changes).

The web app has to be served from a real **https** address. Pick one:

- **Netlify Drop (easiest, free):** go to https://app.netlify.com/drop, drag the `www` folder onto the page, and you get an https link in seconds.
- **GitHub Pages:** push this project to GitHub, then Settings → Pages → serve from the `www` folder (or copy `www` into a `docs` folder).
- **Your own site:** upload the contents of `www/` to a folder such as `duurvextech.com/caffeineclue/`.

Then add it to the home screen:

- **iPhone (Safari):** open the link → Share button → **Add to Home Screen** → Add.
- **Android (Chrome):** open the link → ⋮ menu → **Install app** (or "Add to Home screen").

It opens full screen with its own icon and works offline after the first visit. Each phone keeps its own log.

---

## 2. Android app (APK)

### Fastest: download on your phone

Open this link on your Android phone: https://caffeineclue.duurvextech.com/CaffeineClue.apk, then tap the file and Install. It always gives the newest build.

### Option A: let GitHub build it (no Android Studio needed)

1. Create a new GitHub repository and push this whole folder to the `main` branch.
2. Open the repository's **Actions** tab. The **Build Android APK** workflow runs automatically (or press "Run workflow").
3. When it finishes (about 5 minutes), open the run and download **CaffeineClue-debug-apk**. Unzip it to get `app-debug.apk`.
4. Copy the APK to your Android phone and open it. Allow "install unknown apps" for your file manager or browser when asked.

### Option B: Android Studio on your Windows laptop

1. Install Node.js 22 (LTS) and Android Studio.
2. In this folder, run:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, plug in your phone (USB debugging on) and press **Run ▶**, or use Build → Build APK(s).

### Putting it on Google Play (your DuurveX-Tech developer account)

**Store category:** App category **Health & Fitness**. Tags: caffeine, coffee, sleep.

1. In Android Studio: **Build → Generate Signed App Bundle / APK → Android App Bundle**. Create an upload keystore and keep it safe (never commit it). Losing it means you can't update the app.
2. Upload the `.aab` file in the Play Console, starting with an **Internal testing** track.
3. App ID: `com.duurvextech.caffeineclue`. Before publishing, raise `versionCode` and `versionName` in `android/app/build.gradle` for each release.
4. **Privacy policy URL** for the Play listing: https://caffeineclue.duurvextech.com/privacy.html (also in `www/privacy.html`; you can copy it to duurvextech.com).

---

## 3. iPhone app (when you're ready)

Capacitor iOS builds need Xcode, which runs only on a Mac. Without a Mac:

- Keep testing with the web app (step 1). On iPhone it behaves like an app.
- **App Store category:** primary **Health & Fitness**, secondary **Food & Drink**.
- When you want TestFlight or the App Store, run `npx cap add ios` and build in the cloud with **Codemagic** or **Ionic Appflow**, using your Apple Developer account. Both offer hosted Macs.

---

## Project map

```
www/                      the app (edit here)
  index.html              all screens and logic
  manifest.webmanifest    home-screen name, colors, icons
  sw.js                   offline support
  icons/                  web and iPhone icons
android/                  Android Studio project (icons and splash already set)
capacitor.config.json     app ID and name
.github/workflows/        cloud APK build
icon-512-play.png         Google Play store icon
icon-1024.png             App Store icon
```

Caffeine figures are estimates from a standard half-life model, not medical advice.
