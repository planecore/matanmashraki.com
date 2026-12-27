# matanmashraki.com

My personal website, available at https://matanmashraki.com.

Plain HTML and CSS in `public/`. No build step, no JavaScript, no dependencies.

## Local development

```bash
npx wrangler dev
```

or any static file server, e.g. `python3 -m http.server -d public 8000`.

## Deployment

Hosted on Cloudflare Workers static assets, configured in `wrangler.jsonc`.

```bash
npx wrangler preview  # preview URL for the current branch
npx wrangler deploy   # production
```

`public/_headers` and `public/_redirects` are applied by Cloudflare. The redirects send
URLs from the previous version of the site (`/portfolio`, `/blog`, `/contact`) to the home page.
