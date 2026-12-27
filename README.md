# origin-trace-site

The website of [origin-trace](https://github.com/Vdtry-06/origin-trace): one static page, no build step.

- `index.html`: the page, with its CSS and a small script inline. It loads only the Hanken Grotesk font from Google Fonts.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Publishing

Settings → Pages → Build and deployment → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`. The site is then at `https://vdtry-06.github.io/origin-trace-site/`.

## Editing

Keep the text in line with the origin-trace README: the site says only what the released code does. Link to the docs in the origin-trace repository instead of copying them here, and do not quote numbers (performance, benchmark) that are not re-measured at the release they describe.
