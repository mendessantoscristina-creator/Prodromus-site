# PRODROMUS website

Static, single-page site in English (index.html plus the assets folder).

## Publish on GitHub Pages
1. Create a public repository (for example `prodromus-project`).
2. Upload `index.html` and the whole `assets` folder to the root of the repository.
3. In Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site will be available at `https://<user>.github.io/prodromus-project/`.
5. Optional: add a custom domain in Settings > Pages.

To add news, copy one `<div class="event reveal">` line inside `<section id="news">` and edit the date and text. The first six items are shown; the rest sit inside the "Show earlier news" block.
