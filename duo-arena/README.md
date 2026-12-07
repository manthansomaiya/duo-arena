# Duo Arena

A free, responsive, installable two-player arcade website. It includes eight local multiplayer games:
- Tic-Tac-Toe
- Connect Four
- Rock Paper Scissors
- Memory Match
- Number Battle
- Hand Cricket
- Dice Battle
- Quick Tap

## Run locally
Open `index.html` in a browser. For the PWA/offline features, serve the folder over localhost or HTTPS.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `duo-arena`.
2. Upload the contents of this folder (not the ZIP file itself) to the repository root. Make sure `index.html`, `app.js`, `style.css`, `manifest.json`, `sw.js`, and `assets/` are visible at the top level.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main**, folder **/(root)**, then click **Save**.
6. Wait a few minutes. GitHub will show your public website URL in Settings → Pages.

## Install as an app
Open the published HTTPS website in Chrome on Android. Use the browser menu → **Install app** or **Add to Home screen** if offered. The site includes a web app manifest and service worker for install/offline support.

## Notes
- No account, backend, database, or paid service is required.
- Games are designed for two people sharing one device.
- Scores are session-only and reset when the page is refreshed.
- This is a PWA, not a Play Store APK. Publishing an APK to Google Play is a separate process and may involve fees.
