# Envoûter — Enchanted Extraits

Mock online store for Envoûter extrait de parfum, founded by Sam & Cheska.

This is a static website (HTML, CSS and JavaScript only), so it runs on GitHub Pages with no build step.

## Files
- `index.html` — the whole store (shop, collections, About, FAQs, Contact, mock checkout)
- `data.js` — the 98 perfumes (name, collection, notes, description)
- `bottle.png`, `logo_gold.png` — bottle photo and gold logo
- `notes/` — ingredient collage for each perfume (00.jpg to 97.jpg, in the same order as `data.js`)

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `envouter`).
2. Upload everything in this folder to the repository's main branch.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/envouter/`.

## Custom domain (envouter.com)
Once you own envouter.com, add it under **Settings → Pages → Custom domain**, then point the domain's DNS to GitHub Pages as GitHub's instructions describe.

Mock storefront: no real orders or payments are taken.
