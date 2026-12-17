# julianboss.com

Julian's personal site: a working notebook. Plain HTML and CSS, with no build step, no scripts, no tracking and no cookies.

## Files

- `index.html`: the home page (Intro, Now, Notes list, Contact)
- `notes/`: one HTML file per note
- `css/style.css`: the one stylesheet for every page
- `favicon.svg`: the tab icon
- `404.html`: page-not-found (used by GitHub Pages)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Placeholders are in `[square brackets]` and sit in boxes with a dashed outline. Search for `PLACEHOLDER` to find them all.

`references/` (design references) is listed in `.gitignore`, so it is never committed or published.

## Update "Now"

In `index.html`, replace the placeholder in the `Now` section. Remove the `class="placeholder"` box around it, and change the "Updated" date.

## Add a note

1. Copy `notes/note-1.html` to a new file with a short name, e.g. `notes/goodharts-watch.html`.
2. Change the title (in `<title>` and `<h1>`), the description, the date, and the three parts. Remove the `placeholder` boxes.
3. In `index.html`, add a new `<li>` at the top of the Notes list that links to the new file.

## Look at it locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish (later)

Push to a GitHub repository, turn on GitHub Pages for the `main` branch, and point julianboss.com at it.
