# Sparverius Ventures — corporate website

A lightweight, responsive static website for Sparverius Ventures LLC.

## Files

- `index.html` — complete website (HTML and CSS are self-contained)
- `favicon.svg` — simple site icon
- `logo-color.png` — transparent color logo used in the hero
- `logo-mono.png` — transparent monochrome logo used in the footer
- `falcon-color.png` — compact color falcon mark used in the navigation
- `falcon-mono.png` — monochrome falcon mark used in the footer

## Preview locally

Open `index.html` in a browser. No build tools or dependencies are required.

## Deploy with Cloudflare Pages

1. Create a GitHub repository in the Sparverius Ventures organization (for example, `corporate-website`).
2. Add `index.html`, `favicon.svg`, and this README to the repository.
3. In Cloudflare, create a Pages project and connect the GitHub repository.
4. Choose the production branch (typically `main`).
5. For a plain static HTML site, leave the build command blank and set the build output directory to `/` (the repository root).
6. Deploy, then add `www.sparveriusventures.com` as a custom domain in the Pages project.
7. Configure the DNS record Cloudflare requests in Porkbun. Keep your existing Google Workspace email records.
8. Once `www` works, configure Porkbun URL forwarding from `sparveriusventures.com` to `https://www.sparveriusventures.com`.

## Before publishing

Review the copy and contact details. The site currently uses `info@sparveriusventures.com` and describes the company in general terms without listing projects or making claims about operating businesses.
