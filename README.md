# 🐸 Merry Christmas, Syrena

Poke the frog. It wiggles, gets queasy, and barfs up a memory.

## Files
- `index.html`: the whole page (frog, animations, sounds)
- `messages.js`: the English and Chinese messages, edit freely
- `pics/`: resized photos the site uses (made by the script below)
- `Photos/`: your full-size originals (kept out of git)

## Adding photos
Drop new pictures (JPG/PNG/HEIC) into `Photos/`, then run:

```bash
./build-photos.sh
```

## Preview locally
Double-click `index.html`, or run `python3 -m http.server` and open http://localhost:8000.

## Put it on GitHub Pages
1. Create a new repo on github.com (for example `merry-christmas`).
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "frog"
   git branch -M main
   git remote add origin https://github.com/<you>/merry-christmas.git
   git push -u origin main
   ```
3. On GitHub, open the repo's **Settings → Pages**, set **Source: Deploy from a branch** with **main / (root)**, and save.
4. After a minute it's live at `https://<you>.github.io/merry-christmas/`.

Free GitHub Pages needs a public repo, so anyone with the link can see the photos.
