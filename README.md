# Heejoon Moon — personal website

Source for <https://phantom0122.github.io>, built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll).

- Content: `_pages/`, `_news/`, `_bibliography/papers.bib`, `_data/` (`cv.yml`, `gallery.yml`, `socials.yml`)
- Local overrides of theme files: `_layouts/about.liquid`, `_layouts/bib.liquid`, `_includes/header.liquid`
- Deploy: pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.

Local preview: `bundle exec jekyll serve` → http://localhost:4000
