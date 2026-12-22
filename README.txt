# NAS100 Pulse — phone-first PWA starter

This is the first-stage installable app shell. It has a mobile dashboard, news categories, economic-calendar structure, and local preferences.

## Important
This version does **not** fetch live news, economic-calendar values, market prices, AI analysis, or push alerts. It deliberately shows placeholders rather than fabricated market information. Those features require connecting trustworthy data providers and a secure backend. Do not trade from this prototype.

## Publish using only your Android phone
1. Sign in to GitHub in Chrome and create a **public** repository named `nas100-pulse`.
2. In the repository, tap **Add file → Upload files**.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this ZIP. Commit the files to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for GitHub Pages to publish. Open the URL shown on that page in Chrome.
7. Chrome menu ⋮ → **Install app** or **Add to Home screen**.

GitHub Pages sites are public on the internet. Do not put API keys, passwords, or private data in this repository. GitHub Pages supports static files, not server-side code.

## Next stage
Connect a backend for:
- trusted RSS/news feeds and source timestamps
- US economic calendar with actual/forecast/previous values
- AI impact summaries that separate facts, rumours and expectations
- scheduled briefing and reliable notifications

Keep API keys on the backend, never inside `index.html`.
