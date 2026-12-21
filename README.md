# ritmo-website

Static site for https://ritmo-data.com, deployed by Netlify from the `main` branch (no build step; publish directory is the repo root).

| Page | Purpose |
|---|---|
| `index.html` | Landing page |
| `eula.html`, `privacy.html`, `refund-policy.html` | Legal |
| `thanks.html` | Post-purchase page — Paddle hosted checkouts redirect here |
| `404.html` | Not-found page (Netlify serves it automatically) |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Search engine and AI crawler files. Update `lastmod` in the sitemap when a page changes |

## Screenshots

Each screenshot in `images/` has a full-size `.jpg` source plus `-1200.webp` and `-2400.webp` versions, which are what the page loads. After replacing a screenshot, regenerate the WebP files (1200 and 2400 px wide, quality 80). `og-image.jpg` (1200×630) is the preview shown when the site is shared on social media or forums.

## Analytics

Cookieless [Umami](https://umami.is) analytics. Set `umami` in the CONFIG block at the bottom of `index.html` to the Umami website ID; leave it empty to switch analytics off. Download and trial buttons send events (`download-windows`, `cta-free-trial`, `cta-annual`, `cta-monthly`, `release-notes`).

## Short links

`ritmo-data.com/download` jumps to the download section (set in `netlify.toml`).
