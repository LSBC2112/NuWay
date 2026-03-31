# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Website redesign for **Nu-Way Dry Cleaners & Tailors** (White Plains, NY). Plain HTML/CSS/JS — no build tools, no framework, no dependencies. Open any `.html` file directly in a browser to preview.

GitHub: https://github.com/LSBC2112/NuWay

## Structure

Five separate pages, each a standalone HTML file:

| File | Page |
|---|---|
| `index.html` | Home — hero, service preview, trust stats, about teaser, reviews teaser |
| `services.html` | Full service detail cards |
| `about.html` | History, Green Earth section, values |
| `reviews.html` | Rating summary + review cards |
| `contact.html` | Address, hours, map, service portal link |

Shared assets:
- `css/style.css` — single stylesheet for all pages; uses CSS custom properties defined in `:root`
- `js/main.js` — single script for all pages
- `images/` — placeholder folder for photos (currently empty)

## Architecture

### Multi-page active nav
Each `<body>` carries a `data-page="<name>"` attribute (e.g. `data-page="services"`). `main.js` reads this and adds `.active` to the matching `<a data-nav="<name>">` in the navbar. When adding a new page, set both attributes consistently.

### Scroll reveal
Any element with class `reveal` starts invisible (`opacity:0; transform:translateY(24px)`). `main.js` uses `IntersectionObserver` to add `.visible` when it enters the viewport. Add `reveal` to new cards or sections to opt them in.

### Styling conventions
- All colors, radii, shadows, and spacing are CSS variables in `:root` — never use raw hex values outside that block.
- Do not add inline `style` attributes to elements (except one-off layout overrides that don't belong in the stylesheet).
- The `.page-hero` component is the dark banner used on inner pages (`services`, `about`, `reviews`, `contact`). The full `.hero` with badges is home-only.
- The `.cta-strip` accent-blue band appears at the bottom of every inner page before the footer.

### Footer & topbar duplication
The topbar, navbar, and footer HTML are duplicated across all five pages (no templating engine). When editing shared markup, update all five files.

## Business info (do not change without client confirmation)

- **Address:** 110 West Post Road, White Plains, NY 10606
- **Phone:** (914) 949-2333
- **Email:** mike.nuway@gmail.com
- **Hours:** Mon–Fri 7am–6pm | Sat 7am–3pm | Closed Sunday
- **Service Portal:** https://nuwaydrycleaner.com/service-portal
