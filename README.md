# voidandtime.com

Static site for *The Breach of Void and Time* by Nick R. Foster. Plain HTML/CSS with no build step, hosted on GitHub Pages.

## Files

- `index.html`: the whole site (nav, hero, the book, the world, the author, news, footer)
- `404.html`: the custom not-found page
- `img/`: cover art, social share image (`og.jpg`), favicons
- `CNAME`: tells GitHub Pages to serve the site at voidandtime.com
- `robots.txt`, `sitemap.xml`: for search engines

## Deploy

1. Create a public repo (for example `voidandtime`) and push these files to `main`.
2. In the repo, open **Settings → Pages**, then choose **Deploy from a branch**, `main`, `/ (root)`.
3. Under **Custom domain**, enter `voidandtime.com` and save.
4. At your domain registrar, add these DNS records:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www`: `YOUR-GITHUB-USERNAME.github.io`
5. Once DNS resolves, check **Enforce HTTPS**.

## Newsletter signup

The form in `index.html` posts emails to the `subscribers` table in Supabase (project `olgqpmbuxiihswlmjdpf`), using the public publishable key. Row-level security allows insert only, so visitors can't read the list. Duplicate emails are ignored, and a hidden honeypot field catches bots.

To see or export the list, open Supabase → Table Editor → `subscribers` → Export to CSV.

## Before launch

- Check the author bio, which is a draft.
- Change the Status and Release fields in "The Book" section when you have a date.
- Optional: add a short excerpt, retailer links, and a real author photo.
