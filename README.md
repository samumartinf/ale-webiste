# alejandramones.com

A static site: one HTML file, two images, no build step.

## Before publishing
1. Show it to Alejandra and get her sign-off on the copy and photo.
2. Email and LinkedIn are already filled in.

## Option A: GitHub Pages (simplest, free, HTTPS included)
1. Create a repo (e.g. `alejandramones.com`) and push these files to `main`. Keep the `CNAME` file.
2. Repo → Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
3. At your domain registrar, add DNS records:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<your-github-username>.github.io`
4. Back in Settings → Pages, tick "Enforce HTTPS" once the certificate is issued.

## Option B: your Hetzner server with Caddy (automatic HTTPS)
1. Copy the files to `/var/www/alejandramones.com/`.
2. Add to your Caddyfile, then `sudo systemctl reload caddy`:
   ```
   alejandramones.com, www.alejandramones.com {
       root * /var/www/alejandramones.com
       file_server
       encode gzip
   }
   ```
3. Point `A` records for `@` and `www` at the server's IP.

The `CNAME` file is only needed for GitHub Pages; it's harmless on Hetzner.

## Search and discovery
- `index.html` includes schema.org Person/ProfilePage data (JSON-LD), Open Graph and Twitter cards.
- `robots.txt` and `sitemap.xml` let search engines crawl the site; `llms.txt` gives AI assistants a plain summary.
- After it's live: add the site in Google Search Console (verify with a DNS TXT record), submit `sitemap.xml`, and add https://alejandramones.com to her LinkedIn profile's Contact info / Website so the two link to each other.
- Check the structured data at https://search.google.com/test/rich-results
