# Apna Foam — Website

Single-page website for **Apna Foam** (foam & furniture), ADA Colony, Naini, Prayagraj.

- WhatsApp: 096969 12359
- No build step, no dependencies — just `index.html`.

## Publishing (GitHub Pages)
1. Push this repo to GitHub.
2. Repo → **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
3. Site goes live at `https://<username>.github.io/<repo>/`.

## To update products / photos / reviews
Edit `index.html`:
- **Products**: change the `COLLECTIONS` array in the script (near the bottom). Set `img:"photo.jpg"` and drop the image in this folder to show real photos.
- **Gallery**: replace the `.gitem` placeholders with `<div class="gitem"><img src="photo.jpg" alt=""></div>`.
- **Reviews / hours / stats**: search for the text and replace.
