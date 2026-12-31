# Daraz-Style Ecommerce Website — Concept Store

A premium Daraz.pk-style ecommerce concept storefront, designed & built by **UM4R F4ROOQ** (Umar Farooq).

![Daraz-Style Ecommerce Store screenshot](screenshot.svg)

> **Independent concept demo — not affiliated with or endorsed by Daraz.** Checkout and payment are **simulated**: no real charges occur, no payment gateway is connected, and card or banking details are never transmitted or stored.

## Features

- Red glassmorphism theme — frosted-glass header/cards/drawers with backdrop blur over a deep red ambient background; Daraz-style header with utility links, pill search (trending-search dropdown, focus glow) and cart badge; sticky glass shrink-on-scroll
- All 11 marketplace categories in a sidebar (wrapping chips on mobile)
- Cinematic 3-slide hero sale carousel — Ken Burns imagery, animated headlines, autoplay progress bar
- Service strip, popular-brands strip, app-download banner
- **Flash Sale** with live ticking countdown, discount badges and "sold" progress bars
- Categories grid with hover-zoom tiles
- **Just For You** grid — 132 products (12 in each of the 11 categories) with real photos, PKR prices, ratings and sold counts; search, category filters, sorting, skeleton shimmer and Load More
- Product quick-view modal (backdrop blur, gallery thumbnails, seller row, delivery estimate)
- Working cart drawer — quantities, totals, free-delivery progress bar, fly-to-cart animation, toasts, and demo promo code **UM4R10** (10% off)
- Full checkout flow — address validation, order summary in sync, place-order processing state, success confirmation with generated order ID, cart reset
- Selectable payment option cards, each with its own validated form:
  - **Debit/Credit Card** — auto-formatting, brand detection, Luhn/expiry/CVV validation (demo card `4242 4242 4242 4242`)
  - **Easypaisa** and **JazzCash** — mobile-number validation
  - **Bank Transfer** — bank selection with demo reference
  - **Cash on Delivery** — confirmation state
- App-style bottom navigation on mobile, back-to-top button
- Footer with payment/delivery partners and UM4R F4ROOQ credit

## Run locally

Single self-contained `index.html` (images inlined; only Google Fonts loads externally):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or simply open `index.html` in a browser.

## Deploy

Static site — deploy the repository root on Vercel (or any static host). No build step.
