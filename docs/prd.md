# Product Requirements Document: Nordkant Alpine Cabins

- Repository: `w0015-alpine-cabin-rentals`
- Concept: Alpine cabin rental collection
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Cool Scandinavian alpine with pine green, mist, and rounded window frames

## 1. Product Summary
Nordkant is a design stock alpine cabin rental site with a collection of six cabins, a booking inquiry tray, mountain trail guide, and seasonal journal.

## 2. Goals
- Present cabins with clear altitude, sleeping, access, and heating facts.
- Make booking inquiry and winter access expectations transparent.
- Share practical mountain guidance and cabin stories.
- Create a cool Scandinavian alpine design distinct from other stock sites.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Couples, small friend groups, and remote workers looking for architect-built cabins and quiet mountain stays.

## 5. Brand and Visual Direction
Cool mist and snow canvas, deep pine green ink, cedar accents, Urbanist and Figtree typography, rounded window-like media frames, and soft glass panels. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/cabins.html` | The cabin collection catalog with search, filters, and booking |
| `pages/cabins/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/guide.html` | Mountain Guide |
| `pages/booking.html` | Booking |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Altitude, Sleeps, Access, Heating), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent booking tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `alpine-cabin-rentals` for favorites and booking tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.NordkantApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-alpine-cabin-rentals/VERIFICATION.md`.
