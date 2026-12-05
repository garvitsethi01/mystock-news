# MyStock News — Android-installable MVP

## What it does
- Manually add/remove Indian listed companies and optional NSE symbols.
- Search Google News RSS for each watchlist entry.
- Display one combined feed and per-stock filters.
- Store the watchlist and last fetched headlines locally in the browser.
- Export your watchlist as JSON.
- Install as a standalone app on Android using Chrome.

## Important limitations
- This is a free prototype, not a native APK.
- News is discovered through Google News RSS using the public AllOrigins CORS relay. Public relays can rate-limit, fail, or change availability. The app reports fetch failures rather than pretending it found no news.
- Search relevance is not perfect. Company names can be ambiguous; use distinctive names and symbols.
- No push notifications, background refresh, broker integration, market data, or guarantee of comprehensive/real-time coverage in this MVP.
- Headlines and snippets belong to publishers. The app links to original articles.
- Watchlist is stored locally on the device/browser. Clearing browser data may remove it; export a backup.

## Install on Android (free)
A PWA must be served from HTTPS to be installable. Easiest free route:
1. Create a free GitHub account if needed.
2. Create a new public repository named `mystock-news`.
3. Upload all files from this folder to the repository root.
4. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the HTTPS site.
6. Open the published URL in Chrome on Android.
7. Tap Chrome menu (⋮) → Install app / Add to Home screen.

You can also host the folder on any static HTTPS host. Do not open `index.html` directly from the file manager; service workers/PWA installation require HTTPS or localhost.

## Data and privacy
No account or server is used by this app. The watchlist is kept in localStorage on your device. When refreshing, company names/symbols are sent as search terms to Google News RSS through AllOrigins. Read the providers' privacy terms before using.

## Suggested test entries
- Reliance Industries — RELIANCE
- HDFC Bank — HDFCBANK
- Infosys — INFY
- Tata Consultancy Services — TCS
