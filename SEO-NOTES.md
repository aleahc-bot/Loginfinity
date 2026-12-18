# LOGI Infinity Services website: pages and SEO notes

## Pages (16)
- **Home** `index.html`: the full original home page, with "Learn more" buttons that lead to every page below
- **Services hub** `services.html`, plus a page for each service:
  `ac-repair.html` · `ac-installation.html` · `ac-maintenance.html` · `commercial-hvac.html` · `indoor-air-quality.html` · `duct-cleaning.html` · `smart-thermostats.html`
- **Other pages**: `thermostat.html` (LOGI Smart Wi-Fi Thermostat) · `membership.html` · `financing.html` · `reviews.html` · `about.html` · `service-area.html` · `contact.html`

Each inner page has a breadcrumb trail, a single H1 heading, a description, its own content sections (signs, what's included, how it works, pricing, a customer quote, FAQs, related services) and a call-to-action band.

## SEO built in
- **Titles and descriptions:** every page has its own title (60 characters or less) and description (about 150–160 characters), with local keywords such as "AC repair Cape Coral", "AC installation Fort Myers" and "commercial HVAC Southwest Florida".
- **Headings:** one H1 per page, with headings in order (no skipped levels, no empty headings).
- **Links and sharing tags:** canonical URLs, plus Open Graph and X (Twitter) card tags with a 1200×630 share image.
- **Structured data (JSON-LD):** HVACBusiness on every page, with address, phone, email, license, the 12 cities and 4 counties served, languages and the 5.0 rating from 89 reviews. Inner pages add BreadcrumbList, pages with FAQs add FAQPage, and service pages add Service.
- **Images:** keyword-rich WebP file names, alt text, width and height set, and lazy loading below the fold. The hero image is preloaded.
- **Internal links:** descriptive link text (e.g. "Learn more about AC repair"), related-services blocks, and footer links to every service page.
- **Crawling:** `sitemap.xml` and `robots.txt` are included.
- **Lighthouse (mobile, local test):** SEO 100 and accessibility 100. Performance 95–98.

## Before going live
1. **Domain:** the canonical URLs, sitemap and share image assume **https://logiinfinity.com/** with flat file names (e.g. `/ac-repair.html`). If the site uses different URLs (e.g. `/services/ac-repair`), update `SITE` and the file names in the build script, or set up redirects from the old URLs.
2. **Google Search Console:** submit `sitemap.xml`.
3. **Social profiles:** add the Facebook and TikTok URLs (and Google Maps listing) to the footer links and to `sameAs` in the structured data.
4. **Contact form:** connect it to the office email or CRM. It currently only shows a thank-you message.
5. **Pricing:** service-call prices ($148 / $198 / $248, free replacement estimate) come from the brief. Update them if they change.
6. **Content review:** have the LOGI team review the new page wording. It uses only facts LOGI provided plus general HVAC advice, and customer quotes are copied word for word from Google reviews.

## Fonts
- Font: Plus Jakarta Sans (400 / 500 / 600), self-hosted in fonts/ with its open-font licence (OFL.txt). No other fonts load.
- Font: Plus Jakarta Sans (400 / 500 / 600), self-hosted in fonts/ with its open-font licence (OFL.txt). No other fonts load.

## Placeholders waiting on LOGI
- **Financing:** the pre-qualify buttons for Wisetack, GreenSky and Synchrony open the contact form until each partner's link is added (`FINANCING` in `pages_content.py`).
- **Dealer:** "Authorized Bryant dealer" needs confirming (spelling, sole-dealer area and tracking number).
- **Photo gallery:** it uses the current real photos and will be swapped for job photos from Google Drive.
- **Still to add:** the NCI logo, the NATE logo, the robot mascot, the membership tiers, the chatbot code and the reviews widget.

## Latest update
- Credentials: Sole Bryant dealer (highlighted), NATE and NCI logos, former mechanical inspector.
- Membership page: interactive plan picker (monthly / yearly toggle, all four plans on one screen) plus a full comparison table.
- Financing page: perks, Wisetack / GreenSky / Synchrony lender cards, "What we decide, and what we do not" disclosure.
- Lender buttons still go to the contact form until the real pre-qualify links are supplied.
- Robot mascot used on the thermostat screen and in the call/text sections.

## Spanish version and Our Work page
- Every page has a Spanish copy in /es/ (for example /es/ac-repair.html), with an EN | ES switch in the header.
- Each page lists its other-language version with hreflang tags (en, es, x-default) and the sitemap includes both languages.
- Spanish titles, descriptions, image text, structured data and the interactive parts (symptom hints, explorer, map, membership picker, thermostat) are translated.
- Google reviews stay word for word in English, with a note in Spanish that they are shown in their original language.
- New page: work.html (Our work), in the menu. Photos and captions live in the JOBS list in build_site.py; add a photo there and the hero wall, counts, filters and gallery update automatically. New captions need a Spanish line in i18n/es_extra.tsv.
- Translations were written for this site and should be proofread by a native Spanish speaker on the LOGI team before launch.
