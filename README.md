# MyStock News v2

A mobile-friendly watchlist news app for Indian shares.

## Publish/update on GitHub Pages
1. Extract this ZIP.
2. In your existing GitHub repository, choose **Add file → Upload files**.
3. Upload/replace all files in this folder at the repository root.
4. Commit changes. GitHub Pages should redeploy automatically.
5. Open your existing Pages URL in Chrome. If an old version remains, refresh the page or clear that site's cached data.

## Features
- Searchable starter list of commonly followed Indian listed companies, plus manual entry.
- NSE/BSE exchange selector.
- Import `.xlsx` and `.xls` files locally in the browser; preview, select and import detected symbols/names.
- Duplicate detection and local watchlist storage.
- Google News RSS searches for each watchlist entry, with multiple public CORS relay fallbacks.

## Important limitations
- Company dropdown is a starter list, not a complete or live NSE/BSE security master. Unlisted companies can be entered manually.
- Excel import uses common column headings (Symbol, Trading Symbol, Company Name, Stock Name, Security Name, etc.). Broker spreadsheets vary; some may need format-specific mapping.
- News depends on Google News RSS and third-party public CORS relays. These can be rate-limited, blocked or changed; this app cannot guarantee uninterrupted free news.
- Excel is parsed in the browser using the SheetJS library loaded from a CDN. The workbook itself is not uploaded by the app.
- Watchlist is stored in this browser/device only. Clearing browser data can erase it.
- This is a free MVP, not a broker-connected or production-grade financial service. It does not place trades or access Demat accounts.
