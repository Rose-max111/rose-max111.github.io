# Yiming Lu — personal academic website

A responsive English academic homepage in a grayscale palette. Plain HTML and CSS; no build step or dependencies.

## Preview

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit http://127.0.0.1:8000.

## GitHub Pages

Repository: `Rose-max111/rose-max111.github.io`.

Homepage: https://rose-max111.github.io/.

Publish this folder's contents at the repository root. In repository Settings → Pages, choose **Deploy from a branch**, branch **main**, folder **/(root)**. The `.nojekyll` file allows the static files to be served directly.

GitHub's guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Editing

- `index.html`: biography, research, publication entries, education, experience, and links.
- `styles.css`: typography, grayscale palette, responsive layout, and print styles.
- `assets/Yiming-Lu-CV.pdf`: downloadable CV; replace this file to update it.
- `assets/favicon.svg`: grayscale initials icon.
- `assets/portrait.jpg`: profile photo; the displayed crop is controlled by `.portrait img` in `styles.css`.

No analytics, external fonts, or JavaScript are required.
