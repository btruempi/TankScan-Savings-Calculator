[README.md](https://github.com/user-attachments/files/26915195/README.md)
# TankScan Savings Calculator

A self-contained, single-file web calculator that estimates the savings TankScan delivers vs. manual tank-monitoring workflows. Pure HTML/CSS/JS — no build step, no dependencies (other than Google Fonts loaded over HTTPS), no backend.

## Live link

Once GitHub Pages is enabled (instructions below), the calculator will be reachable at:

```
https://<your-github-username>.github.io/<repo-name>/
```

Anyone with the link can use it.

## What's in this folder

- `index.html` — the calculator (this is what GitHub Pages serves by default)
- `.nojekyll` — tells GitHub Pages to skip Jekyll processing and serve files as-is (safe default for static HTML)
- `README.md` — this file

## Deploy to GitHub Pages

### Option A — via the GitHub web UI (no command line)

1. Go to https://github.com/new and create a new repository. Any name works (e.g. `tankscan-savings-calculator`). Set it to **Public** if you want anyone with the link to be able to open the page; **Private** repos require a paid plan to publish Pages.
2. On the new repo page, click **uploading an existing file** (or **Add file → Upload files**).
3. Drag in all three files from this folder: `index.html`, `.nojekyll`, and `README.md`. Click **Commit changes**.
4. Open **Settings → Pages** (left sidebar).
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
6. Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
7. Wait ~30–60 seconds, then refresh the Pages settings screen. You'll see a green banner with your live URL: `https://<username>.github.io/<repo-name>/`.

### Option B — via the command line

From inside this folder:

```bash
git init
git add .
git commit -m "Initial commit: TankScan savings calculator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then follow steps 4–7 from Option A to enable Pages.

## Updating the calculator later

Edit `index.html` (or replace it with a newer version), commit, and push. GitHub Pages typically redeploys within a minute.

## Custom domain (optional)

If you want to serve this at, say, `calculator.tankscan.com` instead of `*.github.io`:

1. Add a `CNAME` file to the repo root containing just your domain name (e.g. `calculator.tankscan.com`).
2. In your DNS provider, add a CNAME record pointing that subdomain to `<your-username>.github.io`.
3. In **Settings → Pages**, enter the custom domain and tick **Enforce HTTPS** once the certificate provisions.

## Notes

- The page loads Google Fonts from `fonts.googleapis.com` over HTTPS. No other external assets.
- All calculation logic runs client-side in the visitor's browser. No data is sent anywhere.
- Tested as a static page — works on any static host (GitHub Pages, Netlify, Cloudflare Pages, S3, etc.).
