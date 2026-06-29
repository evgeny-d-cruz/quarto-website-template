# Quarto Website Template

This is a template to publish a Quarto Website through GitHub Pages.
However, you can also use to publish a Quarto Book.

The contents of this repository are published using a
[GitHub Action](https://github.com/evgeny-d-cruz/gh-workflows/blob/main/.github/workflows/quarto-conda-publish.yml).

This template uses `conda` to manage Python dependencies.

## Notes

* You must initialize the Quarto project yourself (Website, Book, etc.).
* `_quarto.yml`
    * Change `output-dir:` to `docs` so that the automated GitHub Action publishes to GitHub Pages properly.
    * Change `site-url:` to `https://\[your-github-username\].github.io/\[repository-name\]`.
* `environment.yml`
    * Make sure that the `name:` is set to `env` for the GitHub Action to work properly.
    * Edit `dependencies:` according to your needs. Some sample packages are included.