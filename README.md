# NAMA Hub — static preview (GitHub Pages)

Live site: **https://ahmedsameh99.github.io/nama-hub/**

Arabic (primary, RTL): https://ahmedsameh99.github.io/nama-hub/ar/
English: https://ahmedsameh99.github.io/nama-hub/en/

This repository publishes the **built static export** of the NAMA Hub site. The source project lives separately (Next.js 16 App Router, TypeScript, Tailwind 4) and is not committed here.

## What runs here

- `site.zip` — the Next.js static export (`output: 'export'`, `basePath: /nama-hub`, `trailingSlash: true`).
- `.github/workflows/pages.yml` — unzips the archive and deploys it to GitHub Pages on every push to `main` (or manually from the Actions tab).
- `index.html` (inside the archive) — redirects the project root to `/ar/`.

## How to update the site

1. In the source project, set the production URL and build the export:
   ```bash
   STATIC_EXPORT=1 NEXT_PUBLIC_SITE_URL=https://ahmedsameh99.github.io/nama-hub npx next build
   ```
2. Zip the contents of `out/` (not the folder itself) into `site.zip`.
3. Replace `site.zip` in this repository and commit (`build: update static export`).
4. The `pages` workflow redeploys automatically; the live URL updates in about a minute.

## Differences from the production (Vercel) build

- The quote form cannot POST to a server here. It validates in the browser and produces a copyable request summary instead; it never shows a fake success state. Connect it to a real endpoint before using it as a lead channel.
- `/` is an HTML redirect to `/ar/` (a static host has no 308 redirect).
- Custom security headers (CSP, HSTS) are not applied by GitHub Pages; they are configured in the Next.js app for the real deployment.
- Business data (CR, VAT, WhatsApp, prices) is still pending and shows as `[بانتظار البيانات]` on the pages.

## Notes

- No secrets, tokens or `.env` files are stored in this repository.
- Generated Open Graph cards live in the source project under `public/og/` and are included in the export.
