# Kalshi Edge — iPhone web app package

## What it is
A mobile-first installable web app (PWA) with a dark dashboard, public-market scanner, expected-value calculator, and local paper-trading ledger. It uses a $500 starting paper bankroll. No real orders are submitted.

## Publish from an iPhone
The app must be hosted at an HTTPS address before Safari can install it as a Home Screen web app.

One phone-friendly route:
1. Create a free account at GitHub and create a new public repository named `kalshi-edge`.
2. Open the repository in Safari, choose Add file → Upload files.
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, and `icon-512.png` from this package. (You may need to unzip the package in the iPhone Files app first.)
4. In the repository, open Settings → Pages. Set deployment source to Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and open the HTTPS Pages URL in Safari.
6. In Safari, tap Share → Add to Home Screen → Add.

GitHub Pages UI can vary; if uploading several files on iPhone is awkward, a Mac or a trusted static-hosting service may be easier.

## Features
- Fetches up to 600 open markets from the public Kalshi Trade API v2 markets endpoint, if the browser/host permits cross-origin requests.
- Search by title or ticker; sort by volume.
- User-entered independent fair probability.
- EV calculator with user-entered fee assumption.
- Local paper-trade ledger and bankroll.

## Limitations / safety
- Market-data requests may fail if Kalshi or the hosting/browser environment blocks CORS. A production app should route public market data through a small backend proxy with caching and rate limits. The app displays an error instead of fabricating market data.
- This app does not authenticate with Kalshi, submit orders, track real balances or fills, or provide an AI probability forecast.
- Fee defaults to zero as a placeholder. Enter the actual applicable fee before using EV estimates.
- Do not put Kalshi private API keys in this front-end app. Live execution needs a secure, audited backend, demo-environment testing, explicit confirmations, position limits, and current official API documentation.
- Kalshi terms may limit AI/ML processing of exchange data. Review current terms and obtain required permissions before adding such functionality or distributing the app.
- No strategy guarantees profits. This is a research and paper-trading tool, not financial advice.
