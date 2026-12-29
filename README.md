# BLITZTRIS

A fast falling-block game from **Overengineered Games**.

## Project setup

- Android application ID: `com.blitztris.game`
- Web source: `www/index.html`
- Android build: GitHub Actions workflow `.github/workflows/android.yml`
- Firebase plan target: **Spark (free)**

The original game source is being integrated into `www/index.html`. Preserve Easy, Normal, and Hard modes, their 7/9/12-piece bags, Hard-mode hidden preview, and all five one-time items.

## Firebase setup

1. Create a Firebase project on the Spark plan.
2. Enable Authentication providers: Email/Password and Google.
3. Create the Firestore database.
4. Register a Web app and an Android app using `com.blitztris.game`.
5. Put the Web app's Firebase configuration into the app's local web config.
6. Download the Android `google-services.json` and store its base64 contents as the GitHub Actions secret `GOOGLE_SERVICES_JSON_BASE64`.

Deploy Firestore rules with:

```sh
firebase deploy --only firestore:rules
```

The rules permit public leaderboard reads and authenticated score creation for the signed-in user's own username. Score records are immutable. Username claims are immutable.

## Android build

The workflow generates the Capacitor Android project when needed, syncs the web app, builds a debug APK, and uploads it as a GitHub Actions artifact.

A debug APK does not need a private release keystore. Never commit signing keystores, passwords, service-account keys, or private credentials.

## Local development

```sh
npm install
npx cap add android
npx cap sync android
npx cap open android
```

The Android workflow remains blocked until `www/index.html` and Firebase Android configuration are present.
