# Retro Gridiron — iPhone PWA package

This package wraps the supplied self-contained HTML game as an installable web app. The original game logic remains in `index.html`; it is already JavaScript (embedded in the HTML), so a separate `.js` file or a rewrite in Swift is not needed.

## Publish it with GitHub Pages

1. On GitHub, create a repository for the game. If you want the easiest setup, make it public. (A private source repository may still publish a publicly reachable Pages website, depending on your GitHub plan/settings.)
2. Upload **all** files and folders from this package, preserving the structure. `index.html` must be at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the URL it gives you, typically `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.
6. On your iPhone, open that URL in **Safari**. Tap **Share → Add to Home Screen**. If offered, enable **Open as Web App**, then tap **Add**.
7. Launch Retro Gridiron from its new Home Screen icon. Rotate the phone to landscape before playing.

## Landscape behavior

The web-app manifest requests landscape orientation, and the game attempts the browser's orientation-lock API when you interact. The game also displays a blocking rotate-to-landscape screen whenever the viewport is portrait. **iOS does not consistently honor web-app orientation locks**, so the package cannot guarantee that an iPhone physically rotates or that iOS will lock it to landscape. The reliable fallback is to turn the phone sideways; the game will remain covered until the viewport is landscape.

## Offline play and saves

- The service worker caches the game shell so it can launch offline after the first successful visit while online.
- Franchise saves and settings remain in the browser's local storage on that iPhone. They are not synced to other devices. Avoid clearing Safari website data if you want to preserve them.
- First open the published site while online, then launch it once from the Home Screen before testing airplane mode.

## Updating the game later

Replace `index.html` (and any changed assets), then publish the commit. If the iPhone keeps showing an older version, close the web app completely and reopen it while online. The service worker cache is versioned in `service-worker.js`; change `retro-gridiron-v1` to `retro-gridiron-v2` when you want to force a fresh cache during an update.

## Files

- `index.html` — supplied game, configured for PWA installation and a portrait blocking screen
- `manifest.webmanifest` — app name, icon references, standalone display, landscape preference
- `service-worker.js` — offline cache
- `icons/` — Home Screen / PWA icons
