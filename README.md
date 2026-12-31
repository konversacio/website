# konversacio – website

One static page for **konversacio**: no build step, no framework, no external resources, no cookies, no tracking.
A [falkOSS](https://falkoss.org) project.

| Path | What |
|---|---|
| `index.html`, `style.css`, `404.html` | the page (English) |
| `favicon.*`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest`, `social.png` | head icons – copied from `web/` in `konversacio/brand`, which generates them |
| `assets/` | lockup and mark (from `svg/` in `konversacio/brand`) |

Imprint and privacy policy are falkoss.org's – same operator, one place to keep them current.

Preview locally:

```sh
python3 -m http.server 8120
```

## Publishing

GitHub Pages via `.github/workflows/pages.yml` on every push to `main`. One-time setup: Repo → Settings → Pages →
Source: **GitHub Actions**.

**OPEN:** the domain (konversacio.org). Once it points here: set it as custom domain, **Enforce HTTPS**, and add
`canonical`, `og:url` and an absolute `og:image` to `index.html` and `Canonical:` to `.well-known/security.txt`.
`404.html` works in both places: it takes `/website/` as its base on github.io, the root everywhere else.

## Licence

The site's code is **AGPL-3.0-or-later** (`LICENSE`); the brand's artwork (favicons, icons, `assets/`) is copied from
`konversacio/brand` under CC BY-ND 4.0, and the brand itself (name, logo, marks) is not covered by any licence.
