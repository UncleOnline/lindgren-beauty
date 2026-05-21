# Lindgren Beauty

One-page website for *Lindgren Beauty*, a (fictional) small organic beauty salon in
Vesterbro, Copenhagen. Built as the URL that Tone Tone scans in the launch Story 2 demo —
so the copy carries a deliberate, consistent brand voice: calm, sensory, a little dry,
anti-hustle without being preachy.

## Stack

Plain static site. No framework, no build step.

```
index.html      — the one-pager
styles.css      — all styles (palette + type system)
success.html    — form confirmation page (Netlify form redirect target)
favicon.svg     — linden-leaf mark
images/         — botanical line illustrations (generated with FLUX on Replicate)
netlify.toml    — publish dir + headers
```

## Design

- **Palette** — warm off-white `#FAF7F2`, forest green `#2D4A3E`, terracotta `#C46B47`,
  charcoal text `#2A2A28`. No black.
- **Type** — [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) +
  [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) (body), via Google Fonts.
- **Imagery** — botanical line illustrations only. No spa stock photos. The white
  backgrounds drop out over the cream page with `mix-blend-mode: multiply`.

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

## Regenerating the botanicals

The line art was generated with `black-forest-labs/flux-dev` on Replicate, prompting for
single-line botanical sketches in forest-green ink on a plain white background. Drop new PNGs
into `images/` with the same filenames to swap them.
