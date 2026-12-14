# moabconsulting.com

This is the single-page website for Moab Consulting. It is static HTML with no build step, ready for GitHub Pages.

## Files
- `index.html`: the whole site (styles and script are inline)
- `privacy.html`: the privacy notice, linked from the footer
- `fonts/`: the web fonts (Fraunces, Inter, JetBrains Mono), hosted with the site so no requests go to Google. All three use the SIL Open Font License; the license files are in this folder.
- `favicon.svg`: the browser tab icon
- `CNAME`: points GitHub Pages at `moabconsulting.com`
- `BRAND.md`: the brand guide (logo, colors, type, messaging)

## Deploy on GitHub Pages
1. Create a repository (for example `moab-website`) and push these files to the `main` branch, at the repository root.
2. In the repo, go to **Settings → Pages**. Set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. Under **Custom domain**, enter `moabconsulting.com` and save. The `CNAME` file already sets this.
4. At your domain registrar, add these DNS records:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | `<your-github-username>.github.io` |

5. After DNS propagates (minutes to a few hours), turn on **Enforce HTTPS** in Settings → Pages.

Tip: to stop anyone else from claiming your domain on GitHub Pages, verify it under your GitHub account or org settings (**Settings → Pages → Verified domains**).
