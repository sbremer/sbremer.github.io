# sbremer.github.io

Personal showcase site, built with [Jekyll](https://jekyllrb.com/) on GitHub Pages.

## Editing

- `index.md`: home page
- `about.md`: about page
- `_projects/*.md`: one file per project. Copy an existing one, then set
  `title`, `date` and `summary` in the header.
- `mini-sites/`: standalone HTML pages, published as-is. Link to them from a
  project page with `{{ "/mini-sites/<file>.html" | relative_url }}`.

Push to `main` and GitHub Pages rebuilds the site automatically.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
