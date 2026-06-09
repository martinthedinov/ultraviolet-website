# Ultraviolet — website (GitHub Pages)

Static one-page site. No build step — just upload these files.

## Files
- `index.html` — the page (Deep Violet design)
- `assets/ultraviolet-mark.png` — logo / favicon
- `CNAME` — custom domain (tryultraviolet.com, apex)
- `.nojekyll` — serve files as-is (no Jekyll processing)
- `robots.txt`, `sitemap.xml` — basic SEO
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
`index.html` is plain HTML/CSS — edit directly. The Privacy link is a `#` placeholder; point it at a real page when ready.
