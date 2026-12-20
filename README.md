# PA Digital Growth — Website

A responsive, static HTML/CSS/JavaScript website designed around the supplied PA logo and black / electric-blue visual identity.

## Files
- `index.html` — homepage
- `css/style.css` — global styles, responsive layout, colors, typography
- `js/main.js` — mobile navigation and automatic footer year
- `assets/pa-logo.png` — transparent version of the supplied PA logo
- `page-template.html` — starter template for future pages

## Publish on GitHub Pages
1. Download and unzip this folder.
2. Open your GitHub repository.
3. Upload the **contents** of this folder (not an extra nested folder) to the repository's root.
4. Commit the changes.
5. In GitHub, open **Settings → Pages** and confirm the publishing source is your main branch and `/ (root)`.
6. Open your GitHub Pages URL after deployment.

## Add future pages
1. Duplicate `page-template.html` and rename it, for example `about.html` or `services.html`.
2. Keep the shared stylesheet link as `css/style.css` and script link as `js/main.js`.
3. Update the page title, meta description, main content, and navigation links.
4. Copy the same header and footer from `index.html` into the new page so the design stays consistent.
5. Update homepage navigation links to point to the new page when you are ready.

All design tokens are at the top of `css/style.css` under `:root`. Change `--blue` and `--bg` there to update the accent and background site-wide.

## Before publishing
- Confirm that `hello@polasahmed.com` is the correct public contact email.
- Replace any service claims or experience details that do not accurately reflect your current offer.
- The homepage uses the founder's existing background figures (3+ years and 20+ projects); keep them only if you are comfortable publicly substantiating them.
- The growth chart is an illustrative design element, not client performance data.
- Add real case studies and testimonials only when you have permission and verifiable results.
- Add your real social profile URLs when ready.

## Technical notes
- No build tools, frameworks, or package installation required.
- Google Fonts are loaded from Google Fonts; system fallbacks are included.
- The contact CTA opens an email draft using `mailto:`. Connect a form service or backend later if you want website form submissions.
