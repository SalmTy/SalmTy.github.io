# SalTyDB site

The project's one-page website: static HTML, no build step. Nested in the SalTyDB checkout at
`site/` (ignored by the main repository).

* `index.html`: the page. Its figures are copied from the main README; update them together.
* `assets/`: logo, favicons and the social preview, copied from `docs/assets/` in the main
  repository.
* `.github/workflows/pages.yml`: publishes the repository root to GitHub Pages on every push to
  main. Enable it under Settings → Pages → Source → GitHub Actions.

When the GitHub repository is created, set `og:url` and `og:image` in `index.html` to its Pages
address.
