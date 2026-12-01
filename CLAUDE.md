# Patas — fair meeting spots for group projects

High school groups pick where to meet so no one carries an unfair commute.
Working name "patas" (Tagalog: even/fair). Portfolio-grade MVP first; product later.

## Scope: Metro Manila (was Quezon City only until 2026-10-18)
- `src/lib/scope.ts`: venues must be inside the OSM Metro Manila boundary
  (relation 147488, `src/lib/service-area.ts`, regenerate with
  `npm run fetch:boundary`); origins allowed within 5 km of it (Cainta,
  Bacoor, Meycauayan and other edges of Rizal, Cavite and Bulacan). Bbox is
  only a pre-filter; it takes in part of Manila Bay.
- The legal boundary runs up to ~17 km into Manila Bay and into Laguna de
  Bay, so fetch:boundary also writes `AREA_LAND_RING`, clipped to the OSM
  mainland coastline and the lake's outer shore (relation 79348) with
  `src/lib/coast.ts`, for the map outline and precompute cells. Scope still
  uses `AREA_RING`, so piers, the floating restaurant off Taguig and shore
  landmarks whose cell centre is in the water still count. Where it looks
  like water on the map, check OSM first: the Valenzuela/Obando border runs
  through fishponds, and Pasay's reclaimed land is in OSM's coastline but
  not in the basemap tiles yet.
- Out-of-area error is generic (doesn't say which member).
- Landmarks are labelled with the city they're in, from
  `data/mm-cities.json` (17 city outlines, `scripts/fetch-cities.ts`); only
  the snapshot scripts read it, the app doesn't ship it.
- Public Overpass refuses one Metro Manila-wide query, so the snapshot
  scripts use `overpassFetchInParts` (a 3×2 grid, each part retried).
- Fares, when they're built: tricycle fares are set per LGU, so that's 17
  fare tables now, not one QC ordinance.
- Rail (LRT-1, LRT-2, MRT-3) runs across city lines, which is part of why
  Metro Manila beats QC-only. See "Train" in Layout.
- Curated venue allowlist is still tractable per city (public libraries,
  schools, malls that tolerate student groups).

## H3 snapping + precomputed tables
- `src/lib/h3.ts`: res 9 (~200 m edge). Client should snap and send only the
  cell id; API also accepts a landmark but snaps it immediately. All routing
  (live or precomputed) uses cell centres, never exact coordinates.
- `src/lib/precomputed.ts` + `scripts/precompute.ts`: offline cell→venue
  tables per (mode, time band). API uses a table if `PRECOMPUTED_DIR` has
  `<mode>_<band>.json`, else falls back to live routing. Response `source`
  says which. The loop is `src/lib/precompute-run.ts`: resumable, progress in
  `<out>.partial.json`, rerun the same command to carry on. Build with a local
  OSRM (`docs/osrm.md`, `ROUTING_PROVIDER=osrm`): no quota, free-flow like ORS,
  so one table serves every band.
- Budget first: `--dry-run` prints elements/requests. Metro Manila clipped to
  land gives 5,664 cells. Check provider quotas before a full run.
- Tables cover service-area cells only; if any origin cell is missing (buffer-zone
  member) the API routes live instead.
- A traffic-aware build per band would fix ORS's no-traffic bias, but it's
  not free: 5,664 cells × 500 venues is ~2.8 million elements per band, about
  28 months of Mapbox's free 100,000 elements a month, or ~$5,500 at its
  $2 per 1,000 rate after the free tier (checked 2026-11-24). Google bills traffic-aware matrix
  elements at its higher Pro rate. Don't start one without a costed decision.
  Live traffic per search (~100 elements for 5 people × 20 venues) fits a
  free tier, but free tiers bill past the limit, so it would need our own
  monthly element counter that falls back to clear-road times.
- Open: host options in table mode need a cell→cell table; `data/venues.json`
  (curated venues for precompute) doesn't exist yet. Don't feed it all of
  `data/mm-venues.json` (12,271 venues × 5,664 cells is about 70 million elements).

## Core idea (don't regress this)
- NOT a centroid problem. The centroid is only a search seed for candidate venues.
- Discrete facility location: candidates (public venues + each member's landmark
  as a host option) → n×m travel-time matrix → rank lexicographically:
  1. minimax (worst-off member), 2. spread (max−min), 3. total.
  Near-ties on 1 are tiers: venues within `tolerance` (default 2 min, ≈ H3
  snap error) of the tier's best worst; inside a tier spread (whole minutes)
  decides, then total. Tiers keep the order transitive; don't go back to a
  pairwise tolerance compare.
- Rotation: minimax over (prior cumulative burden + this meeting). Fairness is
  judged across meetings, not per meeting.
- Time and pesos are separate objectives. Never blend them with an invented rate.

## Privacy rules (Data Privacy Act RA 10173 — users are minors)
- Inputs are user-picked LANDMARKS, not home addresses.
- Coordinates exist only in request scope. No lat/lng/address/landmark column in
  any table — reject schema changes that add one.
  ONE agreed exception (2026-10-06): `members.sealed_cell`, an H3 cell sealed
  with AES-256-GCM under a key derived from the group key K. K lives only in
  the share link's #fragment and request bodies; the server stores sha256(K),
  never K. Cleared 48 h after joining. Never return it, never log K.
- Don't log request bodies or upstream error bodies (may contain coords).
- API responses never include other members' landmarks; host options return
  `location: null`.
- Train itineraries (stations and lines per member) only from `/api/meet`,
  the single-phone planner, where one person entered every landmark
  (`MeetOptions.itineraries`, agreed 2026-10-19). Group meet never asks for
  them: a boarding station hints at where someone starts.
- Persist only aliases, venue names, and per-member minutes/pesos. Groups expire.

## Layout
- `src/lib/scoring.ts` — pure ranking + centroid/haversine. Tested.
- `src/lib/routing.ts` — `MatrixProvider` seam. Default `orsProvider`
  (OpenRouteService, OSM data; DRIVE/WALK only: it has no motorcycle profile,
  and faking one with car times was removed;
  no TRANSIT, no traffic). `googleProvider` fallback. `osrmProvider`
  (self-hosted OSRM table service; `OSRM_DRIVE_URL` / `OSRM_WALK_URL`, one
  osrm-routed per profile; a mode without a URL isn't supported).
  `ROUTING_PROVIDER` env.
- `src/lib/candidates.ts` — candidates from `data/mm-venues.json` (OSM
  snapshot, default; no network call) or live Overpass / Google Places.
  `CANDIDATE_SOURCE` env. Shortlist = one venue per H3 cell (best category),
  then smallest straight-line worst-case distance, picks ≥400 m apart.
  `foodOnly` (the "Food only" toggle, both planner and group link): cafés,
  restaurants and fast food only (`FOOD_TAGS`), from `loadFoodSnapshot()`,
  which filters BEFORE the per-cell dedupe (else a mall hides its café).
  No host options in food-only mode.
- `src/lib/landmarks.ts` + `POST /api/landmarks` — landmark search over
  `data/mm-landmarks.json` (stations, malls, schools, churches, barangay
  halls, neighbourhoods). Snapshot stores H3 cells, not coordinates. POST so
  the query never lands in access logs. `{ cell }` instead of `{ q }` returns
  the nearest landmarks (`nearbyLandmarks`, ≤6 rings ≈1.5 km) for the
  "Look on the map" finder (`src/app/pin-finder.tsx`, `pin-map.tsx`). The pin
  only finds landmarks; it must never become an origin itself (that's what
  keeps home addresses out). The browser snaps the pin to a cell.
- `scripts/fetch-{venues,landmarks,boundary}.ts` — rebuild the OSM snapshots
  (`npm run fetch:venues` etc.). Overpass mirror fallback in `scripts/overpass.ts`.
- `src/app/planner.tsx` — single-device planner UI. Nicknames stay in the
  browser; the API sees m1..mN.
- `src/app/map.tsx` — Leaflet + protomaps-leaflet. Basemap is a self-hosted
  Metro Manila PMTiles extract in `public/tiles/` (gitignored, ~60 MB,
  `npm run fetch:tiles`, needs the go-pmtiles CLI). No third-party tile
  server, so nobody outside sees which area a member is viewing. Members are
  drawn as their H3 cell; the landmarks API returns the cell outline.
  protomaps-leaflet reads Leaflet from `window.L`; load the map with
  next/dynamic, ssr:false.
- Group links: `src/lib/seal.ts` (K checks, cell sealing, member tokens),
  `src/lib/groups.ts` (create/join/status/unseal; same NOT_FOUND for a wrong
  key and a missing group), `src/app/api/groups/**` (all POST, K in the body),
  `src/app/g/[groupId]/` (page; K from `useHashParam`). Member edit tokens sit
  in localStorage, stored server-side as sha256 only. Pattern taken from
  washboard's `account-tokens.ts` / `use-hash-param.ts`.
- `src/lib/meet.ts` — the ranking pipeline shared by `/api/meet` and group meet.
  Optional `usual` (a venue id): "our usual spot" is added to the candidates
  and returned as `usual` with its rank among everything reachable, even
  outside the top five. It never changes the ranking; the UI compares it with
  the top pick. Venue search: `src/lib/venues.ts` + `POST /api/venues` over
  the raw venue snapshot, each venue tagged with its nearest landmark so
  same-named branches can be told apart ("jollibee cubao").
- UI design: `docs/design/design-notes.md` (Claude Design handover v1) and
  `docs/design/patas-tokens.css`; the live tokens are at the top of
  `src/app/globals.css`. Display font Bricolage Grotesque via next/font
  (self-hosted at build, never a runtime Google request), body system-ui.
  Member colours and hexagon badges: `src/app/member-colors.tsx` (10 slots;
  colour is never the only cue, every swatch carries an initial). Home:
  `home.tsx` asks "Who's adding the landmarks?" then shows the planner
  (`usePlanner` in `planner.tsx`) or the group-link explainer. Results are
  their own screen (`ResultsScreen` in `results.tsx`) with an Edit bar.
  Map pins that overlap are pushed out after fitBounds (`layoutPins` in
  `map.tsx`); the selected pin never moves. Use an `on` class for checked
  states, not `:has()` (an unsupported selector drops the whole rule).
- Hosting: Vercel (`sin1`) + Neon Postgres (Singapore). Every push to `main`
  deploys from GitHub; the `vercel-build` script downloads the map file
  during the build (it's gitignored). Steps in `docs/deploy.md`. `supabase/migrations/` is just the folder name; there's no
  Supabase in the stack.
- `src/lib/db.ts` — `pg` when `DATABASE_URL` is set; otherwise (dev only)
  PGlite in `.data/pglite`. Migrations: `supabase/migrations/NNNN_*.sql`,
  tracked in `schema_migrations`. Tests run the same files on in-memory PGlite.
- `src/lib/upstream-alert.ts` — when a search fails, `meet` logs stage,
  provider, mode, matrix size, elapsed ms and an error label ("timeout",
  "ORS 503"), never cells or bodies, and pings ALERT_WEBHOOK_URL (else
  FEEDBACK_WEBHOOK_URL) at most once per provider and mode per hour, counted
  in `rate_limits`. No health probe yet: GitHub Actions is blocked on billing.
- `src/lib/rate-limit.ts` — Postgres fixed-window limiter on meet/create/join
  (stores sha256 of the IP). Fails open; no database = no limit on /api/meet.
- `src/lib/rail.ts` — "Train" mode (RAIL): LRT-1, LRT-2, MRT-3 from
  `data/rail.json` (built by `scripts/fetch-rail.ts` from the hand-kept
  `data/rail-lines.json`; every figure has a source or is marked as an
  assumption). Per member and venue: the faster of walking all the way, or
  getting to a station (walk ≤30 min, or a car/tricycle ride ≤45 min =
  clear-road drive + `rideWaitMin`), half the headway, entry time, ride with
  transfers, walk ≤30 min to the venue. Only the first leg can be a ride.
  Two provider requests per search, in parallel (walking, driving). The
  station-to-venue walk is a lookup in `data/rail-walks.json`
  (`npm run fetch:rail-walks`, ~51 requests; rerun after fetch:rail or
  fetch:venues). Asking for it live was refused by ORS (error 6020, too many
  visited nodes). Host options aren't in it, so no train to them. A trip must
  ride a train (`usesTrain`): boarding and leaving at the same station is a car
  trip, not Train mode. `itinerary(matrix, i, j)` rebuilds a member's legs from
  the next-hop table (single-phone planner only, see Privacy rules). In RAIL
  mode the shortlist also gets venues beside stations (`stationVenues`).
- `src/lib/traffic.ts` — display-only rush-hour range (1.5–2× clear-road ORS
  driving times, from TomTom Metro Manila averages). Never feeds ranking.
- `src/lib/fares.ts` — stub; LTFRB fare matrices go here.
- `src/app/api/meet/route.ts` — POST endpoint, zod-validated.
- `supabase/migrations/0001_init.sql` — groups, members, meetings, burdens (no location).

## Commands
- `npm test` — node:test via --experimental-strip-types (Node ≥22.6)
- `npm run dev` — needs ORS_API_KEY in `.env.local` (or
  `ROUTING_PROVIDER=estimate` for fake straight-line times, dev only)
- `npm run smoke` — live check of candidates + routing with public landmarks
- `npm run db:migrate` / `npm run db:purge` — against `DATABASE_URL` (or local PGlite)
- `npm run feedback` — read-only feedback dashboard (`scripts/feedback-dashboard.ts`,
  `src/lib/feedback-view.ts`), 127.0.0.1:3200 only, Host header checked. Never
  deploy it: rows can hold a contact, and it has no login. Same database choice
  as db:migrate; stop `next dev` first when using local PGlite.
- `npm run screenshots` — README images via playwright-core + installed Edge,
  against a production build (`next start`), not the dev server
  (`PATAS_LOCAL_DB=1 npx next start` so group links use local PGlite; stop
  `next dev` first since both would open `.data/pglite`)
- Precompute: `node --experimental-strip-types scripts/precompute.ts --band
  … --mode DRIVE|WALK --venues data/venues.json --out data/tables/…`, with
  `ROUTING_PROVIDER=osrm` and local OSRM servers (`docs/osrm.md`; start them
  with `docker start osrm-car osrm-foot`, data in `~/osrm`). Resumable.
- `npm run promo` — 9:16 promo videos (30s and 60s cuts) via playwright-core +
  ffmpeg; content in `scripts/promo/storyboard.json`, stages cached under
  `out/promo/.build/`. Details in the header of `scripts/promo-video.ts`
- Don't run `next build` while `next dev` is running: they share `.next`
  and the dev page stops hydrating (chunk 404s).

## Provider strategy
- MVP: ORS hosted free tier + OSM snapshots. Zero infra, zero cost.
- Patas is a PLANNING tool (pick a spot ahead of time), not live navigation.
  Clear-road ORS times + the rush-hour range are the baseline and must keep
  working on their own. Traffic-aware tables (Google Routes per time band via
  precompute) are a value-add on top, never a dependency.
- ORS (HeiGIT account): base URL `https://api.heigit.org/openrouteservice`
  (`ORS_BASE_URL` overrides). 3,500 matrix elements per request. Terms forbid
  sending personal data, which is one more reason only H3 cell centres go out.
  Results are CC-BY-SA 4.0; show "© openrouteservice by HeiGIT | Data from
  OpenStreetMap" wherever ORS times appear (planner does this).
- Public Overpass is offline-only: on 2026-10-05 three mirrors returned 504s
  or took 90-200 s within the same hour. Never call it on the request path.
- Privacy upgrade: self-hosted OSRM. `osrmProvider` exists and runs locally
  (`docs/osrm.md`: 15–19 min preprocessing per profile, ~6 GiB peak, ~1.2 GiB
  per running server). For live searches it still needs a small server
  reachable from Vercel (a VPS, or a home box behind Tailscale Funnel), so
  minors' cell centres never leave our machines. Vercel can't host it.
- Don't trust OSM `opening_hours` in PH (sparse). Venue POIs are spottier than
  Google's; roads in Metro Manila are fine.
- Public Nominatim forbids autocomplete — landmark search needs Photon,
  self-hosted Nominatim, or Google Places Autocomplete.

## Known gaps / next steps (in order)
1. ORS limits learned the hard way: 3,500 elements per request, and error
   6020 (too many visited nodes) for wide many-to-many walking requests, which
   is why station walks are a prebuilt table. foot-walking was down most of
   2026-10-18 (hiking fallback). Next step is building precomputed tables
   with local OSRM, which needs gap 2 first.
2. Curated venue allowlist (school, public libraries) — neither OSM nor Google
   knows "lets students stay 4 hrs". OSM snapshot already drops
   access=private and staff canteens. This list is also `data/venues.json`,
   the input precompute needs (a few hundred to ~1,000 venues).
3. "We met here" → meetings + burdens rows, then send priorBurden (rotation).
4. RLS: the app reaches Postgres only server-side via `pg`, so tables stay
   RLS-enabled with no policies (deny-all for any non-owner role). Never ship
   database credentials to the client. Purge runs opportunistically on group create
   and via `npm run db:purge`.
5. Fares: LTFRB matrices, student discount, rail station-pair tables.
6. PH transit is the weak link: Google under-models jeepney/UV/tricycle.
   Intended upgrade is a Sakay.ph-backed `MatrixProvider` — approach their team
   once the MVP works end-to-end. Until then, label TRANSIT results as estimates.

## Conventions
- TypeScript strict. Keep scoring pure and provider-agnostic.
- `TODO(claude-code)` marks deliberate open items.
- Review before merge, every PR: `/code-review medium --fix <PR#>`, push the
  fixes, then `/code-review low --fix <PR#>`, repeated until it comes back clean
  or with only nits. Merge, or offer to, only after that, and say which passes
  ran. Never merge an unreviewed PR, even when asked to "merge". Stacked PRs:
  review each on its own branch, merge in order. (SOP since 2026-10-07, when
  reviews of #1, #2 and #4 caught an XSS in map tooltips, a member-cap race
  and a dropped `:has()` rule.)
- Neon tooling (`.claude/skills/neon*`, `.mcp.json`, read-only MCP): Patas
  uses only Neon's Postgres. Production is the `patas` project, on a different
  Neon account from the default `neonctl` sign-in, so pass that account's
  `--profile`. Its project id is in the console URL. Keep Neon ids out of
  this repo (it's public). The production
  `DATABASE_URL` is fetched per command (`docs/deploy.md`), never written to
  `.env` / `.env.local`: `db.ts` uses Postgres whenever it's set, so dev and
  scripts would hit production. Ignore the skills' "store it in `.env`" step
  and pass `--no-env-pull` to `neon link` / `neon checkout`. Don't install
  other Neon skills unless asked. Skill updates (`neon skills update`) go
  through a PR like any other change.
