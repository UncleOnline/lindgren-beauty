# Lindgren Beauty

One-page website for *Lindgren Beauty*, a (fictional) small organic beauty salon in
Vesterbro, Copenhagen. Built as the URL that Tone Tone scans in the launch Story 2 demo —
so the copy carries a deliberate, consistent brand voice: calm, sensory, a little dry,
anti-hustle without being preachy.

## Stack

Plain static site. No framework, no build step.

```
index.html      — the one-pager (incl. JSON-LD: BeautySalon + FAQPage)
styles.css      — all styles (palette + type system)
success.html    — form confirmation page (Netlify form redirect target)
favicon.svg     — linden-leaf mark
images/         — botanical line art + photography (generated on Replicate)
robots.txt      — crawl rules + sitemap reference
sitemap.xml     — single-URL sitemap
netlify.toml    — publish dir + headers
```

## Design

- **Palette** — warm off-white `#FAF7F2`, forest green `#2D4A3E`, terracotta `#C46B47`,
  charcoal text `#2A2A28`. No black.
- **Type** — [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) +
  [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) (body), via Google Fonts.
- **Imagery** — botanical line art (white backgrounds drop out over the cream page with
  `mix-blend-mode: multiply`) plus warm, natural documentary photography of the salon,
  treatments and founder. All optimised to ≤1400px so the page stays light.

## SEO

- Descriptive `<title>`/meta description, canonical URL, Open Graph + Twitter cards, and
  local `geo.*` meta.
- **Structured data** (JSON-LD): `BeautySalon` (address, hours, geo, founder, price range,
  full treatment `OfferCatalog`) and `FAQPage` (eligible for FAQ rich results).
- `robots.txt` + `sitemap.xml`; `success.html` is `noindex`.
- Semantic headings, descriptive `alt` text, and right-sized images for Core Web Vitals.
- Before going live, update the absolute URLs (currently `https://lindgren.beauty/`) if the
  domain changes, and resubmit `sitemap.xml` in Google Search Console.

## Run locally

It's a static file — open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (GitHub → Netlify)

1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import an existing project**, pick the repo.
3. Build command: *(none)* · Publish directory: `.` (already set in `netlify.toml`).
4. Deploy.

### Booking form

The booking form uses **Netlify Forms** (`data-netlify="true"`, form name `booking`).
Submissions appear under **Forms** in the Netlify dashboard; on submit the visitor is sent
to `success.html`. No backend required. To swap to a custom domain (e.g. `lindgren.beauty`),
add it under **Domain management** in Netlify.

## Regenerating the imagery

All imagery was generated on Replicate:

- **Botanical line art** — `black-forest-labs/flux-dev`, prompted for single-line botanical
  sketches in forest-green ink on a plain white background.
- **Photography** (salon, treatments, founder, products) — `google/imagen-4-ultra`, in a warm
  Nordic documentary style.

Drop replacements into `images/` with the same filenames. Keep them right-sized for the web,
e.g. `sips -Z 1400 -s formatOptions 70 photo.jpg`.
