# PE — Privacy Policy

Public privacy-policy directory for ParaElys software and websites.

**Live site:** https://paraelys.github.io/ParaElys/

## Available policies

- **Media — ParaElys (Android):** https://paraelys.github.io/ParaElys/media-privacy.html
- `player-privacy.html` is retained as a compatibility redirect for an older Media policy URL.

Each future app, game or website should have its **own accurate privacy policy page** describing that product's data access, collection, sharing, retention, security and deletion. The homepage is a directory, not a substitute for product-specific disclosure.

## Structure

- `index.html` — directory named **PE — Privacy Policy**
- `media-privacy.html` — bilingual Russian/English policy for Media 1.0.0
- `player-privacy.html` — Media policy redirect
- `privacy.css` — responsive styling without third-party scripts
- `favicon.svg` — PE website mark
- `sitemap.xml`, `robots.txt` — search metadata

The Android source code remains separate and private in `ParaElys/ParaElysPlayer`. Its current app ID is `com.paraelys.media`. Before publishing a new app build, update the **in-app privacy link** to point to this public Media policy, and increment `versionCode` for any Play update.

**Important:** Keep `media-privacy.html` at this address while it is referenced in Google Play or the app. Do not rename or delete this repository without migrating all external links.

© 2026 ParaElys.
