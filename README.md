# willfreire.com

Personal site for Will Freire. Plain HTML/CSS, no build step, hosted on Cloudflare
(Workers static assets). Everything the browser gets lives in `public/`.

```
public/
  index.html          the page (its styling is inline; the "yawn" animation is in there)
  styles.css          styling for 404.html
  img/, vid/          game, site and video screenshots and short muted loops
  museum/             the 3D museum wall, copied from Sanokei/portfolio, served at /museum
  404.html            not-found page
  will-freire.jpg     hero photo (900×900)
  bellboy-busters.webp  "Just released" card art
  og.png              1200×630 link-preview card
  apple-touch-icon.png, favicon.svg
  _headers            security + cache headers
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

The contact links are `william@sanokei.com` and `william.freire@sanokei.com` (in `index.html`, under
"Elsewhere"). Both forward through Cloudflare Email Routing on the sanokei.com zone.

## Editing content

Everything is in `public/index.html`:

- **Hero** — the eyebrow line, the name, and the one-line thesis.
- **About** — three short paragraphs.
- **Currently** — roles and projects, one `<li>` each.
- **Just released** — the featured card (currently Bellboy Busters).
- **Selected work** — a short list; the "See all" link goes to the full portfolio wall at
  portfolio-nnf.pages.dev (mirror: sanokei.github.io/portfolio). sanokei.com is the Sanokei company site now.
- **Elsewhere** — contact and social links.

`public/og.png` is the link-preview card (photo, stripes and name). If you change the hero, regenerate it at
1200×630.
