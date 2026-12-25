# Architecture

A daily job fetches the latest sittings and votes and writes them into `data/` (and per-sitting ballot files into `public/data/`). Astro prerenders a page for every member and every vote, so each record has a stable URL under `/pl/` and `/en/`.

See also the repo docs: [.docs/architecture.md](https://github.com/dawidolko/Rollcall-Platform-Astro/blob/main/.docs/architecture.md) and [.docs/data-sources.md](https://github.com/dawidolko/Rollcall-Platform-Astro/blob/main/.docs/data-sources.md).

## Folder structure

```text
data/
  sejm/          clubs.json, members.json, votes.json, meta.json
  europarl/      groups.json, members.json, votes.json, meta.json
public/
  data/          per-sitting ballot files (sejm/, europarl/) loaded on demand
  a11y/          optional accessibility panel
  credits.json   image credits
scripts/
  fetch/         sejm.mjs, europarl.mjs, lib/stats.mjs (pure statistics)
  add-csp.mjs    adds a Content-Security-Policy meta tag with hashes after the build
  copy-cname.mjs copies CNAME into dist/
  check-secrets.mjs, build-images.mjs, screenshots.mjs
src/
  pages/         index.astro (redirect to /pl/), [lang]/..., sitemap.xml.ts, robots.txt.ts, llms.txt.ts
  components/    Astro components and Vue islands (MemberDirectory, VoteDirectory, Pager, BallotLoader)
  layouts/       BaseLayout.astro
  lib/           data loading, i18n, SEO/JSON-LD, hemicycle geometry, labels
lang/            en.json, pl.json
tests/           Vitest unit tests, Playwright + axe suite, SEO checks
```

## Routes

`/pl|en/`, `sejm/`, `sejm/mp/<slug>/`, `sejm/votes/`, `sejm/votes/<id>/`, `europarl/`, `europarl/mep/<slug>/`, `europarl/votes/`, `europarl/votes/<id>/`, `about/`, `sources/`, `accessibility/`. The root `/` redirects to `/pl/`.

## Data flow

```mermaid
flowchart LR
  A[Sejm API<br>api.sejm.gov.pl] --> F[scripts/fetch/*.mjs]
  B[EP Open Data<br>data.europarl.europa.eu] --> F
  C[refresh-data.yml<br>cron 17 4 * * *] --> F
  F --> D[data/*.json<br>public/data/*]
  D -->|commit + gh workflow run| E[deploy.yml]
  E --> G[astro build + add-csp + copy-cname]
  G --> H[GitHub Pages<br>rollcall.dawidolko.pl]
```

## Method

- Club majority is computed per vote among members who voted; a tie gives no majority.
- For the Sejm the club comes from the vote record itself (club at the time of the vote).
- The EP portal gives no group per vote date, so MEPs use their current group, and the UI says so.
- Statistics live in `scripts/fetch/lib/stats.mjs` and are covered by unit tests.

![A Sejm vote](https://raw.githubusercontent.com/dawidolko/Rollcall-Platform-Astro/main/docs/readme/vote.webp)
