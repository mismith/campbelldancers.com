# Campbell website archive

- This is the historical website, preserved at `https://mismith-campbell-dancers.web.app`. The current `campbelldancers.com` website is separate; do not modify its DNS or registration service.
- The original Firebase project `campbell-dancers` is retired. Historical database, 707 Auth records, Storage and code are backed up. Firebase enrollment was removed from this source in January 2024.
- Deploy only Hosting using `firebase.archive.json` in project `firebase-mismith`; `npm run deploy` does this. Never deploy the original functions or original Firebase config.
- Preserve the existing Vue interface and `static/robots.txt`. Hosting applies `noindex, nofollow`.
- Use the original lockfile. The preserved build was generated with the legacy webpack toolchain; on Node 22 use `NODE_OPTIONS=--openssl-legacy-provider npm run build`.
- Keep credentials, account exports and private data out of Git.
