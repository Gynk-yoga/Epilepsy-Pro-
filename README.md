# Epilepsy Pro

Pediatric Epilepsy · Clinical Companion

## GitHub Pages deployment

1. Create a new GitHub repository, for example `epilepsy-pro`.
2. Upload all files and folders from this package to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS site in Chrome on Android and choose **Add to Home screen** / **Install app**.

## Package contents

- `index.html` — final clinical app with EEG launch animation
- `manifest.webmanifest` — PWA installation metadata
- `service-worker.js` — offline cache support
- `icons/` — Concept 2 logo-derived app icons and Apple touch icon
- `.nojekyll` — prevents Jekyll processing on GitHub Pages

## Release

Version: 1.0.0


## Final icon

The release package uses the fitted Concept 2 icon with safe padding for launcher masks. The exact 1024px master is in `icons/logo-master-1024.png`.
