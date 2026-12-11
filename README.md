# Ultraviolet — website (GitHub Pages)

Static one-page site. No build step — just upload these files.

## Files
- `index.html` — the page (Deep Violet design)
- `assets/ultraviolet-mark.png` — logo (touch icon, structured data, fallback for old browsers)
- `assets/favicon.png` — the small 96 px tab icon
- `assets/ultraviolet-mark.webp` — the same logo, lighter; the page uses it and falls back to the PNG
- `assets/app-icon.png` — the app's App Store icon (192 px), shown in the app card
- `assets/og-image.jpg` — the 1200x630 picture shown when the site is shared; made from `assets/og-image.html`
- `CNAME` — custom domain (tryultraviolet.com, apex)
- `.nojekyll` — serve files as-is (no Jekyll processing)
- `robots.txt`, `sitemap.xml` — basic SEO
- `llms.txt` — a short plain-text summary of Ultraviolet for AI answer engines
- Contact links use jona@tryultraviolet.com

## Publish (web upload, no command line)
1. Create a new **public** repo on GitHub, e.g. `ultraviolet-site`.
2. "Add file → Upload files" → drag the **contents** of this folder (index.html, assets/, CNAME, etc.) into the repo root. Commit.
3. Repo **Settings → Pages**: Source = "Deploy from a branch", Branch = `main`, Folder = `/ (root)`. Save.
4. Wait ~1 min → live at `https://<username>.github.io/ultraviolet-site/`.
5. Settings → Pages → **Custom domain** = `tryultraviolet.com`. Save. Tick **Enforce HTTPS** after DNS resolves.

## GoDaddy DNS — serve BOTH apex and www
In GoDaddy → your domain → DNS → Manage records.

Apex (`tryultraviolet.com`) — add these four **A** records on name `@`:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
www → add one **CNAME** record:
```
Type: CNAME   Name: www   Value: <username>.github.io
```
GitHub serves the apex and auto-redirects www → apex (because the CNAME file holds the apex).
Delete any GoDaddy "Forwarding" / parked-domain records on @ or www first, or they override the above.

DNS takes 10 min–24 h. GitHub then auto-issues the HTTPS certificate.

## Editing later
`index.html` is plain HTML/CSS: edit directly.

- **Get the app** buttons go to the App Store page of Ultraviolet: Glucose Coach
  (`https://apps.apple.com/app/id6812762320`). The same id is in the `apple-itunes-app` tag in the
  head, which shows Safari's app banner on iPhone.
- **Privacy, Terms and Support** link to the pages the app itself uses, on
  `demo-dashboard.tryultraviolet.com`.
- **FAQ**: the questions are written twice, once in the visible FAQ section and once in the
  `application/ld+json` block in the head (structured data that search and answer engines read).
  Keep the two word for word the same.
- **When the copy changes**: update `dateModified` in the `ld+json` block, `<lastmod>` in
  `sitemap.xml`, and `llms.txt` if a fact in it changed (price, sensors, platforms).
- **Share picture**: edit `assets/og-image.html`, open it in a browser window sized 1200x630 and
  save a screenshot over `assets/og-image.jpg` (keep it under 300 KB so chat apps show it).
