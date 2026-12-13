# Framelet website

Static HTML and CSS, no build step, no framework, no external requests. Chinese pages are at the
root, English pages in `en/`:

| Page | Chinese | English |
| --- | --- | --- |
| Landing | `index.html` | `en/index.html` |
| Privacy policy | `privacy.html` | `en/privacy.html` |
| URL automation | `automation.html` | `en/automation.html` |
| Changelog | `changelog.html` | `en/changelog.html` |

Shared files: `style.css` (colors and type from `design/D3/tokens.json`, light/dark via
`prefers-color-scheme`), `config.js` (links), `assets/` (app icon and product images rendered by
`Framelet --render-fixtures`). Every link between pages is relative, so the site works both at a
domain root and under `https://robeshell.github.io/framelet-releases/`.

## Preview locally

```sh
python3 -m http.server -d site 8000
# open http://localhost:8000/ and http://localhost:8000/en/
```

## Links

All download, release, appcast and support values live in **`site/config.js`** (published from
`robeshell/framelet-releases`; move them together if the site moves to an organization or domain):

| Key | Value | Used for |
| --- | --- | --- |
| `REPO_URL` | `https://github.com/robeshell/framelet-releases` | Footer GitHub link |
| `RELEASES_URL` | `…/releases/latest` | "All releases"; no-JS fallback for download buttons |
| `DMG_URL` | `…/releases/latest/download/Framelet.dmg` | "Download DMG" — every release attaches an asset named exactly `Framelet.dmg` |
| `APPCAST_URL` | `https://robeshell.github.io/framelet-releases/appcast.xml` | Shown on the privacy page; equals the app's `SUFeedURL` |
| `SUPPORT_URL` | `…/issues` | Privacy and support contact |
| `RELEASED` | `false` | Until the first notarized DMG: download buttons read 即将发布 / Coming soon, release links hidden |

Each link in the HTML has a `data-link` or `data-text` attribute naming a key, and `config.js`
rewrites it on load; the HTML carries the same values as its defaults, so links work with
JavaScript off. Publishing: copy `site/` (plus `appcast.xml`) to the root of the public repository's
`main` branch; GitHub Pages serves it from there.

## GitHub Pages

The classic "Deploy from a branch" source only serves a branch's `/` or `/docs` folder, so `site/`
can't be selected directly. Two options:

**Recommended — GitHub Actions.** In the repository settings set Pages › Source to "GitHub Actions"
and add `.github/workflows/pages.yml`:

```yaml
name: Pages
on:
  push:
    branches: [main]
    paths: [site/**]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site
      - id: deployment
        uses: actions/deploy-pages@v4
```

The site is published exactly as it is in `site/` on `main`; no generated files are committed.

**Alternative — a `gh-pages` branch.** Copy the contents of `site/` to the root of a `gh-pages`
branch (for example `git subtree push --prefix site origin gh-pages`) and choose that branch and `/`
in Pages settings. This works without Actions but has to be repeated after every change.

`site/.nojekyll` turns off Jekyll processing in either case. Enable "Enforce HTTPS" in Pages
settings. If you add a custom domain, add a `CNAME` file in `site/`.

## Rules for editing

- No external hosts: no CDN, web fonts, analytics or embeds. Each page has a Content Security Policy
  (`default-src 'self'`) that blocks them anyway. The only absolute URLs are the GitHub placeholders.
- Keep both languages in step and the links relative.
- Text colors must stay ≥ 4.5:1 (`tokens.json` contrast table). Signal orange is never used for text.
- The privacy page must describe what the shipping build actually does; update its date when it changes.
