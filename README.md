# Ballyclare Health

Commercial website for Ballyclare Practice, separate from the Ballyclare Medical application.

## Local development

Requires Node.js 20 or newer and npm.

```sh
npm install
npm run build
python3 -m http.server 8000
```

Open http://localhost:8000. In another terminal, run `npm run dev` to rebuild CSS when editing HTML or `src/input.css`.

## Deployment

Run `npm ci` once a lockfile has been generated and committed (otherwise `npm install`), then `npm run build`. Serve `index.html` and `assets/site.css` from the same static site root. Generated CSS is intentionally ignored by Git.

## Product preview

The dashboard is illustrative and contains fictional data. Demo bookings, sandbox access, pricing and verified compliance statements are pending. Do not collect patient information through this website.
