# plutoniumcloud-arcade — public privacy-policy site

Static, script-free site for the Plutonium Cloud Arcade developer name. Its job is to satisfy
the Google Play requirement for a publicly reachable HTTPS privacy policy URL (also pasted into
the AdMob/UMP GDPR message and the Data safety form).

Nothing here is connected to the homelab. It is plain HTML/CSS: no JavaScript, no cookies, no
analytics, no forms, no external assets, no server-side code, no build step.

## Files

| File | Purpose |
|---|---|
| `index.html` | Small landing page: the three games + link to the policy |
| `privacy-policy.html` | The policy Google reads. Canonical copy lives in `../shared/play/privacy-policy.html`; keep them identical |
| `privacy-policy.md` | Editable source copy of the same policy |
| `404.html` | Static not-found page |
| `robots.txt` | Allow all crawlers |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `_headers` | Security headers — honoured by Cloudflare Pages / Netlify, ignored by GitHub Pages |

Deployment URL candidates:

- `https://arcade.plutoniumcloud.com/privacy-policy.html` (custom domain, recommended for Play)
- `https://desktopalien420-spec.github.io/plutoniumcloud-arcade/privacy-policy.html` (GitHub Pages default URL)

## Live deployment

- Repo: `desktopalien420-spec/plutoniumcloud-arcade` (public, GitHub Pages, HTTPS enforced)
- Policy URL (verified 200, no login, 18 Dec 2026):
  `https://desktopalien420-spec.github.io/plutoniumcloud-arcade/privacy-policy.html`
- Landing page: `https://desktopalien420-spec.github.io/plutoniumcloud-arcade/`

## Hosting choice

Recommended: **GitHub Pages** — free, HTTPS managed, CDN-backed, nothing to patch, and no DNS record
or port ever points at the homelab.

A tiny VPS would work but is worse here: monthly cost, an OS and web server to patch, a TLS
certificate to renew, and an always-on public IP. For one static HTML file it adds attack surface
for no benefit. If a VPS is ever preferred, it must be a separate provider and must not reach the
homelab network over VPN or shared credentials — it only needs the two HTML files.

## Deploy to GitHub Pages

```bash
cd /home/adrian/android-apps/arcade-site
git init -b main
git add -A && git commit -m "Plutonium Cloud Arcade privacy policy site"
gh repo create desktopalien420-spec/plutoniumcloud-arcade --public --source=. --push
gh api --method POST repos/desktopalien420-spec/plutoniumcloud-arcade/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
gh api --method PUT repos/desktopalien420-spec/plutoniumcloud-arcade/pages \
  -F https_enforced=true
```

Then confirm the Pages URL answers 200 over HTTPS with no redirect to login:

```bash
curl -sI https://desktopalien420-spec.github.io/plutoniumcloud-arcade/privacy-policy.html
```

## Custom domain (arcade.plutoniumcloud.com)

`plutoniumcloud.com` DNS is on Cloudflare (`ethan.ns.cloudflare.com`, `sunny.ns.cloudflare.com`).

1. Cloudflare DNS → add record: type `CNAME`, name `arcade`, target `desktopalien420-spec.github.io`,
   Proxy status **DNS only** (grey cloud) so GitHub can issue its own TLS certificate.
2. GitHub repo → Settings → Pages → Custom domain: `arcade.plutoniumcloud.com` (also writes a `CNAME`
   file into the repo) → wait for the certificate → tick *Enforce HTTPS*.

The `arcade` record resolves to GitHub's CDN. No traffic for it reaches the homelab, and none of the
homelab's records or tunnels need to change.

## Updating the policy

1. Edit `../shared/play/privacy-policy.md` and the matching HTML, bump the "Last updated" date.
2. `cp ../shared/play/privacy-policy.html ./privacy-policy.html` (and the `.md`).
3. Commit and push; GitHub Pages redeploys in under a minute.

## Local check

```bash
python3 -m http.server 8087 --bind 127.0.0.1 --directory /home/adrian/android-apps/arcade-site
curl -sI http://127.0.0.1:8087/privacy-policy.html
```
