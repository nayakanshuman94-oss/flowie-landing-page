# Flowie website

Static site for Flowie, a habit tracker for Android: landing page, Privacy Policy, Terms of Use and Legal notice.
No build step, no cookies, no analytics, no third-party requests. Hosted on Netlify.

## Branches
- **`main`**: the pre-launch site with the email waitlist. This is the version to deploy now.
- **`live`**: the post-launch site with the Google Play button, Play Store stats and user reviews. Publish it once Flowie is on Google Play (see below).

## Files
- `index.html`: landing page (all CSS and JS inline).
- `privacy.html`, `terms.html`, `legal-notice.html`: legal pages; the app links to these exact file names.
- `thanks.html`: shown after a waitlist sign-up when JavaScript is off.
- `404.html`: Netlify serves it for unknown URLs.
- `style.css`: shared style for the legal pages, thanks and 404.
- `_headers`: Netlify security headers and caching for `/assets/*`.
- `robots.txt`, `favicon.png`, `apple-touch-icon.png`, `assets/` (fonts, art, screenshots, share-card image, og-image).

## Light and dark
The site follows the visitor's system setting. The switch in the top-right corner overrides it and is remembered (localStorage key `flowie-theme`) across all pages.

## Publishing the `live` branch
1. Fill the stats from Play Console: downloads, average rating, number of reviews, number of countries (yellow `[...]` in the stats strip, under the Google Play button and in the Reviews summary).
2. Reviews: paste six real reviews from Google Play, word for word, with the reviewer's first name and month. Never write or edit reviews yourself. Each card has a hint for the topic to pick. Set the rating-breakdown bar widths (`style="width:82%"` …) from Play Console.
3. Replace the drawn Play button (two places) with Google's official "Get it on Google Play" badge image from https://play.google.com/intl/en_us/badges/.
4. Deploy this branch instead of `main`.

## Placeholders to fill before going public
Yellow-highlighted `[...]` text: name / business name, postal address, contact email, phone, effective dates, retention periods, site address, and the email tool (Brevo) in Privacy Policy section 4.

## Deploying (Netlify, drag and drop)
1. Netlify → Deploys → drag this folder (without `.git`) onto the drop zone. Each deploy costs 15 of the free plan's 300 monthly credits.
2. The waitlist needs Forms → Enable form detection once, then one more deploy.

## Page weight
The landing page loads about 165 KB in 11 requests. Keep new images as WebP under about 30 KB each.
