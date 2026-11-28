# forge.lanternbyte.com

Static site for Forge workout links, deployed as a Cloudflare Worker (static assets only, no code).

- `public/.well-known/assetlinks.json` lets Android verify that https://forge.lanternbyte.com/w/... links open the Forge app directly.
- `public/index.html` is served for every other path and offers an "Open in Forge" button if the app didn't open.

Deploy: Cloudflare dashboard → Workers & Pages → Create → Import a repository → this repo. Leave the build command empty;
the deploy command is `npx wrangler deploy`. `wrangler.jsonc` attaches the custom domain forge.lanternbyte.com.
