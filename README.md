# Orthopedic Surgical Logbook

A surgical logbook that runs in the browser: log operations, attach X-rays, dictate the operation note, and save each case as a PDF. Cases sync between your devices through your own Firebase project.

**Open it:** https://ammaryj77.github.io/Orthopedic-Logbock/

## Firebase setup (once)

1. Go to https://console.firebase.google.com and click **Create a project** (Google Analytics is not needed). The free Spark plan is enough.
2. **Add a web app:** Project overview → the **</>** (Web) icon → give it a name → **Register app**. Copy the `firebaseConfig` it shows.
3. **Turn on sign-in:** Build → **Authentication** → Get started → **Sign-in method**:
   - **Email/Password** → Enable → Save (for signing in with an email and password).
   - **Google** → Enable → Save (optional, for the Sign in with Google button).
   - Optional: **Templates** lets you change the wording of the password-reset and verification emails.
4. **Allow the website address:** Authentication → **Settings** → **Authorized domains** → Add domain → `ammaryj77.github.io`.
5. **Create the database:** Build → **Firestore Database** → Create database → choose a location near you → start in **production mode**.
6. **Set the security rules:** Firestore Database → **Rules** → replace everything with the contents of [`firestore.rules`](firestore.rules) → **Publish**.
7. **Connect the app:** either paste the `firebaseConfig` into [`firebase-config.js`](firebase-config.js) (all devices then use it automatically), or paste it into the app's setup screen on each device.

Firebase **Storage is not used** (it needs a paid plan). X-rays are compressed to under 1 MB and kept in Firestore with the case.

## Accounts

- **Create account** with any email and a password of at least 8 characters; a verification email is sent.
- **Forgot password?** on the sign-in screen sends a reset link.
- **Change password** (in the header while signed in) sends a link to set a new password.
- An email/password account and a Google account are separate logbooks, even with the same email. Use Back up and Restore to move cases between them.

## Where data is kept

- Cases: Firestore, at `users/<your-user-id>/cases`.
- X-rays: Firestore, at `users/<your-user-id>/images`.
- Each device also keeps an offline copy, so the logbook opens and saves without internet; changes sync when the connection returns.
- **Back up** downloads everything (cases and images) as one `.json` file. **Restore** uploads a backup.
- Cases saved with the earlier on-device version are detected after sign-in, and an **Upload them** button moves them into Firebase.

## Privacy

Your logbook contains patient information. Check that your hospital allows storing it in Google Cloud (Firebase) before using real patient data. Use initials or hospital numbers rather than names, and crop names off images.

This repository holds only the app. Do not commit backup files, PDFs, CSV exports or images. The `.gitignore` blocks those file types.

To lock the database to your own Google account only, change the rule condition in `firestore.rules` to:

```
request.auth != null && request.auth.uid == uid && request.auth.token.email == "you@example.com"
```

## Dictation

The Dictate button uses the browser's speech recognition (Chrome and Edge send audio to their speech service). For on-device dictation use the system dictation: Fn twice on Mac, Windows + H on Windows, or the microphone key on a phone keyboard.
