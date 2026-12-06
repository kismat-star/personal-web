# Deploy Guide — Kismat Patel Portfolio

A single-file static site. No build step, no framework, no dependencies.
`index.html` contains everything (fonts, photo, styles, scripts).

## 1. Upload to GitHub

1. On github.com, click **New repository** → name it (e.g. `portfolio`) → **Create**.
   Keep it Public (needed for the free Vercel flow below).
2. Click **uploading an existing file**, then drag **all three files from this folder**
   (`index.html`, `README.md`, `DEPLOY.md`) into the upload area.
   Important: `index.html` must sit at the **root** of the repo, not inside a subfolder.
3. Click **Commit changes**.

## 2. Deploy on Vercel

1. Go to vercel.com and sign in with your GitHub account.
2. Click **Add New → Project**.
3. Find the repo you just created and click **Import**.
4. Vercel auto-detects it as a static site:
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: *(leave empty)*
5. Click **Deploy**. After ~30 seconds your site is live at
   `https://<repo-name>.vercel.app`.

## Updating the site later

1. Replace `index.html` with a new version (GitHub → open the file → edit → commit,
   or upload again).
2. Vercel redeploys automatically on every commit — nothing else to do.

## Notes

- Do not rename `index.html` — it is the page Vercel and GitHub Pages serve at `/`.
- The file is ~313 KB because fonts and photography are embedded inside it;
  there is nothing else to upload alongside it.
- Custom domain (optional): Vercel → your project → Settings → Domains → Add.
