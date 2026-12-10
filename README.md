# Cole Peterson – Chinese Tutoring in Taipei

A one-page static website for private Mandarin lessons in Taipei, taught in English. No build step: it is plain HTML, CSS and a few lines of JavaScript.

## Files
- `index.html`: the whole site (styles, scripts and structured data are inline)
- `headshot.jpg`, `classroom.jpg`, `classroom-800.jpg`: photos
- `og-image.jpg`: social-share preview image (1200x630)
- `logo.png`, `logo-nav.png`, `favicon.png`, `apple-touch-icon.png`: logo and icons
- `robots.txt`, `sitemap.xml`: search engine files

## Before launch
Replace `https://www.example.com/` with the real domain in `index.html` (canonical, `og:url`, `og:image`, JSON-LD), `sitemap.xml` and `robots.txt`.

## Deploy (free)
- **Cloudflare Pages:** connect this repo, leave the build command empty and set the output directory to `/`.
- **GitHub Pages:** Settings, then Pages, then deploy from the `main` branch root.

Then add the site to Google Search Console and create a Google Business Profile.
