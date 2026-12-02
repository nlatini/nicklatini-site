# nicklatini.com — static portfolio

A plain static rebuild of Nick Latini's photography portfolio, migrated off
Cargo Collective so it can be hosted for free on GitHub Pages. No build step,
no framework — just HTML, CSS, and a little JavaScript.

## What's here

- `index.html` — homepage with the 9-image grid from the original site
- `flora-fauna.html`, `voyeur.html`, `coast.html`, `gunpowder.html`,
  `travels.html`, `disorient.html` — one page per gallery
- `assets/img/` — all 65 photographs plus the site logo and Instagram icon,
  downloaded from the live Cargo site (payload.cargocollective.com)
- `assets/css/style.css`, `assets/js/lightbox.js` — minimal styling and a
  click-to-enlarge lightbox (arrow keys / on-screen arrows to move between
  photos, Esc to close)
- `CNAME` — contains `nicklatini.com`, so GitHub Pages serves the site on
  the custom domain
- `.nojekyll` — tells GitHub Pages to serve files exactly as they are

Galleries and images match the live site as of 30 November 2026. The only
text on the site is what was on the original: the gallery names and the
DISORIENT note, "De-Oriented from Nicholas Latini".

## Deploy to GitHub Pages

### 1. Create the repo

On GitHub, create a new **public** repository. Name it anything you like,
e.g. `nicklatini.com` (if you name it exactly `<your-username>.github.io`
it becomes your user site; any other name works too as a project site).

### 2. Push these files

From this folder:

```bash
git init
git add .
git commit -m "Static rebuild of nicklatini.com portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(If you prefer SSH: `git remote add origin git@github.com:<your-username>/<repo-name>.git`)

### 3. Turn on Pages

Repo → **Settings → Pages** → under "Build and deployment", set Source to
**Deploy from a branch**, Branch **main**, folder **/ (root)** → Save.
GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/`
(or `https://<your-username>.github.io/` for a user site).

### 4. Point GoDaddy DNS at GitHub Pages

In GoDaddy, open the DNS settings for **nicklatini.com** and:

- Add four **A records** for `@` pointing at GitHub Pages' IPs:
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
  `185.199.111.153`
- Add a **CNAME record** for `www` pointing at
  `<your-username>.github.io`
- Remove any old A/CNAME records that pointed the domain at Cargo.

DNS can take up to a few hours to propagate. Once it does, go back to
**Settings → Pages** in the repo and confirm the custom domain shows as
`nicklatini.com` with HTTPS enforced (GitHub provisions the certificate
automatically — give it up to a day).

### 5. Cancel Cargo (optional)

Once the GitHub Pages site is live on nicklatini.com and you've checked it,
cancel the Cargo Collective subscription so the $66/yr renewal stops.
Keep the Cargo account until you've confirmed the new site works — the
original images are all in `assets/img/` now, so nothing is lost either way.

## Updating the site later

To add or swap photos, drop the image file into `assets/img/` and add an
`<img>` line inside the `<div class="grid">` of the relevant page, then
commit and push — GitHub Pages rebuilds automatically within a minute or two.
