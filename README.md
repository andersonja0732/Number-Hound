# Number Hound — Installable Web App

This is the latest Number Hound HTML game packaged as a Progressive Web App (PWA).

## Publish on GitHub Pages
1. Create a **public** GitHub repository named `number-hound`.
2. Upload **all files in this folder** to the repository root (not the ZIP itself). Commit them to the `main` branch.
3. Open repository **Settings → Pages**. Choose **Deploy from a branch**, `main`, `/ (root)`, and **Save**.
4. Wait for GitHub Pages deployment, then open `https://YOUR-USERNAME.github.io/number-hound/`.

## Install
- **iPhone / iPad:** Open the Pages URL in Safari → Share → Add to Home Screen → Add (enable Open as Web App if offered).
- **Android:** Open the URL in Chrome → menu → Install app or Add to Home screen.
- **Chromebook:** Open in Chrome and use the install icon if available, or use the browser link.

Open once while online and allow the page to finish loading before trying offline mode. A GitHub Pages HTTPS URL is needed for service-worker offline caching; opening index.html directly from your downloads does not install the PWA.

## Updating
Edit and commit `index.html` or other files. When updating, also change `number-hound-v1` to `number-hound-v2` (and so on) in `service-worker.js` to replace cached assets. Installed clients may need to close and reopen the app to receive updates.

## Notes
The standalone PWA does not report SCORM scores to Schoology. Use the existing SCORM ZIP for LMS score reporting. GitHub Pages is publicly accessible; do not include student information or secrets.
