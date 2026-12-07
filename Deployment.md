# Deployment

The site is deployed to GitHub Pages at **https://rollcall.dawidolko.pl** (custom domain from the root [`CNAME`](https://github.com/dawidolko/Rollcall-Platform-Astro/blob/main/CNAME), copied into `dist/` by `scripts/copy-cname.mjs` during `npm run build`).

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch`
- **Node:** 24
- **Steps:** `npm ci`, `npm run verify` (secrets check, typecheck, lint, format check, unit tests, build, SEO tests), install Playwright Chromium, `npm run test:e2e`, upload `dist/` as the Pages artifact, deploy with `actions/deploy-pages@v4`

### `refresh-data.yml` - Refresh parliamentary data

- **Triggers:** cron `17 4 * * *` (daily at 04:17 UTC), `workflow_dispatch`
- **Steps:** `npm ci`, `npm run fetch:all`; if `data/` or `public/data/` changed, it commits as `github-actions[bot]`, pushes and runs `gh workflow run deploy.yml --ref main`
- **Sources:** Sejm API (`https://api.sejm.gov.pl/sejm/term10`) and European Parliament Open Data Portal (`https://data.europarl.europa.eu/api/v2`)
- **Permissions:** `contents: write`, `actions: write` (needed to push and to dispatch the deploy workflow)

The dispatch step is needed because a push made with the default `GITHUB_TOKEN` does not start other workflows on its own.

## Environment variables

No secrets or API keys are required. The fetch scripts read optional tuning variables:

| Name | Default | Purpose |
| --- | --- | --- |
| `SEJM_SITTINGS` | `2` | How many recent Sejm sittings to fetch |
| `SEJM_MAX_VOTES_PER_SITTING` | `150` | Cap on votes fetched per Sejm sitting |
| `EP_MEETINGS` | `5` | How many recent EP plenary meetings to fetch |
| `GH_TOKEN` | workflow token | Used in `refresh-data.yml` to dispatch `deploy.yml` |

## Security headers

GitHub Pages cannot set HTTP headers, so `scripts/add-csp.mjs` adds a Content-Security-Policy meta tag with script and style hashes (no `unsafe-eval`) to the built HTML.
