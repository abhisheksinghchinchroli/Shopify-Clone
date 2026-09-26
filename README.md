# IHS – Shopify Homepage Clone

A static front-end recreation of the Shopify marketing homepage, built with plain HTML and CSS. The project focuses on faithfully reproducing the original desktop layout and then extending it with a comprehensive responsive system so the same page works cleanly on tablet and mobile devices.

## Overview

This is a single-page static site (`index.html` + `home.css`) that mirrors the structure and visual style of Shopify's homepage: a looping video hero, a sticky navigation bar, a series of feature/content sections (customer showcases, POS and checkout features, B2B tools, global selling, a rotating-Earth stats section, an onboarding-steps section), and a full footer.

All content, images, copy, colors, fonts, and section order match the original desktop design — the responsive work is purely a layout adaptation, not a redesign.

## Features

- Full-page video hero banner with an animated, auto-changing headline
- Sticky navigation bar with a collapsible mobile menu (Bootstrap-powered)
- Product/customer showcase cards with hover overlays
- Feature sections for point-of-sale, checkout, marketing, and B2B selling
- Animated rotating-Earth graphic (CSS keyframe animation, layered textures)
- Step-by-step "get started" section with numbered cards
- Full footer with multi-column link groups and social icons

## Responsive Design

The layout is fully responsive across a wide range of screen sizes, implemented with a dense set of `@media` breakpoints in `home.css` spanning roughly **1520px down to 320px**, including several closely-spaced breakpoints tuned to the specific pixel widths where the original fixed-position desktop layout would otherwise overflow or overlap.

**Desktop** (≥1520px): renders the original, unmodified design exactly as built.

**Tablet** (≈768px–1520px): navigation, hero content, card grids, and feature sections progressively reflow — multi-column card rows shrink and re-center, headings and paragraphs regain matching left/right spacing, and the mobile hamburger menu becomes available at ≤991px.

**Mobile** (≤575px): sections stack into a single column, typography scales down, the rotating-Earth graphic and card grids adapt to a `min()`/`calc()`-based sizing system instead of fixed pixel widths, and the footer collapses into a centered, readable layout.

Key responsive techniques used:
- `@media` breakpoints targeting the exact pixel widths where the original fixed-position layout would break
- CSS Grid for sections that need guaranteed row/column placement regardless of viewport width (e.g. the stats and step sections), replacing fragile inline-flow wrapping
- `min()` / `calc()` formulas for elements that need to scale proportionally with viewport width while preserving their original desktop size as a cap
- `justify-content: center` and balanced margin calculations so multi-card rows stay centered instead of drifting to one side as they shrink

## Technologies Used

- **HTML5** / **CSS3** — no build step, no framework required
- **Bootstrap 4.6.2** (CDN) — grid utilities and the mobile navbar collapse component
- **jQuery 3.5.1 / 3.7.1** (CDN) — navbar background toggle on scroll
- **Popper.js** (CDN) — Bootstrap dependency
- **Font Awesome 6.5.0** (CDN) — footer social icons

## Project Structure

```
├── index.html              # Page markup
├── home.css                # All styling, including the responsive @media system
├── docs/
│   └── screenshots/         # README screenshots
├── *.png, *.jpg, *.jpeg    # Section and product imagery
├── *.svg                   # Overlay and icon graphics
└── bannervideo.webm         # Hero background video
```

## Running Locally

This is a static site with no build step or dependencies to install.

**Option 1 — open directly:**
Open `index.html` in a browser. (Note: some browsers restrict certain behavior on the `file://` protocol; for the most accurate results, use Option 2.)

**Option 2 — serve locally (recommended):**
```bash
# Using Python
python -m http.server 5500

# Or using Node
npx serve .
```
Then visit `http://localhost:5500` (or the port shown).

## Screenshots

| Desktop (1440px) | Tablet (768px) | Mobile (375px) |
|---|---|---|
| ![Desktop view](docs/screenshots/desktop-1440.png) | ![Tablet view](docs/screenshots/tablet-768.png) | ![Mobile view](docs/screenshots/mobile-375.png) |

## Project Status

The responsive layout pass is complete. The site has been tested across desktop, tablet, and mobile breakpoints, with particular attention to eliminating horizontal overflow, text/image overlap, off-center content, and misaligned multi-card rows that are common failure modes when adapting a fixed-position desktop design to smaller screens.

## Implementation Notes

- The original desktop layout relies heavily on fixed-pixel `position: absolute` / negative-margin placement rather than fluid layout primitives. The responsive system works around this by recalculating offsets per breakpoint rather than restructuring the underlying HTML, to keep the original desktop appearance untouched.
- A few sections (the checkout-stats row and the step-by-step section) were switched to CSS Grid *only* within their mobile/tablet `@media` blocks, since inline-flow wrapping proved unreliable across the full range of tablet widths. Desktop styling for these sections is unaffected.
