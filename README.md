# nibkeep.org

The web site of NibKeep, built with [Zola](https://www.getzola.org/) and published on GitHub Pages at <https://nibkeep.org>.

## Building

With Zola 0.23.6, the version the workflow pins:

```sh
zola serve    # serves the site at http://127.0.0.1:1111 and rebuilds it on every change
zola build    # writes the site into public/
```

Every push to `main` builds the site and publishes it (`.github/workflows/pages.yml`), at the address Pages serves it at. A pull request builds it without publishing.

## What is where

- `templates/`: the pages' HTML. `base.html` holds the header and footer, `index.html` the home page, `page.html` a page written in Markdown in `content/`, and `404.html` the page for an address that does not exist.
- `static/site.css`: the site's styles, in the style of NibKeep's apps. It writes no colour, size or font of its own: every value is a custom property of `static/tokens.css`.
- `static/tokens.css`, `static/fonts/`, `static/logo*.svg`, `static/favicon*`, `static/social.png` and `templates/partials/icon-*.html`: written by `tool/build_assets.py` from the style's tokens, its fonts (IBM Plex Sans and Mono, under the SIL Open Font License), its icons (Material Symbols Rounded) and the logo. They are committed, so the site builds without the script's sources; run it again after the style or the logo changes.
