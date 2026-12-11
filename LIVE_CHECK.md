# Live site check: tryultraviolet.com

- Checked: 2026-12-11, about 11:19 UTC (the `date` response header says `Fri, 11 Dec 2026 11:18:51 GMT`).
- Compared against: `main` at commit `5171b11d20b0869f5307e4a24a0cec9b34ee8b22` ("Add files via upload").
- Method: `curl` through the session's HTTPS proxy, with TLS verification on. Downloads were saved in a temp folder outside the repo.

## 1. Home page `https://tryultraviolet.com/`

Command: `curl -sS -D headers.txt -o live_index.html https://tryultraviolet.com/` returned status **200**, 16688 bytes.

All response headers (the proxy's `HTTP/1.1 200 Connection Established` line came first):

```
HTTP/2 200
server: GitHub.com
content-type: text/html; charset=utf-8
last-modified: Tue, 09 Jun 2026 19:06:09 GMT
access-control-allow-origin: *
etag: "6a286421-4130"
expires: Fri, 11 Dec 2026 08:14:22 GMT
cache-control: max-age=600
x-proxy-cache: MISS
x-github-request-id: 7334:115AE9:5B5F70:6494DD:6B1BAE83
x-github-edge-region: iad
accept-ranges: bytes
age: 0
date: Fri, 11 Dec 2026 11:18:51 GMT
via: 1.1 varnish
x-served-by: cache-chi-kigq8000048-CHI
x-cache: HIT
x-cache-hits: 0
x-timer: S1796987931.147964,VS0,VE38
vary: Accept-Encoding
x-fastly-request-id: 4e05ecfcc35e21518bca243af68e28cd3aa89044
content-length: 16688
```

SHA-256 comparison:

```
$ sha256sum live_index.html
d39be8a3c287ed31b034022c0d77f74ee3460e69c3face788bf9aff32272531e  live_index.html
$ git show main:index.html | sha256sum
d39be8a3c287ed31b034022c0d77f74ee3460e69c3face788bf9aff32272531e  -
```

**The two files are byte-for-byte identical**, so there is no diff to show.

## 2. Other files

| Path | Live status | Live sha256 | `main` sha256 | Same? |
|---|---|---|---|---|
| /robots.txt | 200 | 372b90b59e8a75303f5f4b68354e596cc2fdadf0d342e5a18a898f0d8dbb0c13 | 372b90b59e8a75303f5f4b68354e596cc2fdadf0d342e5a18a898f0d8dbb0c13 | yes |
| /sitemap.xml | 200 | bc0f80aa7d156dc5baccd1a8e33d7904bee0d8c5313f889f602d344ae08c3119 | bc0f80aa7d156dc5baccd1a8e33d7904bee0d8c5313f889f602d344ae08c3119 | yes |
| /assets/ultraviolet-mark.png | 200 | 82b6d8758f4b5dd6e8618e9daa86f07820480c66166dbbb7efb7cc677672a4a4 | 82b6d8758f4b5dd6e8618e9daa86f07820480c66166dbbb7efb7cc677672a4a4 | yes |
| /README.md | 200 | 6e988d4b495264bb93721c2cf41546df976f425d0b9d7f80c34c1a18c00e70f0 | 6e988d4b495264bb93721c2cf41546df976f425d0b9d7f80c34c1a18c00e70f0 | yes |
| /llms.txt | 404 | – | (not in `main`) | – |
| /CNAME | 404 | – | (in `main`, but GitHub Pages does not serve it) | – |
| /assets/og-image.jpg | 404 | – | (not in `main`) | – |

So today the site publishes exactly the files in `main`: `index.html`, `robots.txt`, `sitemap.xml`, `README.md` and `assets/ultraviolet-mark.png`. `llms.txt` and `og-image.jpg` are not published, and neither file is in `main`.

## 3. `https://www.tryultraviolet.com/`

```
HTTP/2 301
server: GitHub.com
location: https://tryultraviolet.com/
x-github-request-id: 6ED0:FAF5A:74809A:83C11B:6B1BDC1C
via: 1.1 varnish
x-served-by: cache-chi-kigq8000068-CHI
x-cache: MISS
```

Yes, `www` redirects (301) to the apex domain.

## 4. Live page text

Case-insensitive counts in `live_index.html`:

| Phrase | Count |
|---|---|
| waitlist | 0 |
| waiting list | 0 |
| Request access | 5 |
| Get the app | 0 |
| App Store | 0 |

The live page also has no link to `apps.apple.com` and none to `demo-dashboard.tryultraviolet.com`.

- `<title>`: `Ultraviolet — Make metabolic health predictable`
- Meta description: `Ultraviolet turns fragmented wearable, lab and clinical data into continuous, explainable forecasts — so longevity clinics can act before problems start.`

## 5. App Store `id6812762320`

Command: `curl -sSL -D app_headers.txt -o app.html -w '%{url_effective}' "https://apps.apple.com/app/id6812762320"`

- Redirect chain: `301` to `https://apps.apple.com/us/app/ultraviolet-glucose-coach/id6812762320`, which returned `200`.
- Final status: **200**.
- Final URL: `https://apps.apple.com/us/app/ultraviolet-glucose-coach/id6812762320`
- `<title>`: `Ultraviolet: Glucose Coach App - App Store` (the title starts with an invisible U+200E left-to-right mark).
- This is a normal app product page. It is not a region chooser or an error page.

From the JSON-LD (`SoftwareApplication`) and the page itself:

| Field | Value |
|---|---|
| App name | Ultraviolet: Glucose Coach |
| Subtitle (in the page header) | Understand & forecast glucose |
| Description, first 200 characters | "See how a meal could affect your glucose before your first bite. Whether you're building healthier habits or managing glucose day to day, Ultraviolet brings six tools together in one app. No other glu" |
| operatingSystem | Requires iOS 16.4 or later. Compatible with iPhone, iPad, and iPod touch. |
| Offers / price | Offer, price 0, priceCurrency USD (free) |
| Category | HealthApplication |
| aggregateRating | Not in the JSON-LD. The page says "This app hasn't received enough ratings or reviews to display an overview." |
| Seller / author | Ultraviolet Technologies Ltd |
| Version | Version 1.0.3, dated 2026-12-01 |
| Bundle ID (from page data) | com.tryultraviolet.app |
| Languages | English and Italian |

Regional URLs:

| URL | Status | Final URL | Title |
|---|---|---|---|
| https://apps.apple.com/gb/app/id6812762320 | 200 | https://apps.apple.com/gb/app/ultraviolet-glucose-coach/id6812762320 | Ultraviolet: Glucose Coach App - App Store |
| https://apps.apple.com/us/app/id6812762320 | 200 | https://apps.apple.com/us/app/ultraviolet-glucose-coach/id6812762320 | Ultraviolet: Glucose Coach App - App Store |

## 6. demo-dashboard.tryultraviolet.com

All four requests failed in the same way. The proxy opened the tunnel (`HTTP/1.1 200 Connection Established`), then the connection was reset during the TLS handshake, before any HTTP response arrived:

```
* CONNECT tunnel established, response 200
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* Recv failure: Connection reset by peer
curl: (35) Recv failure: Connection reset by peer
```

| URL | Status | Content-type | Title | Other checks |
|---|---|---|---|---|
| /privacy | no response (curl exit 35, connection reset) | – | – | effective date: could not check |
| /terms | no response (curl exit 35, connection reset) | – | – | – |
| /support | no response (curl exit 35, connection reset; tried 3 times) | – | – | "hello@tryultraviolet.com" and "Subscriptions": could not check |
| / | no response (curl exit 35, connection reset) | – | – | – |

The failure was recorded as is, and no other route was tried. From here it is not possible to tell whether the reset came from the session's egress proxy or from the dashboard's server.

## Verdict

(a) **Yes.** The live `https://tryultraviolet.com/` is byte-for-byte identical to `main:index.html`; both SHA-256 hashes are `d39be8a3…72531e`. `robots.txt`, `sitemap.xml`, `README.md` and `assets/ultraviolet-mark.png` also match `main` exactly. The live page has no app or App Store wording: it uses "Request access" 5 times, with 0 matches for "Get the app", "App Store" and "waitlist".

(b) **Yes.** The headers show GitHub Pages: `server: GitHub.com`, an `x-github-request-id`, `x-github-edge-region: iad`, and GitHub's Fastly/Varnish front (`via: 1.1 varnish`, `x-served-by: cache-chi-…`, `x-fastly-request-id`). `/CNAME` returns 404 even though it is in `main`, which is how GitHub Pages treats that file. `www` redirects with a 301 to the apex. The `last-modified` header for the home page is Tue, 09 Jun 2026 19:06:09 GMT.

(c) **Yes.** `https://apps.apple.com/app/id6812762320` works: it redirects with a 301 to the US product page, which returns 200, and the `/gb/` and `/us/` URLs also return 200. The app's public name is **"Ultraviolet: Glucose Coach"** and its subtitle is "Understand & forecast glucose". It is free, listed under Health, sold by Ultraviolet Technologies Ltd, needs iOS 16.4 or later, is at version 1.0.3 (2026-12-01), and does not have enough ratings yet to show a score.

(d) **Could not check.** All requests to `demo-dashboard.tryultraviolet.com` (/privacy, /terms, /support and /) were reset during the TLS handshake (curl error 35), so this check gives no evidence either way on whether those pages work.
