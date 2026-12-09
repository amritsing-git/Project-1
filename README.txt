ALYREN FULL REPAIR PACKAGE — 09 DECEMBER 2026

FILES INCLUDED
- index.html
- dashboard.html
- app.js
- styles.css
- store.html
- storefront.js
- storefront.css
- product_photos_storage_setup.sql (reference only)

WHAT THIS UPDATE DOES
1. Keeps the existing ALYREN dashboard/store structure and design.
2. Updates asset cache versions so browsers request the new CSS and JavaScript files.
3. Handles product photo data returned as either JSON arrays or JSON strings.
4. Uses the first valid image_url/image_urls entry and supports up to 3 photos.
5. Shows the existing letter fallback if an image truly fails to load.
6. Uses contain-fit so the full product is visible instead of cropped.
7. Keeps the existing mobile swipe gallery and thumbnails.

HOW TO UPLOAD
1. Open GitHub repository Realistic-alyren.
2. Upload/replace these 7 website files in the repository root:
   index.html, dashboard.html, app.js, styles.css, store.html, storefront.js, storefront.css
3. Do not put them inside a new folder.
4. Commit the changes.
5. Wait for GitHub Pages to publish, then open:
   https://amritsing-git.github.io/Realistic-alyren/store.html?slug=shopwithas

IMPORTANT
- Do NOT run product_photos_storage_setup.sql again if it already ran successfully.
- SQL is included only as a reference.
- Files are syntax-checked locally, but cannot be live-tested against your Supabase project from here.
- If photos still show letters after upload, the next step is to inspect the browser's actual image/network error. Do not change database policies blindly.
- Existing dashboard layout has not intentionally been redesigned.
