# Stay In Control

Private, offline-first personal life-management app.

## Android APK
1. Upload this whole project to a new GitHub repo (keep the `.github` folder).
2. Actions tab, Build APK, Run workflow. Wait about 5 minutes.
3. Download **stay-in-control-apk** from the run's Artifacts, unzip, install `app-debug.apk` (allow unknown sources).

## iPhone (and Android) as a web app
1. In the repo go to Settings, Pages, and set Source to **GitHub Actions**.
2. Actions tab, Deploy web app, Run workflow. The run shows your link: https://YOUR-NAME.github.io/REPO-NAME/
3. iPhone: open the link in **Safari**, tap Share, then **Add to Home Screen**.
   Android: open in Chrome, menu, **Install app**.

It then opens full-screen like an app and works offline. Data stays on that device.
Note: iPhone apps (IPA) need a Mac and a paid Apple developer account, so Add to Home Screen is the practical route.

## Notifications and saved data
- In the Android APK, reminders, due dates and daily habit reminders fire as real phone notifications, even when the app is closed (allow notifications when asked).
- On the web or iPhone version, alerts show only while the app is open (iPhone limitation).
- Data is saved on the phone only after you allow it. Settings has a backup file button and a restore option.
