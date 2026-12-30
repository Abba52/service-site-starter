# Service-Site Starter — service-business website template

A responsive, single-page website template for a local service business (the demo uses a fictional cleaning company, **Clearline Home & Studio Cleaning**). It is built to turn a "Coming Soon" page into a site that explains the service, prices it, answers objections and takes quote requests — all in one page, no frameworks, no build step.

**Live preview:** https://abba52.github.io/demos/service-site.html
**Run locally:** open `index.html` in a browser. That's it — one HTML file, one stylesheet, zero dependencies.

> This is an illustrative concept site, not a real client. The business name, prices and copy are placeholders you replace.

---

## What's inside

| Section | What it does |
|---|---|
| Sticky header + mobile menu | Anchor nav (Services, Instant estimate, FAQ) and a persistent **Book a Quote** button |
| Hero | One-line value proposition, two calls to action, three trust bullets |
| Services | Six service cards with a one-line description and from-price |
| Instant package estimator | Live price from property type, bedrooms, bathrooms, clean type, frequency plan and add-ons |
| FAQ | Accordion answers to five common questions (what's included, do I need to be home, supplies, recurring plans, satisfaction re-clean) |
| Book a Quote modal | Validated form (name, email, phone, date, notes) with a confirmation screen showing the summary and estimate |
| Footer | Demo label and credit link |

## The estimator math

The price updates on every change and shows a line-by-line breakdown:

```
subtotal = base_fee(property type) + bedrooms × $22 + bathrooms × $28 + deep clean ($60) + add-ons
discount = subtotal × frequency rate      (one-time 0% · monthly 5% · every 2 weeks 12% · weekly 20%)
total    = subtotal − discount
```

- Add-ons: inside fridge +$25, inside oven +$30, interior windows +$35, laundry & fold +$25
- All amounts live as `data-price` attributes in the HTML, so changing a price needs no JavaScript edit.
- `money()` rounds to whole dollars; currency symbol is set in one place.

## Features

- **Mobile-first, responsive** — tested down to small phone widths; CSS custom properties for colors and spacing.
- **Accessible by default** — semantic landmarks, labelled form fields, `aria-live` on the estimate, keyboard-closable modal (Escape), focus moved into the modal when it opens.
- **No dependencies** — plain HTML + CSS + vanilla JS; no font CDN, no analytics, no cookie banner.
- **Working quote flow** — the modal validates required fields and email format inline, then shows a "Quote request received!" summary. The demo does not submit anywhere; point the form's submit handler at your own endpoint (Formspree, Google Forms, an API) to go live.
- **Easy to re-brand** — swap the business name, copy, prices and accent color in the CSS variables at the top of `index.html`.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole template: markup, page styles, estimator and modal logic |
| `styles.css` | Shared base stylesheet (tokens, demo bar, footer) |

## Full kit (Selar)

The **Service-Business Website Starter Kit** on Selar adds a standalone `index.html`, a customize guide and a launch checklist:

- Selar listing: https://selar.com/service-website-starter-kit — $12 (₦15,000)
- Storefront (all kits): https://selar.com/m/abba52

## Honest notes

- Every number, review-like phrase and business detail is illustrative placeholder copy — there is no real client, no real testimonial, no tracked results.
- The form does not send data anywhere in this demo; nothing leaves the browser.

## License

MIT — see [LICENSE](LICENSE).
