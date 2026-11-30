# JMO Senpai blog

Hugo site. Every push to `main` rebuilds and publishes it (`.github/workflows/hugo.yml`).

- New article: `content/articles/<slug>.md`, front matter `draft: true` until publish day.
- Images: `static/images/<episode>/` (from the episode's `exports/` folder).
- Local preview: `hugo server -D`, then open http://localhost:1313/jmosenpai.github.io/
