# Portfolio

A one-page portfolio in English and Swedish. Everything is in `index.html`: no build step, no dependencies.

## Edit

- **Texts (both languages):** the `translations` list near the bottom of `index.html`. Change the same key under `en` and `sv`.
- **Skill dropdowns:** clicking a skill opens a dropdown with your longer text, images and links. The text is in keys `s1.more` to `s9.more` in `translations`; images and links go in that skill's `<div class="shots">` and `<div class="links">` (see the `EDIT` note above the skill list).
- **References:** keys `r1`, `r2`, `r3` in `translations` (quote, name, title). No contact details are shown; the page says they are available on request.
- **Name, email, social links:** search for `EDIT:` in `index.html`.
- **Colours and fonts:** the `:root` block at the top of the `<style>` section.
- **Projects:** copy an `<article class="project">` block, and add its texts to `translations`. Put images in an `images/` folder.

## Publish on GitHub Pages

1. Create a repository on GitHub and upload `index.html` (and `images/` if you have one).
2. In the repository: **Settings → Pages → Source: Deploy from a branch**, choose `main` and `/ (root)`.
3. The site goes live at `https://<username>.github.io/<repository>/`.

## Use your own domain

1. In **Settings → Pages → Custom domain**, enter your domain (for example `www.yourname.se`). GitHub adds a `CNAME` file to the repository.
2. At your domain registrar, add DNS records:
   - `www` → **CNAME** → `<username>.github.io`
   - Root domain (`yourname.se`) → four **A** records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. When DNS has updated (can take up to a day), tick **Enforce HTTPS**.
