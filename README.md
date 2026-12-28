# julianboss.com

Julian's personal site: a working notebook. Plain HTML and CSS, with no build step, no scripts, no tracking and no cookies.

## Files

- `index.html`: the home page (Intro, Now, Notes list, Contact)
- `notes/`: one HTML file per note
- `css/style.css`: the one stylesheet for every page
- `favicon.svg`: the tab icon
- `404.html`: page-not-found (used by GitHub Pages)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Update "Now"

In `index.html`, edit the paragraphs in the `Now` section and change the "updated" date under them.

## Add a note

1. Copy an existing note in `notes/` to a new file with a short name, e.g. `notes/goodharts-watch.html`.
2. Change the title (in `<title>` and `<h1>`), the description, the date, and the text.
3. In `index.html`, add a new `<li>` at the top of the Notes list that links to the new file.

## Look at it locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish

Every push to `main` is published by GitHub Pages.
