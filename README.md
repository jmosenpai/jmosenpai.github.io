# JMO Senpai blog

Hugo site. Every push to `main` rebuilds and publishes it (`.github/workflows/hugo.yml`).

- New article: `content/articles/<slug>.md`, front matter `draft: true` until publish day.
- Images: `static/images/<episode>/` (from the episode's `exports/` folder).
- Local preview: `hugo server -D`, then open http://localhost:1313/
- Blogger mirror: https://jmosenpai.blogspot.com/ (setup checklist: JMO-SENPAI `04_PRODUCTION_SYSTEM/PLATFORM_SETUP.md` §7).
- Blogger theme: `blogger/jmo-senpai-theme.xml` (Look D, same styles, fonts and mark as this site; fonts load from this site). Upload in Blogger: Theme → ⋮ → Backup first, then Restore with this file. Not built into the site.
- Blogger copy: every article also builds `/articles/<slug>/blogger.html` (not linked, `noindex`). Open it on the live site after publish, copy title, labels, search description and body into a new Blogger post (HTML view). Images and links point back to this site, and the post opens and closes with a link to the original.
