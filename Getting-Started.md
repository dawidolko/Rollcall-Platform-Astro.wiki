# Getting Started

## Prerequisites

- Node.js: `package.json` requires `>=22.0.0`; the workflows and the README use Node 24
- npm (the repo ships `package-lock.json`)
- For end-to-end tests: Playwright's Chromium (`npx playwright install chromium`)

No API keys are needed. `.env.example` is intentionally empty.

## Clone and install

```bash
git clone https://github.com/dawidolko/Rollcall-Platform-Astro.git
cd Rollcall-Platform-Astro
npm install
```

## Run

```bash
npm run dev       # astro dev
npm run build     # astro build + CSP meta tag + copy CNAME into dist/
npm run preview   # astro preview
```

## Refresh the data snapshots

```bash
npm run fetch:sejm   # scripts/fetch/sejm.mjs
npm run fetch:ep     # scripts/fetch/europarl.mjs
npm run fetch:all    # both
```

## Quality checks

```bash
npm run check:secrets   # scripts/check-secrets.mjs
npm run typecheck       # tsc --noEmit
npm run lint            # eslint .
npm run format          # prettier --write
npm run format:check    # prettier --check
npm run test:unit       # vitest run
npm run test:e2e        # Playwright + axe against the built dist/
npm run test:seo        # tests/seo.spec.mjs
npm test                # unit + e2e
npm run verify          # secrets, types, lint, format, unit tests, build, SEO tests
```

`test:e2e` serves the built `dist/` folder with a small static server (`tests/lib/static-server.mjs`), so run `npm run build` (or `npm run verify`) first.

## Other scripts

```bash
npm run images <original.jpg>         # rebuild the hero images (scripts/build-images.mjs)
node scripts/screenshots.mjs <dir>    # screenshots of the built site
```
