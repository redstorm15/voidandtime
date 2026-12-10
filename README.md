# voidandtime.com

Static site for *The Breach of Void and Time* by Nick Foster. Plain HTML/CSS with no build step, hosted on GitHub Pages.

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

## Turn on the newsletter signup

Create a free list (Buttondown, Kit or MailerLite). In `index.html`, find `<form class="sign" id="signup"`:

- set `action` to the list's embed form URL (for Buttondown: `https://buttondown.com/api/emails/embed-subscribe/YOUR-NAME`)
- delete the `data-pending` attribute

Until you do this, the form shows "Signups open soon."

## Before launch

- Check the author bio, which is a draft.
- Change the Status and Release fields in "The Book" section when you have a date.
- Optional: add a short excerpt, retailer links, and a real author photo.
