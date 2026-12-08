# Personal site

Plain HTML, no build step. Everything is in `index.html`.

## Deploy to GitHub Pages

1. Create a **public** repo named exactly `YOUR-USERNAME.github.io`.
2. Upload `index.html`, `.nojekyll`, and the `assets/` folder (drag and drop on the repo page works, or use git):
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```
3. Repo **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `/ (root)`.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io`.

## Editing

- Search for `EDIT` in `index.html` for the spots that need your details.
- Add a paper or project by copying an existing `<div class="item">` block.
- Put your CV and paper PDFs in `assets/` (e.g. `assets/cv.pdf`).
- Every push to `main` redeploys automatically.

## Custom domain (optional)

Buy a domain, add it under **Settings → Pages → Custom domain**, and point a CNAME DNS record at `YOUR-USERNAME.github.io`.
