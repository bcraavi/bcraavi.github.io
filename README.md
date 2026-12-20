# bcraavi One-Page Site

Static, zero-dependency one-page site showcasing open source builds by `@Bcraavi`.

## Preview Locally
Open `index.html` directly in your browser, or run:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

## Before Deploying
Update the `href` on the **Mac Fan Control** card in `index.html` with the exact GitHub repo URL.

## Free Deploy Options

### Option 1: GitHub Pages (simplest, $0 forever)
1. Create a public repo named `bcraavi.github.io` on GitHub.
2. Push this folder to `main`:
   ```bash
   git init
   git add .
   git commit -m "Initial one-page portfolio"
   git branch -M main
   git remote add origin https://github.com/bcraavi/bcraavi.github.io.git
   git push -u origin main
   ```
3. In GitHub repo **Settings → Pages**, set source to **Deploy from branch → `main` → `/ (root)`**.
4. Live at `https://bcraavi.github.io` in ~1 minute.

### Option 2: Cloudflare Pages ($0 forever)
1. Push this folder to any GitHub repo.
2. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
3. Leave build command empty and output directory as `.` — deploys automatically on every push.
