# MOSH

Party ledger for **Shopon Group** and **Modina Group**.

- You pay a party by **bKash**; a party pays you by **bank**.
- Balance per party = paid by bKash − received by bank (positive: the party owes you).
- Statements (newest first) with Share / Download as PDF, monthly and full-history reports.
- Login with online sync (Firebase), PIN lock, balances hidden until tapped, backup / restore.
- Android app built by GitHub Actions (`.github/workflows/android-apk.yml`), with in-app updates.

**Android APK:** https://github.com/muhammadiafinance-sudo/-MOSH-/releases/download/apk/MOSH.apk

## Online sync (Firebase)
Create a separate Firebase project, enable Email/Password sign-in and Firestore, publish `firestore.rules`,
then paste the web app config into `firebase-config.js`.

## Version
Version name lives in `version.txt`; the build number goes up with every push to `main`.
