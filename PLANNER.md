# planner-connect

This is a fork of [Forthify/fyutr-connect](https://github.com/Forthify/fyutr-connect), run as the timetable import service for the Stutastic Planner app. Like upstream, it's licensed under the [GNU AGPL v3](LICENSE.md). This repository is the complete source of the service at `connect.planner.danplace.tech`.

## What this fork adds

Everything is in `src/planner/`. Upstream's files (`src/index.ts`, `src/institution/**`, `src/routes/**`) are left unchanged, so merging upstream stays easy.

| File | What it does |
|---|---|
| `src/planner/index.ts` | The Worker entry (`main` in `wrangler.jsonc`). It wraps upstream's Hono app with the layers below. |
| `src/planner/appcheck.ts` | Every `/institution/*` request needs a valid [Firebase App Check](https://firebase.google.com/docs/app-check) token for the planner app (`X-Firebase-AppCheck`), so only the app can ask the service to sign in to a portal. `GET /institutions` stays open. |
| `src/planner/rate-limit.ts` | At most `RATE_LIMIT_PER_HOUR` imports an hour per network address and per student ID, counted in KV under SHA-256 keys and never the raw values, so the service can't be used to guess passwords. |
| `src/planner/errors.ts` | Every failure becomes one fixed code and message (`INVALID_CREDENTIALS`, `UNSUPPORTED_INSTITUTION`, `PORTAL_UNAVAILABLE`, `RATE_LIMITED`, `VALIDATION_ERROR`, `APP_CHECK_REQUIRED`). The portal's own error text, which can quote what was typed, never leaves the Worker. |
| CORS (in `index.ts`) | Only the web origins in `ALLOWED_ORIGINS`. The native apps send no `Origin`. |

## Changes to upstream files

- **`src/institution/iium/scraper.ts`:** i-Ma'luum's schedule page no longer carries the timetable. The page names a JSON endpoint and a page token on `#schedule-app`, and `/js/schedule.js` fetches the data. The scraper now does the same and falls back to the old table parsing.
  - It fetches semesters one at a time. Each page load replaces the session's page token (a 403), and parallel requests get a 429.
  - Offer this upstream.
- **Data-centre addresses:** i-Ma'luum refuses the timetable request from Cloudflare's addresses (`Client error: 403` in the page), although sign-in works. So the planner app signs in to i-Ma'luum on the device instead of through this service (planner issue #411).

## Passwords

- **On the server:** a student's portal password is used for the one sign-in it was sent for. It's never stored, never logged by our code, and never sent anywhere except the university's own portal.
- **Logs:** `observability` is off in `wrangler.jsonc`, so nothing upstream's scrapers print is kept either.
- **On the device:** if a student chooses to stay signed in, the app keeps the password in the device's own secure storage. It never comes back here.

## Tests

```sh
npm test            # vitest: App Check, CORS, errors, rate limit, no body logging
npx tsc --noEmit
```

## Logos

The logos the Stutastic Planner shows (its 20 universities) follow each
university's own logo guideline, checked in December 2026. Most of them say the
emblem must not be separated from the university's name, so the file is the
official lockup, not the emblem alone. The artwork comes from the university's
own downloads or guideline documents and is not redrawn or recoloured: it is
only trimmed and centred on a 512×512 transparent PNG with 5% padding. The app
draws each one on a white rounded tile, so a dark logo reads in dark mode too.

| Logo | Variant | Why |
|---|---|---|
| um | vertical logo, crest with "UNIVERSITI MALAYA" | Identiti Korporat UM: the name may not be separated from the crest; vertical where horizontal does not fit |
| usm | official USM logo set (vertical) | usm.my corporate resources download |
| ukm | official logo | ukm.my/pkk downloads |
| upm | crest (its letters are part of it) | no guideline found |
| utm | logo with the name typeface | "should always be used together" |
| uitm | Logo A (crest, Jawi and name) | Manual Imej & Identiti Korporat 2012 |
| iium | emblem | its visual identity guide lets logo and logotype stand apart (not re-read: server unreachable) |
| iic | official brandmark | no guideline found |
| uum | emblem, acronym and name | the logo is those three elements |
| unimas | official logo ("UNIMAS"), not the seal | the seal is restricted to transcripts and the like |
| ums | official site logo | no guideline found |
| upsi | crest with logotype | "cannot stand alone without this logotype" |
| usim | option 2 (dome with "USIM") | one of the three approved options |
| umt | symbol with "UMT" | the logo is both elements |
| ump | official UMPSA logo | brand.umpsa.edu.my |
| unisza | official compact logo | UniSZA logo pack |
| uthm | logo with the name | "Logo Universiti" includes the name |
| umk | main (vertical) logo | logo and name may not be used separately |
| apu | full logo from its SVG | no guideline found |
| unikl | primary logo | the seal alone is shown as incorrect use |

Most of these universities say third parties need written permission to use
their logo; that is the Planner owner's decision, not settled here.

UUM and APU were JPEGs; their old `.jpg` paths redirect to the PNGs
(`public/_redirects`), so installed apps follow on. `ump.png` holds the current
UMPSA logo. The other logos in `public/logos` are not used by the Planner and
were left as they were.

## Merging upstream

```sh
git remote add upstream https://github.com/Forthify/fyutr-connect  # once
git fetch upstream && git merge upstream/main
npm test
```

New universities and scraper fixes arrive this way. Contribute scrapers upstream, not here.

## Deploying

```sh
npx wrangler deploy --env dev   # planner-connect-dev.<account>.workers.dev
npx wrangler deploy             # production
```
