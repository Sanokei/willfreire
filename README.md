# willfreire.com

Personal site for Will Freire. Plain HTML/CSS, no build step, hosted on Cloudflare
(Workers static assets). Everything the browser gets lives in `public/`.

```
public/
  index.html      the page
  styles.css      all styling (the "yawn" animation is in here)
  404.html        not-found page
  favicon.svg
  _headers        security + cache headers
  _redirects      www → apex
wrangler.jsonc    Cloudflare config (assets dir, custom domains)
```

## Deploy

### Option A — connect the GitHub repo (recommended, auto-deploys on push)

1. Cloudflare dashboard → **Workers & Pages → Create → Import a repository**.
2. Pick `Sanokei/willfreire`. Build command: *(leave empty)*. Deploy command: `npx wrangler deploy`.
3. After the first deploy, open the Worker → **Settings → Domains & Routes → Add → Custom domain**
   and add `willfreire.com` and `www.willfreire.com`. Because the zone is already on Cloudflare,
   DNS and TLS are handled for you.

### Option B — from this machine

```bash
npm install
npx wrangler login
npx wrangler deploy
```

`wrangler.jsonc` already declares both custom domains, so the first `deploy` attaches them.

## Local preview

```bash
npx wrangler dev
```

or just open `public/index.html` in a browser — there is no build step.

## Email

The contact link is `hello@willfreire.com`. To make it real for free:
Cloudflare dashboard → the `willfreire.com` zone → **Email → Email Routing** → enable, then add a
custom address `hello@` forwarding to your inbox. Change the address in `index.html` if you'd rather
use something else.

## Editing content

Everything is in `public/index.html`:

- **Hero** — the eyebrow line, the name, and the one-line thesis.
- **About** — three short paragraphs.
- **Now** — what you're currently working on (three items; add/remove `<li>`s).
- **Selected work** — a short list; the "See all" link goes to the full portfolio at sanokei.com.
- **Elsewhere** — contact and social links.

There is a placeholder `og:image` reference (`/og.png`) in the `<head>`. Drop a 1200×630 PNG at
`public/og.png` or delete the two `og:image`/`twitter:card` meta tags.
