# origin-trace-site

The website of [origin-trace](https://github.com/Vdtry-06/origin-trace): one static page, no build step.

- `index.html`: the home page. It reads the newest releases from the GitHub API (cached for ten minutes) for the download links, the release list and the quickstart.
- `docs.html`: the documentation. Each page is a Markdown file of the origin-trace repository, read from `raw.githubusercontent.com` at the latest release (or at `main`, with `?v=main`) and rendered in the browser with marked and DOMPurify; Mermaid diagrams load mermaid. The sidebar is the list `NAV` in the script: add a page there when the repository gets a new doc.
- `site.css`: what both pages share.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Publishing

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`. The site is then at `https://vdtry-06.github.io/origin-trace-site/`.

## Editing

Keep the text in line with the origin-trace README: the site says only what the released code does. Link to the docs in the origin-trace repository instead of copying them here, and do not quote numbers (performance, benchmark) that are not re-measured at the release they describe.
