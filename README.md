# Masadir — Website

A multi-page marketing website for **Masadir Industries Trading Est.** (Dammam, KSA) — structural steel, carbon & stainless steel, galvanized/coated products, and pipe fittings.

Pure HTML / CSS / JavaScript. No build step, no dependencies, no server required.

## View it
Open **`index.html`** in any modern browser. All pages link to each other.

To publish: upload the whole folder to any static host (your existing hosting, Netlify, GitHub Pages, Cloudflare Pages, an S3 bucket, etc.).

## Pages
| File | Page |
|---|---|
| `index.html` | Home — hero, stats, product overview, why-choose, industries, process, clients |
| `about.html` | Company overview, vision/mission/values, commitments |
| `products.html` | The 5 product lines + full specifications table + pipe fittings |
| `industries.html` | Sectors served, supply-chain process, applications |
| `quality.html` | Quality approach + registration/compliance credentials |
| `contact.html` | Contact details, enquiry form, location |

## Design
- **Direction:** "Engineered Precision" — navy-dominant, teal + gold accents, a steel **H/I-beam** glyph as the recurring motif (in section eyebrows and stat markers), faint blueprint-grid overlays in dark sections, and monospaced labels for the mill-standard/technical details.
- **Brand colors** (from your deck): navy `#10243E`, teal `#058C9C`, gold `#E5B83D`, plus supporting grays.
- **Type:** Archivo (display) + Hanken Grotesk (body) + IBM Plex Mono (technical labels) + Noto Kufi Arabic (Arabic), loaded from Google Fonts. The deck's own font is Corbel; these are close, freely-hostable web equivalents.
- English-primary with Arabic accents on headings and key lines. Fully responsive (desktop / tablet / mobile) with a slide-down mobile menu, keyboard focus states, and reduced-motion support.

## Things to review / edit before going live
These are real values pulled from your documents, plus a few sensible defaults you may want to adjust:

1. **Logo** — the header/footer logo is a crisp inline **SVG recreation** of your "M" mark (so it stays sharp at any size). If you have the official vector logo, you can swap it in. The embedded logo from the deck was low-resolution.
2. **Business hours** — set to *Sunday–Thursday, 8:00 AM – 5:00 PM (AST)* as a placeholder on `contact.html`. Change to your actual hours.
3. **Contact form** — currently a front-end demo: it shows a thank-you message but does **not** send email yet. To receive submissions, connect it to a form service (Formspree, Web3Forms, Basin) or your own endpoint — it's one attribute/handler change in `contact.html` / `js/main.js`.
4. **Location** — the contact page links to Google Maps for "Marina Centre, Dammam." If you'd prefer an embedded interactive map, that can be added. Note your records show more than one registered address (head office vs. National Address in An Nasriyah) — the published office is used site-wide.
5. **Certificates** — the Quality page presents your credentials as **text** (CR 2050073558, Asharqia Chamber 140636, Nitaqat Green 33%, etc.) rather than the scanned images, since several scans had lapsed renewal dates. Renew, then add images if you want them shown.
6. **Client logos** — the "Proud Vendor of" names (Aramco, SABIC, Ma'aden, …) are shown as text. Displaying official logos may need permission.
7. **Photography** — section images are from your deck (stock-style). Replacing them with your own yard/warehouse/stock photos will make the site unmistakably yours. Drop replacements into `assets/img/` using the same filenames.
8. **Display name** — uses "Masadir Industries Trading Est." (your entity is a مؤسسة / establishment). Change globally if you prefer "Corp."

## Structure
```
masadir-website/
├── index.html  about.html  products.html
├── industries.html  quality.html  contact.html
├── css/styles.css      ← all styling (design tokens at the top)
├── js/main.js          ← nav, scroll reveals, counters, form
└── assets/img/         ← images (swap-friendly, same filenames)
```
