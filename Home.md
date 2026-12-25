# Rollcall

![Rollcall: a picture of the project above a band with its logo, its name and rollcall.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Rollcall-Platform-Astro/images/banner.jpg)

Rollcall shows how Polish representatives vote. For every member of the Polish Sejm (term 10) and every Polish member of the European Parliament it lists their roll-call votes, how many votes they cast and how many of them differed from their club or group majority, with per-club breakdowns. It uses official records only: no scores, rankings or commentary.

The site is fully static. A daily GitHub Actions job fetches fresh data from the Sejm API and the European Parliament Open Data Portal, commits JSON snapshots to the repository and triggers a new GitHub Pages deployment.

**Live site:** https://rollcall.dawidolko.pl/pl/

## Features

- Home page with live tiles, the latest Sejm vote and a chamber composition (hemicycle) widget
- Member directories for Sejm MPs and Polish MEPs: search, club/group and constituency filters, sorting, pagination (10, 25, 50), with state kept in the URL
- A page for every member and every vote, with a result bar and a breakdown by club or group
- "Votes against the club majority" counted using each MP's club at the time of each Sejm vote
- A data table next to every chart, source and update date on every screen
- Polish and English under `/pl/` and `/en/` (same English URL slugs), light and dark themes, reduced-motion support, WCAG 2.2 AA tests with axe-core

![Home page, light theme](https://raw.githubusercontent.com/dawidolko/Rollcall-Platform-Astro/main/docs/readme/home-light.webp)

![The Sejm MP directory](https://raw.githubusercontent.com/dawidolko/Rollcall-Platform-Astro/main/docs/readme/members.webp)

## Tech stack

- Astro 7 (static output) with Vue 3 islands (`@astrojs/vue`)
- TypeScript, hand-written SVG charts (no chart library)
- Node scripts for data fetching (`scripts/fetch/`)
- Vitest (unit), Playwright + `@axe-core/playwright` (end-to-end and accessibility)
- ESLint 9, Prettier (with `prettier-plugin-astro`), `sharp` for hero images
- GitHub Actions and GitHub Pages

## Data sources

| Source | What it gives |
| --- | --- |
| Sejm API (`api.sejm.gov.pl/sejm/term10`) | MPs, clubs, sittings, roll-call votes |
| European Parliament Open Data Portal (`data.europarl.europa.eu/api/v2`) | Polish MEPs, plenary sittings, roll calls |

Both are public and need no API key.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
