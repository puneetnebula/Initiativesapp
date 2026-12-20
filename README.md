# Pulse · Initiative Tracker (v2.0 / R3)

Shared long-horizon initiative tracker PWA for Puneet & Vibha.

## What's New in Release R3
- **PUL-05:** "What Changed" activity indicator showing updates made by the other person since you last opened an initiative.
- **PUL-06:** Firestore split to per-initiative docs (`initiatives/{id}`), automatic one-time migration from `pulse_initiatives/default_workspace`, optional Google Sign-In in Settings, and `firestore.rules`.
- **PUL-07:** Pinned Links strip inside each initiative + global Quick Scratchpad inbox (with 1-tap promotion to Next Move).
- **PUL-10:** 6-Week Active Season (`In Focus` soft cap of 3, `Simmering`, `Parked`) + `Focus` lens pill on Home.
- **PUL-11:** Optional Two-State Hill Indicator (`Uphill · Figuring it out` vs. `Downhill · Executing`) with toggle in Settings.

## Deploying to GitHub / Vercel
Upload all files in this folder to the root of your GitHub repository. Vercel will auto-deploy.

## Locking Down Firestore Rules (Optional after enabling Google Auth)
1. In Firebase Console (`initiativesapp-aa036`), enable **Authentication → Sign-in method → Google**.
2. Replace `YOUR_WIFE_EMAIL_HERE` in `firestore.rules` with Vibha's Google email, then paste into **Firestore Database → Rules** and click **Publish**.
3. Sign in once from **Settings → Cloud Sync & Backup → Sign in with Google** on each device.
