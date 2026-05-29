# skycast-legal

Legal documents for **Skycast**, the iOS weather wallpaper app.

This repository hosts the Privacy Policy and Terms of Service that are
referenced by Skycast in App Store Connect and from inside the app's
Settings.

## Live URLs

Once GitHub Pages is enabled (see below), these URLs go live:

| Document | English | Deutsch |
|---|---|---|
| Privacy Policy | https://liquid-me.github.io/skycast-legal/privacy | https://liquid-me.github.io/skycast-legal/de/privacy |
| Terms of Service | https://liquid-me.github.io/skycast-legal/terms | https://liquid-me.github.io/skycast-legal/de/terms |

These are the URLs to enter into App Store Connect.

## Structure

```
skycast-legal/
├── _config.yml          Jekyll / GitHub Pages config
├── index.md             Landing page (links to all four documents)
├── privacy.md           Privacy Policy (English, primary)
├── terms.md             Terms of Service (English, primary)
└── de/
    ├── privacy.md       Privacy Policy (German)
    └── terms.md         Terms of Service (German)
```

## Maintenance

When you update a legal document:

1. Edit the relevant `.md` file
2. Update the `Last updated` date at the top
3. Commit + push — GitHub Pages rebuilds within ~1 minute
4. No need to re-submit Skycast to Apple — the URLs are unchanged

When you ship a material change (new permissions, new data flows, new
features that touch user data), update **all four** language variants
and notify users via the in-app changelog.

## Setup (one-time)

If you are seeing this README for the first time and the GitHub Pages
URLs above are not live yet:

1. Create the repository on GitHub:
   ```
   gh repo create liquid-me/skycast-legal --public --description "Legal documents for Skycast"
   ```

2. Copy these files into the repo:
   ```
   cd /path/to/skycast-legal
   git init
   git add .
   git commit -m "Initial: Privacy Policy + Terms of Service (EN + DE)"
   git branch -M main
   git remote add origin git@github.com:liquid-me/skycast-legal.git
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - GitHub → repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/ (root)**
   - Click **Save**

4. Wait ~1 minute. Visit https://liquid-me.github.io/skycast-legal/
   to verify.

5. Copy the four URLs above into App Store Connect:
   - App Information → Privacy Policy URL (English)
   - App Information → Localized App Information → German → Privacy Policy URL

## Contact

Issues with these documents themselves: open an issue on this repo.
Anything else about Skycast: open an issue at
https://github.com/liquid-me/SwiftWeather/issues (or whatever the
public-facing repo URL is — adjust as appropriate).
