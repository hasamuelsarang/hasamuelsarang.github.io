# Samuel Ha's portfolio

The source for my personal website: https://samuelha06.github.io/

It is one HTML page with a folder of photos. There is no build step, framework, or package to install.

## Files

- `index.html` holds the content, styles, and scripts.
- `photos/` holds every image on the site.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Updating the site

Most text lives in the `window.SITE` block near the top of `index.html`: the introduction, experience, projects, travel places, playlist, skills, and certifications. The browser tab title and search description are in the `<head>`, just above that block.

To add a photo, put the file in `photos/` and use its relative path, such as `photos/travel-5.png`. Paths are case-sensitive once the site is online, so match the filename exactly.

Open `index.html` in a browser to preview your changes. Check all four tabs on a wide window and a narrow one before publishing.

## Publishing

GitHub Pages publishes the root of the `main` branch. Every push to `main` updates the live site, usually within a couple of minutes:

```
git add -A
git commit -m "Describe the change"
git push
```
