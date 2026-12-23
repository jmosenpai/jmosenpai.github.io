# JMO Senpai blog

Hugo site. Every push to `main` rebuilds and publishes it (`.github/workflows/hugo.yml`).

- New article: `content/articles/<slug>.md`, front matter `draft: true` until publish day.
- Images: `static/images/<episode>/` (from the episode's `exports/` folder).
- Card image: the article's `image:` is always the episode's local `thumb-A.jpg`, copied to `static/images/<episode>/` with `thumb-A.webp` and `thumb-A-800.webp`.
- Local preview: `hugo server -D`, then open http://localhost:1313/
- Blogger mirror: stopped 2026-12-16; AdSense goes on this site instead. The `blogger/` files are kept for reference only.
