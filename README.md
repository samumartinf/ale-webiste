# alejandramones.com

Alejandra Mones' personal site: one HTML file, two images, no build step.

## How it is published

- **Source of truth:** GitHub repo [`samumartinf/ale-website`](https://github.com/samumartinf/ale-website), branch `main`.
- **Serving:** the domain's DNS runs on Cloudflare (nameservers `gabriella` / `ricardo`), and `alejandramones.com` is served from this repo by Cloudflare.
- **To publish:** commit and `git push origin main`. That's it — no build command, no output directory, no artifact to upload.
- **Verify:** `curl -s https://alejandramones.com | diff - index.html` should print nothing.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — markup, CSS, copy, structured data |
| `alejandra-mones.jpg` | Portrait used on the page |
| `og-image.jpg` | Social sharing card (used by Open Graph / Twitter) |
| `robots.txt`, `sitemap.xml` | Crawler directives and the single-URL sitemap |
| `llms.txt` | Plain-text summary for AI assistants |
| `CNAME` | Legacy GitHub Pages artefact — unused here (see notes) |

## Editing

- All copy, styles and markup live in `index.html`. No templating, no dependencies, nothing to install.
- If you change the headline, bio or role, keep these in sync in `<head>`: `<title>`, `<meta name="description">`, the Open Graph / Twitter tags, and the schema.org `Person` JSON-LD.
- Replacing the portrait or social card? Keep the filenames, or update every reference — the OG image is absolute-URL'd for scrapers.

## Notes and gotchas

- **This repo uses git's SHA-256 object format.** The GitHub repo was created SHA-256, so a SHA-1 repo cannot push to it; git fails with `the receiving end does not support this repository's hash algorithm`. The working clone here already matches. If a clone is ever rebuilt from scratch, initialise it with `git init --object-format=sha256`.
- **`CNAME` is not used by Cloudflare.** It exists because the original plan was GitHub Pages, and it is served as a plain file at `/CNAME`. Leave GitHub Pages **disabled** while Cloudflare serves the domain — two hosts claiming the same custom domain is how you get certificate and DNS conflicts.
- **Don't serve this from `Downloads`.** The repo lives in `~/src/alejandramones.com`.

## Search and discovery

- `index.html` includes schema.org `Person` / `ProfilePage` data (JSON-LD), Open Graph and Twitter cards.
- `robots.txt` and `sitemap.xml` let search engines crawl the site; `llms.txt` gives AI assistants a plain summary.
- Once live: add the domain in Google Search Console (verify with a DNS TXT record on Cloudflare), submit `sitemap.xml`, and put `https://alejandramones.com` in her LinkedIn website field so the two link to each other.
- Check the structured data at <https://search.google.com/test/rich-results>.
