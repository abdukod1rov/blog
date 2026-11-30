# Blog

Minimal Jekyll blog.

- New post: add `_posts/YYYY-MM-DD-title.md` with `layout: post` and `title:` front matter.
- Settings (name, links, URL): `_config.yml`.
- Local preview: `docker run --rm -p 4000:4000 -v "$PWD":/srv/jekyll jekyll/jekyll:4.2.2 jekyll serve`, then open http://localhost:4000.
- Deploy: every push to `main` runs `.github/workflows/pages.yml`, which builds the site and publishes it to GitHub Pages.
