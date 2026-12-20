# JMO Senpai blog

Hugo site. Every push to `main` rebuilds and publishes it (`.github/workflows/hugo.yml`).

- New article: `content/articles/<slug>.md`, front matter `draft: true` until publish day.
- Images: `static/images/<episode>/` (from the episode's `exports/` folder).
- Card image: the article's `image:` is always the episode's local `thumb-A.jpg`, copied to `static/images/<episode>/` with `thumb-A.webp` and `thumb-A-800.webp`.
- Local preview: `hugo server -D`, then open http://localhost:1313/
- Blogger mirror: https://jmosenpai.blogspot.com/ (setup checklist: JMO-SENPAI `04_PRODUCTION_SYSTEM/PLATFORM_SETUP.md` §7).
- Blogger look: Blogger's built-in **Essential** theme plus `blogger/essential-custom.css` (Look D; paste in Theme → Customize → Advanced → Add CSS). `blogger/jmo-senpai-theme.xml` is a full custom theme that Blogger saved but rendered with no posts (2026-12-15); kept for a later try, not in use.
- Blogger copy: every article also builds `/articles/<slug>/blogger.html` (not linked, `noindex`). Open it on the live site after publish, copy title, labels, search description and body into a new Blogger post (HTML view). Images and links point back to this site, and the post opens and closes with a link to the original.
