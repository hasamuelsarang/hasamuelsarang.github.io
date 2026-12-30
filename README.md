# Samuel Ha's portfolio

The source for my personal website: https://hasamuelsarang.github.io/

It is one HTML page with a folder of photos. There is no build step, framework, or package to install.

## Files

- `index.html` holds the content, styles, and scripts.
- `404.html` is the page shown for addresses that don't exist.
- `photos/` holds every photo on the site.
- `Samuel-Ha-Resume.pdf` is the resume that visitors can open.
- `social-card.png`, `favicon.svg`, and `apple-touch-icon.png` are the link preview and icons.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Updating the site

All content lives in the `window.SITE` block in `index.html`: introduction, experience, projects, travel places, playlist, skills, certifications, and the sample reconciliation. Each job has a `status` of `incoming`, `current`, or `completed`, and changing it updates every place the job appears.

The page title, search description, and link preview text are in the `<head>`, above that block. They need separate edits when the headline changes.

To add a photo, put the file in `photos/` and use its relative path, such as `photos/travel-5.png`. Paths are case-sensitive once the site is online, so match the filename exactly.

Open `index.html` in a browser to preview your changes. Check all four tabs on a wide window and a narrow one before publishing.

## Publishing

GitHub Pages publishes the root of the `main` branch. Every push to `main` updates the live site, usually within a couple of minutes:

```
git add -A
git commit -m "Describe the change"
git push
```
