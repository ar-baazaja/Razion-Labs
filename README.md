# Razion Labs — website

A single, self-contained page: `index.html` holds all styles, scripts, fonts and images, so there is nothing to install or build.

## Deploy (Vercel)

Vercel serves `index.html` as a static site. `vercel.json` sets the framework to "Other", so no build step runs. Every push to `main` redeploys.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

The previous Next.js version of the site is in the git history (commit `cbeb5a8`).
