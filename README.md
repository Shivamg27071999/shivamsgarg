# Shivam S Garg – Portfolio

A single-page portfolio (HTML, CSS, JavaScript only; no build step) with a soft dark theme, animated ML/DL visuals and an offline AI assistant.

## Files
- `index.html` – the whole site
- `assets/profile.jpg`, `assets/about.jpg` – your photos
- `.nojekyll` – tells GitHub Pages to serve files as they are

## Deploy on GitHub Pages
Your portfolio link is `shivamg27071999.github.io`, which is your **user site**. It is served from a repo named exactly `Shivamg27071999.github.io`.

1. Open that repo on GitHub (or create it, public, with that exact name).
2. Back up the current `index.html` if there is one.
3. Upload everything from this folder to the repo root (`index.html`, `assets/`, `.nojekyll`, `README.md`). Drag and drop works: **Add file → Upload files → Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
5. After about a minute the site is live at `https://shivamg27071999.github.io/`.

To publish as a separate project site instead, create any repo (for example `portfolio`) and follow the same steps. The URL becomes `https://shivamg27071999.github.io/portfolio/`.

### With git
```bash
git clone https://github.com/Shivamg27071999/Shivamg27071999.github.io.git
cd Shivamg27071999.github.io
# copy index.html, assets/, .nojekyll, README.md into this folder
git add .
git commit -m "New portfolio site"
git push origin main
```

## Customise
- Colours: edit the variables at the top of the `<style>` block (`--bg`, `--tx`, `--a`, `--b`, `--c`, `--g`).
- Text, projects and articles: edit the matching `<section>` in `index.html`.
- Photos: replace `assets/profile.jpg` (portrait, about 4:5) and `assets/about.jpg` (landscape).
- Assistant answers: edit the `KB` list in the script at the bottom. Each entry is `[/keywords regex/, "answer"]`.
