# Hari AI Creation — Static multi-page website

A responsive, dark navy / electric-blue website built with plain HTML, CSS and JavaScript. It uses separate routes for Home, Services, AI Studio, Our Work, Blog, About Us and Contact. It has no build step and no framework dependency.

## Run locally

Open `index.html` in a browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish

### GitHub Pages
1. Create a GitHub repository and upload the contents of this folder (not the parent folder).
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for the published URL shown in Pages settings.

### Cloudflare Pages
1. Create a Pages project and connect the GitHub repository.
2. Framework preset: **None**.
3. Build command: leave empty. Build output directory: `/` (root).
4. Deploy.

### Vercel
1. Import the GitHub repository in Vercel.
2. Framework preset: **Other**. Build command: leave empty. Output directory: `.`
3. Deploy.

## Important editing notes
- Replace the sample artwork in `assets/` with your own final campaign posters if you want the Our Work page to show exact published designs.
- The current Our Work cards are clearly marked as sample concept visuals and link to the official social profiles supplied in your PDF. The PDF contains profile URLs, not individual post URLs. To link a card to a specific post, edit its `href` in `our-work/index.html` and paste that post's direct URL.
- Update page text and SEO metadata in each page's `<title>`, description and content.
- Replace `https://www.hariaicreation.in/` in the home page canonical tag if your final domain is different.
- This is a static website: there is no secure admin dashboard or server-side form processing. The growth visuals are decorative only. For a private admin panel, analytics dashboard or database-backed contact form, connect a backend/CMS separately.

## Included pages
- `/` Home
- `/services/`
- `/ai-studio/`
- `/our-work/`
- `/blog/`
- `/about/`
- `/contact/`
