
# Loan App APK Demo (React + Capacitor) - Source

This repo is a **demo React web app** wrapped with **Capacitor** to produce an Android APK.
It includes a simple **mock login** (demo credentials) so you can install/test the APK locally.

**Demo credentials**
- Username: `admin`
- Password: `admin123`

---

## What’s included
- Minimal React app (src/) with login, dashboard and simple add-customer mock.
- Capacitor config (capacitor.config.json) to wrap the web app.
- Instructions to build APK locally and via GitHub Actions.

---

## Build APK locally (Android Studio)
1. Install Node.js (16+), npm, Java JDK (11+), Android Studio and Android SDK.
2. In the repo folder:
   ```bash
   npm install
   npm run build
   npx cap add android
   npx cap copy android
   npx cap open android
   ```
3. Android Studio will open. Select a build variant (release/debug) and build APK:
   - Build > Build Bundle(s) / APK(s) > Build APK(s)
   - Locate APK in `android/app/build/outputs/apk/...`

---

## Quick alternative: GitHub Actions build
Add the provided `.github/workflows/android-build.yml` workflow to build signed APK using GitHub runners and upload to Releases. See the workflow file in repo.

---

## Notes
- This is a demo app with mock login. To connect to a real backend, modify `src/config.js` and point `API_BASE`.
- If you want me to produce an actual signed APK for you, I can prepare a GitHub Actions config where you provide a signing key or I can guide you to sign locally.

