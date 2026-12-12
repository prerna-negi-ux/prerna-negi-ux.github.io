# Prerna Negi portfolio

Static single-page portfolio, ready for GitHub Pages.

## Structure

```
index.html            the whole portfolio
assets/videos/*.mp4   demo videos used in the case studies
.nojekyll             tells GitHub Pages to serve files as they are
```

## Publish on GitHub Pages

1. Create a repository (for a root URL use `<username>.github.io`).
2. Upload everything in this folder to the repository root, including the hidden `.nojekyll` file.
3. Go to Settings > Pages, choose "Deploy from a branch", select `main` and `/ (root)`, and save.
4. The site goes live at `https://<username>.github.io/` (or `/<repo-name>/` for a normal repository).

Keep `index.html` and the `assets/` folder together. Fonts load from Google Fonts, so a connection is needed to view them.
