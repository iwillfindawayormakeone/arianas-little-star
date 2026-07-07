# Ariana's Little Star — Family Child Care · Rockville, MD

A fast, self-contained static website: `index.html` + `/assets` (custom CSS, vanilla
JS, AI-generated imagery). No build step, no framework, no dependencies.

## Business details (already filled in)

The site now carries the real business information:

- **Provider:** Jennifer Rodriguez
- **Address:** 13011 Freeland Rd, Rockville, MD 20853
- **Phone:** (301) 949-0760 · **Text:** (240) 743-6687
- **Hours:** Monday–Friday, 7:30 AM – 5:30 PM
- **Ages:** 6 weeks – 5 years · open since 2016
- **Program:** Spanish immersion, play-based, licensed by the Maryland
  State Department of Education, Maryland Child Care Scholarship accepted

## Still to personalize

- **License number** — the site says "licensed by the Maryland State Department
  of Education" everywhere; add your registration number to the trust bar,
  safety section, footer, and schema block when you'd like to display it.
- **Weekly rate** — the pricing card currently says "call or text for current
  rates." Add a dollar amount to `#enrollment` if you prefer to publish it.
- **Email address** — contact/footer currently list call + text only. Add an
  email row if you want one published.
- **Testimonials** — `#testimonials` now shows one real review (from the
  CareLuLu listing) plus links to Google/Yelp/CareLuLu/Winnie reviews. To add
  more quotes, copy the `<blockquote class="t-card">` block and, once there are
  two or more, remove `is-hidden` from `.carousel-nav` to bring back the
  carousel arrows/dots.
- **Photos** — the Google Business Profile photos can't be downloaded from this
  environment (network policy). To use the real photos, save them from the
  Google listing and drop them into `assets/img/`, then update the `<img>`
  tags in `index.html`.
- **Forms** — the three forms (tour, waitlist, guide) show a local confirmation
  until you connect a form service. Create a free form at
  [formspree.io](https://formspree.io), then paste its endpoint URL into
  `FORM_ENDPOINT` at the bottom of `assets/js/main.js`.
- **Parent Handbook** — replace `assets/parent-handbook.pdf` with your real PDF.
- **Photos** — imagery is AI-generated; swap in real (release-approved) photos
  of your space any time.

## Run it locally

Any static server works:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

The site auto-deploys to **GitHub Pages** on every push to `main`
(`.github/workflows/deploy-pages.yml`) at:

> https://iwillfindawayormakeone.github.io/arianas-little-star/

To use a custom domain instead: repo Settings → Pages → Custom domain, then
update the canonical/OG URLs in `index.html`. Netlify, Cloudflare Pages, and
Vercel also work (static site, no build command) if you ever want to switch.

## Imagery

All photos are AI-generated (Higgsfield Soul 2.0) — warm, film-like, and containing
no identifiable real children. Regeneration prompts live in
[IMAGE-BRIEFS.md](IMAGE-BRIEFS.md).
