# cara-web

Personal academic site for **Cara Ji** — Hugo + [Anatole](https://github.com/lxndrblz/anatole) theme.
Adapted from Arthur Chen's site setup. Currently a **local scaffold** (no deploy wired up yet).

## Local preview

Requires Hugo **extended** edition (≥ 0.128.0). The theme is gitignored, so on a fresh clone:

```bash
git clone https://github.com/lxndrblz/anatole.git themes/anatole
hugo server -D          # http://localhost:1313
```

## Layout

| Path | What |
|------|------|
| `content/_index.md` | Homepage: About / Interests / News / Selected Papers |
| `config.toml` | Site config, nav, social links |
| `static/images/profile.jpg` | Sidebar avatar (**placeholder** — replace) |
| `static/favicons/` | Favicon |
| `assets/css/custom.css` | Avatar aspect-ratio fix |
| `layouts/` | Theme overrides (`_default/rss.xml`, `shortcodes/pdf.html`) |

There are no Projects or Experience sections (omitted by request).

## TODO before going live (search the source for `TODO(Cara)`)

- **config.toml**: set your email (`authorEmail` + the `mailto:` social icon), optional Chinese
  name in `params.title`, and — when deploying — the real `baseURL`. Uncomment GitHub/X icons if wanted.
- **content/_index.md**: replace the placeholder About / Interests / News prose. The four papers
  were pulled from Google Scholar; add one-line descriptions and paper/code links.
- **static/images/profile.jpg**: swap the placeholder for a real photo (any square-ish image;
  `custom.css` crops it to a circle).

## Deploy (when ready)

Anatole builds a static site into `public/` via `hugo`. Host it anywhere that serves static files
(GitHub Pages, Netlify, Cloudflare Pages, etc.). If mirroring Arthur's GitHub Pages workflow, set
`baseURL`, build with `hugo`, and push `public/` to the Pages repo.
