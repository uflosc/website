# uflosc – website

One static page for **uflosc**: no build step, no framework, no external resources, no cookies, no tracking.
A [falkOSS](https://falkoss.org) project.

| Path | What |
|---|---|
| `index.html`, `style.css`, `404.html` | the page (English) |
| `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest`, `social.png` | head icons – **generated** by `brand/generate.py` in `uflosc/uflosc` (`brand/web/`), copied here |
| `assets/` | lockup and mark (from `brand/svg/`) |

Imprint and privacy policy are falkoss.org's – same operator, one place to keep them current.

Preview locally:

```sh
python3 -m http.server 8110
```

## Publishing

GitHub Pages via `.github/workflows/pages.yml` on every push to `main`. One-time setup: Repo → Settings → Pages →
Source: **GitHub Actions**.

Custom domain: **uflosc.org** (`canonical`, `og:url`, `og:image` in `index.html` and `Canonical:` in
`.well-known/security.txt` name it); `404.html` uses root paths. uflosc.com, .eu and .de redirect here.
**OPEN:** **Enforce HTTPS**, once GitHub has issued the certificate.

## Licence

The site's code is **AGPL-3.0-or-later** (`LICENSE`); the brand's artwork (favicons, icons, `assets/`) is copied from
`uflosc/brand` under CC BY-ND 4.0, and the brand itself (name, logo, marks) is not covered by any licence.
