# Malayalam Voice Calculator - Google Play Store Release Guide

## 1. Included Files
- `www/index.html` : Complete Malayalam Voice, Scientific & Unit Converter app
- `www/manifest.json` : App manifest configuration
- `package.json` & `capacitor.config.json` : Capacitor Android wrapper configuration
- `privacy-policy.html` : Host this on GitHub Pages / Netlify / Google Sites and paste the URL in Google Play Console

## 2. Generate `.aab` (Android App Bundle) for Google Play Store
1. Install Node.js (LTS) and Android Studio on your computer.
2. Open terminal inside this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, open `android/app/src/main/AndroidManifest.xml` and ensure this permission is present:
   ```xml
   <uses-permission android:name="android.permission.RECORD_AUDIO" />
   ```
4. Go to **Build > Generate Signed Bundle / APK > Android App Bundle (.aab)**, create a Keystore file (keep it safe!), and build `app-release.aab`.
5. Upload `app-release.aab` to **Google Play Console**.
