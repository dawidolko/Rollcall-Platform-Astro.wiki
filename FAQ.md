# FAQ

### Does the site cover the whole Sejm term?
No. The snapshot covers the latest sittings, not the whole term, and each page says so. By default the Sejm job fetches the last 2 sittings (`SEJM_SITTINGS`, up to `SEJM_MAX_VOTES_PER_SITTING=150` votes each) and the EP job the last 5 meetings (`EP_MEETINGS`).

### How often is the data refreshed?
Daily, by `.github/workflows/refresh-data.yml` at cron `17 4 * * *` (04:17 UTC). A deploy only follows when the data actually changed.

### Why is an MEP's group sometimes different from the one they had when voting?
The European Parliament portal gives no group per vote date, so MEPs are shown with their current group. Sejm MPs use the club recorded with each vote.

### Do I need an API key?
No. Both the Sejm API and the EP Open Data Portal are public. `.env.example` contains no variables.

### Which Node version should I use?
`package.json` allows Node `>=22.0.0`, but CI and the README use Node 24. Use 24 to match CI.

### `npm run test:e2e` fails right after cloning. Why?
The Playwright suite tests the built `dist/` folder. Run `npm run build` (or `npm run verify`) and `npx playwright install chromium` first.

### Why are English pages showing Polish vote titles?
The Sejm API publishes in Polish only, so agenda titles and topics are shown as published. EP items are stored in both Polish and English.

### The `package.json` description says Astro 5. Which version is it?
The installed dependency is `astro` `^7.4.14`; the README and `.docs/architecture.md` also say Astro 7. The description field is out of date.

### Why does the site use a CSP meta tag instead of a header?
It is hosted on GitHub Pages, which cannot send custom headers. `scripts/add-csp.mjs` injects the policy at build time.
