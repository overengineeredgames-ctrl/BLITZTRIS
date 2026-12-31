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
5. Copy the Firebase Web app config into `www/firebase-config.js` (replace every `PASTE_...` value).
6. Enable Email/Password in Firebase Authentication. Username accounts use a private internal Firebase email alias so players can log in with their username; no real email address is exposed in the public username index.
7. Download the Android `google-services.json` and store its base64 contents as the GitHub Actions secret `GOOGLE_SERVICES_JSON_BASE64`.

Deploy the Firestore rules and leaderboard index with:

```sh
firebase deploy --only firestore
```

The rules permit public username-claim and leaderboard reads, but the username index stores only a Firebase UID (not an email address). Authenticated solo score creation is limited to the signed-in user's own username. Score records and username claims are immutable. The leaderboards include solo scores by mode and multiplayer wins with current and best win streaks. Multiplayer results are saved once per online match for each player. Waiting multiplayer rooms show a numeric countdown; hosts can cancel a room and other players can leave. After five idle minutes, hosts can choose to keep a room open, otherwise it closes. The match browser removes expired waiting rooms. The current account flow creates username/password accounts; email-address sign-in works for Firebase email accounts provisioned with a real email address. Password recovery for username-only accounts needs a recovery-email feature before public launch.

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

