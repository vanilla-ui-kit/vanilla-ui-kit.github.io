# vanilla-ui-kit.github.io

The org-root GitHub Pages site for **[Vanilla UI Kit](https://github.com/vanilla-ui-kit/components)** —
21 single-file, zero-dependency UI components for vanilla JavaScript.

This repo holds no site content of its own. Its only job is the workflow in
`.github/workflows/pages.yml`, which checks out
[`vanilla-ui-kit/components@main`](https://github.com/vanilla-ui-kit/components)
and publishes it to https://vanilla-ui-kit.github.io/ — on push here, on a
six-hourly schedule, and on manual dispatch. The `components` repo stays the
single source of truth.
