# Personal page — ualibek.github.io

Single-page academic homepage, plain HTML/CSS, no build step.

## Files

- `index.html` — page content (edit this to update text, links, entries)
- `style.css` — styling (light/dark follows the visitor's system theme)
- `assets/profile.jpg` — web-optimized photo (rotated upright, resized from the original `profile.jpg`)
- `assets/cv.pdf` — copy of `main.pdf`, linked from the page
- `main.pdf`, `profile.jpg` — source files, not referenced by the site

## Deploy to GitHub Pages

1. Create a **public** repository named exactly `ualibek.github.io` on GitHub.
2. From this folder:

   ```sh
   git init
   git add index.html style.css assets README.md
   git commit -m "Personal page"
   git branch -M main
   git remote add origin https://github.com/ualibek/ualibek.github.io.git
   git push -u origin main
   ```

3. The site goes live at **https://ualibek.github.io** within a minute or two
   (Settings → Pages should show "Deploy from a branch: main" automatically for a
   repo with this name).

## Updating the CV

Replace `assets/cv.pdf` with the new PDF and push — the "CV" link on the page
always points there.
