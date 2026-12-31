# Victorian Fishing Log

## Publish on GitHub Pages
1. Create/open your GitHub repository.
2. Upload **all four files** in this folder to the repository root: `index.html`, `manifest.json`, `sw.js`, `icon.svg`.
3. Commit the changes.
4. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the published Pages URL. Open it in Chrome on your Android tablet.

## Install on Android
1. Turn on Location in Android quick settings.
2. Open the GitHub Pages HTTPS address in Chrome.
3. Allow location permission when prompted (or Chrome site settings → Location → Allow).
4. Chrome menu ⋮ → **Add to Home screen** or **Install app** → Install/Add.
5. Open the Fishing Log icon. Add a trip and capture GPS; test offline after the app has loaded once.

## Important
- Trips, catches and images are stored locally in the browser's IndexedDB. They are not synchronised between devices.
- Export a JSON backup regularly using the Backup tab. Keep the file somewhere safe.
- Map tiles require internet; GPS points and saved records remain on-device offline.
- GPS accuracy depends on the tablet, location settings and sky visibility.
- Species list is a practical starter list, not a complete official list. Check current Victorian Fisheries Authority rules for legal sizes, bag limits, seasons and protected species.
- Browser data clearing can erase records. Export backups before clearing Chrome data or uninstalling/resetting the device.
