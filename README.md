# Jianxing Du — Academic Homepage

Static academic homepage ready for **GitHub Pages**.

## Files
- `index.html` — Main page (About, Research Interests, Publications, Preprints, Talks, Research Projects, Teaching, Awards)
- `style.css` — Responsive academic styling
- `files/Jianxing_Du_CV.pdf` — Latest English CV (December 2026)
- `.nojekyll` — Disables Jekyll processing for fast static serving

## Deploy to GitHub Pages (3 Steps)
1. Create a public repository on GitHub named `<your-github-username>.github.io` (for example `jianxingdu.github.io`).
2. Run in Terminal inside this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial academic homepage"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. In GitHub repo **Settings → Pages**, ensure **Source** is set to `Deploy from a branch` (`main` / `/ (root)`). Your site will be live within 1–2 minutes at `https://<your-github-username>.github.io/`.

## Updating Later
- Edit `index.html`, or replace `files/Jianxing_Du_CV.pdf` with a newer CV, then `git add . && git commit -m "Update homepage" && git push`.
