# Activity Challenge — PWA

A mobile-friendly, installable Progressive Web App version of the Advent movement challenge.

## Deploy to GitHub Pages

1. Create a GitHub repository (or use an existing one).
2. Upload **all files and folders inside this folder** to the repository root. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` together.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your branch (usually `main`) and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Open the HTTPS URL it provides.

The app must be served over HTTPS (GitHub Pages does this automatically) for installation and offline caching to work. Opening `index.html` directly from a file manager still works as a normal HTML page, but PWA installation/offline caching requires HTTPS or localhost.

## Install on mobile

- **Android / Chrome:** open the GitHub Pages URL, then use the browser menu → **Install app** or **Add to Home screen**.
- **iPhone / Safari:** open the URL in Safari → Share → **Add to Home Screen**.

## Offline and saved progress

The service worker caches the app shell and icon files. After the first successful online visit, the app can open offline. Completed-day progress is stored locally in the browser on that device. It is not synchronized between devices; clearing browser site data may erase it.

## Mobile layout

The calendar uses six columns on wider screens, four columns on phones, and three columns on very narrow screens. The challenge card is height-limited to the visible mobile viewport, has a scrollable content area, and uses touch-friendly controls. Reduced-motion preferences are respected.

## Updating the app

When changing app files, increment `CACHE_NAME` in `sw.js` (for example, `activity-challenge-v1.0.1`) so returning users receive the updated version after deployment.


### Browser bookmark icon
The root `favicon.ico` and 32px/48px PNG favicon files are included separately from the PWA install icons. If an old bookmark still shows the previous icon, remove and recreate the bookmark after the new GitHub Pages deployment; browsers may cache favicons.


### Simplified bookmark favicon
A dedicated `favicon.svg` uses a simplified bell + barbell silhouette so the symbol remains recognizable at tiny browser bookmark sizes. The favicon URL includes a version query (`v=3`) and the service-worker cache has been bumped. After deploying, open the direct favicon URL once and recreate the bookmark; some browsers retain bookmark favicons independently of page cache.
