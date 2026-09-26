# Shopify Clone

A front-end recreation of the Shopify marketing homepage, built with plain HTML5 and CSS3. The original desktop UI/UX was preserved exactly, then extended with a full responsive layer so the same page works cleanly across desktop, tablet, and mobile.

<p align="left">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white">
  <img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap%204-7952B3?style=flat&logo=bootstrap&logoColor=white">
  <img alt="Responsive" src="https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-success?style=flat">
</p>

---

## Live Demo

🔗 **[https://delicate-frangipane-bef424.netlify.app/](https://delicate-frangipane-bef424.netlify.app/)**

Hosted on Netlify. The project is fully static (no backend, no build step), so it deploys as-is.

---

## 🎥 Project Demo

No demo video is currently included in this repository. Here's a preview of the live desktop layout instead:

![Project preview](docs/screenshots/desktop-1440.png)

---

## Screenshots

| Desktop | Tablet |
|---|---|
| ![Desktop view](docs/screenshots/desktop-1440.png) | ![Tablet view](docs/screenshots/tablet-768.png) |

| Mobile |
|---|
| ![Mobile view](docs/screenshots/mobile-375.png) |

---

## Project Summary

This project is a static front-end recreation of the Shopify homepage, built with HTML and CSS. The original desktop UI/UX — layout, imagery, copy, colors, fonts, and section order — was preserved exactly as designed. Responsive behavior was then added on top for tablet and mobile, so the focus of the work was reproducing the original visual structure faithfully and making it adapt to smaller screens, rather than redesigning it.

---

## Key Features

- Shopify homepage recreation
- Full-page video hero section with an animated, auto-changing headline
- Sticky navigation header with a collapsible mobile menu
- Product/customer showcase sections with hover overlays
- POS and checkout feature sections
- B2B and global-selling sections
- Animated visual section — a rotating-Earth graphic built with layered CSS animations
- Step-by-step "get started" onboarding section
- Full footer with multi-column link groups and social icons
- Responsive support across desktop, tablet, and mobile

---

## Responsive Design

The original desktop design was preserved unchanged; responsive CSS adaptations were added on top for tablet and mobile using a dense set of `@media` breakpoints in `home.css`, spanning roughly **1520px down to 320px**.

**Breakpoint strategy (as implemented in `home.css`):**

| Range | Target | Approach |
|---|---|---|
| `≥ 1520px` | Desktop | Original fixed-position design, untouched |
| `≤ 1519.98px – 1412.98px` | Large laptop | A series of closely-spaced breakpoints, each fixing one specific element that would otherwise overflow or overlap at that width |
| `≤ 1199.98px` | Small laptop | Navigation and hero content resize; hover-card overlays switch to relative sizing |
| `≤ 991.98px` | Tablet | Multi-column card rows wrap and re-center; mobile hamburger menu becomes active |
| `≤ 767.98px` | Large mobile | Sections stack into a single column; headings and paragraphs switch to fluid width |
| `≤ 575.98px` | Mobile | Typography and spacing scale down further; footer and stat sections collapse to a single column |

The implementation focuses on layout adaptation rather than redesign — no content, imagery, colors, fonts, or section order was changed. Techniques used include CSS Grid (scoped to mobile/tablet breakpoints only) for sections that need guaranteed placement regardless of viewport width, `min()` / `calc()` sizing formulas that scale elements while capping them at their original desktop size, and balanced centering so multi-card rows stay centered as they shrink.

---

## Technologies Used

| Category | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (`@media` queries for responsive layout) |
| UI Framework | Bootstrap 4.6.2 (CDN) — grid utilities, mobile navbar collapse |
| Icons | Font Awesome 6.5.0 (CDN) — footer social icons |
| Scripting | jQuery 3.5.1 / Popper.js (CDN) — navbar scroll behavior, Bootstrap dependency |
| Version Control | Git & GitHub |
| Deployment | Netlify |

No package manager, bundler, or backend — the project is dependency-free beyond CDN-hosted libraries.

---

## Project Overview

This is a single-page site. The table below breaks down the main sections within `index.html`:

| Section | Purpose |
|---|---|
| Hero | Full-page looping video banner with animated headline and CTA buttons |
| Navigation | Sticky header with links, login/CTA buttons, and a collapsible mobile menu |
| Customer showcase | Hover-overlay product/customer cards |
| Feature sections | POS, checkout, marketing, and B2B/global-selling content blocks |
| Global selling | Shipping/markets showcase with a supporting screenshot graphic |
| Checkout stats | Conversion stats alongside an animated rotating-Earth graphic |
| Get started | Numbered step-by-step onboarding cards |
| Footer | Multi-column link groups, legal links, and social icons |

---

## Folder Structure

```
shopify-website/
├── index.html                       # Page markup
├── home.css                          # All styling, including the responsive @media system
├── docs/
│   └── screenshots/                   # README screenshots
│       ├── desktop-1440.png
│       ├── tablet-768.png
│       └── mobile-375.png
├── bannervideo.webm                   # Hero background video
├── *.png / *.jpg / *.jpeg             # Section and product imagery
├── *.svg                              # Overlay and icon graphics
├── .gitignore
└── README.md
```

---

## Installation Guide

No build tools or dependencies to install.

```bash
# 1. Clone the repository
git clone https://github.com/abhisheksinghchinchroli/Shopify-Clone.git

# 2. Move into the project folder
cd Shopify-Clone

# 3. Open index.html directly in your browser
#    (or use a local server for cleaner relative-path behavior)
```

Optional — serve it locally instead of opening the file directly:

```bash
# Using Python
python -m http.server 5500

# Using Node
npx serve .
```

Then visit `http://localhost:5500`.

---

## Usage Instructions

1. Open `index.html` (or the [live demo](https://delicate-frangipane-bef424.netlify.app/)) as the entry point.
2. Scroll through the page to see the hero, showcase, feature, checkout-stats, and get-started sections in order.
3. Use the hamburger icon in the header to open the mobile navigation menu on smaller screens.
4. Resize the browser window (or open dev tools' device toolbar) to see the layout adapt across desktop, tablet, and mobile widths.

---

## Project Workflow

1. **Started from the existing desktop UI**, which was already built and visually complete before any responsive work began.
2. **Identified responsive requirements** by reviewing the layout across a range of viewport widths and cataloguing where the fixed/absolute-positioned desktop design broke down.
3. **Added responsive CSS and media queries** progressively, breakpoint by breakpoint, without altering the original desktop styles.
4. **Adjusted tablet and mobile layouts** — reflowing card rows, correcting heading/image alignment, and fixing spacing and centering issues specific to each width range.
5. **Connected the final result to a live deployment**, with the project's GitHub `main` branch deployed through Netlify.

---

## Challenges Solved

- **Preserving the desktop UI/UX.** All responsive work had to be additive — every fix lives inside a `@media` block so the original desktop appearance stays byte-for-byte unchanged above the relevant breakpoint.
- **Adapting a fixed/absolutely-positioned layout for smaller screens.** Much of the original desktop design relies on `position: absolute` and hard-coded pixel offsets tuned for one specific canvas width, which had to be selectively recalculated per breakpoint rather than restructured.
- **Preventing horizontal overflow.** Including an oversized hero video and several sections whose margins and widths didn't account for narrower viewports.
- **Handling mobile/tablet spacing.** Several sections carried desktop-only spacing values that left cards and text sitting off-center or flush against one edge at tablet widths; these were rebalanced with matched left/right spacing.
- **Maintaining image/text alignment.** Captions and headings positioned relative to images that scale with viewport width needed offsets that scale proportionally too, rather than fixed pixel values.
- **Responsive footer and stats-section layouts.** The footer link columns and the checkout-stats/step-by-step sections needed guaranteed row/column placement across viewport widths, which plain inline-flow wrapping couldn't reliably provide — solved with CSS Grid scoped to the relevant breakpoints.

---

## Performance Optimizations

- No JavaScript framework or build pipeline — the page loads and renders directly.
- Bootstrap, jQuery, Popper.js, and Font Awesome are loaded from CDN, benefiting from browser/CDN caching.
- A single set of image assets is reused across all breakpoints via CSS-based scaling (`%`, `min()`, `calc()`) rather than loading separate images per screen size.
- CSS `aspect-ratio` is used in place of fixed pixel heights for some image containers, keeping them correctly proportioned without extra markup or scripting.

---

## Future Improvements

- Consolidate the large number of closely-spaced breakpoints into fewer, more fluid rules (e.g. `clamp()`-based sizing) where possible
- Extract repeated values into CSS custom properties for easier maintenance
- Add accessibility improvements: ARIA labels, keyboard navigation for the mobile menu, image alt text
- Add automated visual regression testing across viewport widths
- Optimize and compress image/video assets for faster load times

---

## Author

**Abhishek Singh**
GitHub: [@abhisheksinghchinchroli](https://github.com/abhisheksinghchinchroli)

---

## License

No license file is currently included in this repository.

The Shopify name, logo, and brand assets belong to their respective owner (Shopify Inc.) and are used here strictly for educational and portfolio purposes. This is an independent clone built to demonstrate front-end development skills and is not affiliated with, endorsed by, or connected to the official Shopify platform.

---

## Acknowledgements

- [Shopify](https://www.shopify.com/) — original design reference
- [Bootstrap](https://getbootstrap.com/) — grid utilities and mobile navbar component
- [Font Awesome](https://fontawesome.com/) — iconography
