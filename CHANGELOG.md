# Changelog

All notable changes to this project are documented here.

## 0.3.1 (2026-11-29)

- Docker image: the `vgi` user gets a writable home (`/home/vgi`, `HOME` set explicitly) instead of
  the root-owned `/app`. The worker writes state under `$HOME/.local`, so every query in the
  published image failed with `PermissionError: '/app/.local'` (Orchard hosted mode included).
  The image still runs as the non-root `vgi` user.

## 0.3.0 (2026-11-25)

- Speaks VGI protocol 3.4: require vgi-python `>=0.55.2,<0.56`; uv.lock re-locked. This release
  needs Haybarn 2.0.1 (or stock DuckDB 2.0 with `INSTALL vgi FROM query_farm`): Haybarn 2.0.0
  loads a 3.3 `vgi` extension that cannot attach it.
- SQL tests run on haybarn-unittest 2.0.1rc3.
- `serve` extra is `vgi-python[http,oauth]`; the Docker image installs it, so the image runs in
  Orchard hosted mode (`VGI_ORCHARD_HOSTED=1` with VGI_JWT_ISSUER, VGI_JWT_AUDIENCE,
  VGI_JWT_JWKS_URI and VGI_SIGNING_KEY). The HEALTHCHECK uses `HEAD /health`, which stays
  anonymous in hosted mode.

## 0.2.2 (2026-11-16)

- Move to Python 3.14: `requires-python >=3.14`, CI, the Docker image and lint tooling target 3.14.
- CI runs the SQL tests through the starter's `ci/run-integration.sh` over stdio, launch and HTTP.

## [Unreleased]

## 0.2.1 (2026-11-16)

- Bump vgi-python to 0.52.2.
- Composed example queries that join the worker's functions and tables (knockout top scorers,
  ground first-innings averages, powerplay batting beside the league table), published on the
  schema and on the driving function, plus two composed agent tasks with exact-compare graders.

## [0.2.0]

- Port to VGI protocol 3.3 (vgi-python 0.51.0); requires the current VGI DuckDB extension
  (3.2 extensions are incompatible). Catalog linted with vgi-lint-check 2.5.0.

## [0.1.0]

- Initial release on VGI protocol 3.2 (vgi-python 0.50) with vgi-lint-check 2.2.0.
- Cricsheet (ODC-By 1.0) history for 32 competitions: matches, innings totals, batting
  and bowling cards, ball-by-ball deliveries, computed league tables with net run rate,
  and season or all-time batting and bowling aggregates, plus the people and venue
  registers.
- ESPN live data: the scorepanel, league schedules, in-play batting and bowling cards,
  and ball-by-ball commentary.
- Official ICC team and player rankings for every format.
- Official ECB tournaments, fixtures, and standings with bonus points and net run rate.
- Polite HTTP client: honest User-Agent, bounded retries honoring `Retry-After`,
  per-source in-process caching, and a revalidating disk cache for Cricsheet archives.
