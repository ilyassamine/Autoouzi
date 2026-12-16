AUTOO UZI — Dealership Manager v2.0

CONTENTS
- index.html: app
- manifest.webmanifest: Android install metadata
- sw.js: offline app cache
- icons/: app icons

FEATURES
- Dashboard and KPIs
- Vehicle inventory (up to practical browser storage limits)
- Add/edit/delete vehicles, status, purchase/repair/other costs and asking price
- Up to 4 compressed photos per vehicle
- Customer and lead tracking, follow-up dates and WhatsApp shortcut
- Sales recording and net profit calculations
- Monthly revenue/profit reports and conversion indicator
- French and Arabic interface toggle
- JSON backup and restore
- PWA/offline shell

IMPORTANT INSTALLATION
A PWA must be served from HTTPS (or localhost) to be installable. Opening index.html directly from Downloads/file:// will let you test some functions, but will NOT enable PWA installation/offline service worker.

FREE PUBLISH OPTION: GitHub Pages
1. Create/sign in to a free GitHub account.
2. Create a new public repository, e.g. autoouzi-dealership.
3. Upload ALL files/folders from this package, preserving the structure (index.html at repository root).
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS URL it gives you in Chrome on Android.
6. In Chrome menu (⋮), choose Install app (or Add to Home screen). Launch from the new icon.
7. Export a backup regularly. Data/photos are stored locally in that browser on that device and are not synced to other phones.

PRIVACY
This is a local-first single-device app. It does not send customer data to a server. Do not store sensitive identity documents or banking information. Browser storage can be cleared by Android/browser cleanup; keep backups.
