# forge.lanternbyte.com

Static site for Forge workout links. Hosted on GitHub Pages.

- `/.well-known/assetlinks.json` lets Android verify that https://forge.lanternbyte.com/w/... links open the Forge app directly.
- `404.html` (same as index.html) catches every /w/... path and offers an "Open in Forge" button if the app didn't open.

Setup: push this folder as the root of a GitHub repo, enable Pages (branch main, folder /), set custom domain
forge.lanternbyte.com, and add a DNS record: CNAME `forge` -> `<github-username>.github.io`.
