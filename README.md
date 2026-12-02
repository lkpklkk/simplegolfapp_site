# simplegolfapps.co

The website for Simple Golf Apps: RangeBuddy and SimpleTracer on one domain. It replaces the two
GitHub Pages sites ([RangeBuddy-site](https://github.com/lkpklkk/RangeBuddy-site),
[LiveTracer-site](https://github.com/lkpklkk/LiveTracer-site)). Plain HTML and CSS with no build
step: `public/` is the site.

## Pages

| Path | What it is |
|---|---|
| `/` | Home: both apps, which one is for me, the shared promises, questions, the maker |
| `/rangebuddy/`, `/simpletracer/` | Each app's page: what it does, its own recording, Get |
| `/<app>/support/` | App Store Connect support URL: getting started, questions with pictures, contact |
| `/<app>/privacy/` | App Store Connect privacy policy URL |
| `/<app>/get/` | Where links and the QR code on shared videos lead; shows "Coming soon" until `TARGET` is set |
| `/404.html` | Any missing path |
| `/robots.txt`, `/sitemap.xml`, `/llms.txt` | For search engines and AI assistants; add new pages to the sitemap |

A new app gets a folder with the same four pages, a card on the home page, a column in every
footer, its rows in `sitemap.xml` and `llms.txt`, and its entries in the home page's structured data.

## Where things come from

- **Support questions** are written from each app's `Support/faq.json` in the GolfApps repo by
  `Tools/Support/render_site_faq.py`, between the `faq:begin` and `faq:end` markers, with the
  pictures in `support/faq/`. Edit the FAQ file there, never the generated part here:

  ```bash
  ../GolfApps/Tools/Support/render_site_faq.py
  ```

- **App pages** were written once from the App Store descriptions; keep them matching the store.
- **Recordings** (`assets/img/*.mp4` and their posters) are captured from the apps: RangeBuddy's is
  onboarding page 1's swing count recorded in the simulator, one 3.8 s loop; SimpleTracer's is the
  L155 take-replay screen recording (29 Nov), 9.4–19.0 s, cropped to 4:5.
- **Share image** (`assets/img/share.jpg`, 1200×630) is the home headline beside the two posters.
- **Logos and icons** (`assets/brand/`, `assets/img/*-icon.svg`) are copies of the apps' assets.
  Copy them again if the apps change; never edit or redraw them here.
- **Fonts**: Merriweather 400 and 700 (SIL OFL) and Evolventa Bold, subset to Latin with
  `pyftsubset` (GPL; `Evolventa-About.txt`). Served from this site, so pages make no third-party
  requests.
- **Look**: `assets/css/site.css`. Studio neutrals from SimpleTracer's brand (Paper, Broadcast),
  each app's own action colour on its pages, the shared motion tokens, light and dark, Increase
  Contrast and Reduce Motion. Rules are in GolfApps' `docs/architecture/brand.md`.
- **Structured data**: the home page and each app page carry JSON-LD. The home page's questions
  appear twice, visible and in JSON-LD; change both together.

## Preview locally

```bash
python3 -m http.server 8780 --directory public
```

Then open `http://localhost:8780/`. Root-relative links (`/assets/...`) need a server, not a file.

## Hosting: Cloudflare

`wrangler.jsonc` serves `public/` with Workers static assets (no Worker script): missing paths get
`404.html` with a 404 status, and `/rangebuddy` redirects to `/rangebuddy/`. `public/_redirects` and
`public/_headers` hold path redirects and response headers.

Deploy, once the domain's nameservers point at Cloudflare:

```bash
npx wrangler deploy
```

or connect this repo in the Cloudflare dashboard (Workers & Pages › Create › Import a repository)
so every push to `main` deploys. In the dashboard, also add a Redirect Rule for
`www.simplegolfapps.co/*` to `https://simplegolfapps.co/${1}` (301), with a proxied `www` DNS record.

## Launch checklist

1. DNS is live on Cloudflare; deploy; open every page on the domain.
2. Retire the old sites. Neither app has shipped, so no QR code or link in the wild points at them;
   a page on each that forwards to its new home is a courtesy for anyone with a bookmark:

   | Old | New |
   |---|---|
   | `RangeBuddy-site/` | `/` |
   | `RangeBuddy-site/support/`, `privacy/`, `get/` | `/rangebuddy/support/`, `privacy/`, `get/` |
   | `RangeBuddy-site/livetracer/`, `livetracer/privacy/` | `/simpletracer/support/`, `privacy/` |
   | `LiveTracer-site/` | `/simpletracer/` |
   | `LiveTracer-site/support/`, `privacy/`, `get/` | `/simpletracer/support/`, `privacy/`, `get/` |

   Then drop the old pages from `render_site_faq.py`'s `PAGES`.
3. In GolfApps, change each app's `ApplicationConfiguration` (`privacyURL`, `shareURL`, the share
   badge's `link`, which becomes the QR code) to the new URLs, e.g.
   `https://simplegolfapps.co/simpletracer/get/?ct=badge`, and the support and privacy URLs in App
   Store Connect.
4. Add the domain to Google Search Console and Bing Webmaster Tools and submit `sitemap.xml`.
5. At each app's launch: set `TARGET` in its `get/index.html` (or add a `_redirects` line), and add
   its App Store link to the structured data.
