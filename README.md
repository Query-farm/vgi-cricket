<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Cricket Matches, Scorecards, Ball-by-Ball Data and ICC Rankings in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-cricket/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-cricket/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-cricket/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-cricket?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/cricket/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-cricket</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Cricket matches, scorecards, ball-by-ball data, standings, and ICC rankings as ordinary
DuckDB tables. The worker fetches data on demand from four public sources:
[Cricsheet](https://cricsheet.org) ball-by-ball archives (ODC-By 1.0), ESPN's cricket site
API for live and upcoming matches, the ICC rankings feed, and the ECB PulseLive API for
official English fixtures and tables. It needs no credentials and does not rehost or
redistribute any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/cricket/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'cricket' AS cricket (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-cricket@v0.3.1 vgi-cricket'
);

-- The static competition catalogue includes the IPL.
SELECT count(*) FILTER (WHERE competition = 'ipl') = 1 AS has_ipl
FROM cricket.main.competitions;

-- Royal Challengers Bengaluru won the IPL 2026 final by 5 wickets.
SELECT winner, win_by_wickets
FROM cricket.main.matches('ipl', season := '2026')
WHERE match_id = 1535465;

-- ICC Test team rankings have ranked teams.
SELECT count(*) >= 9 AS populated FROM cricket.main.team_rankings('test');
```

## Documentation

- **[Orchard: Cricket Matches, Scorecards, Ball-by-Ball Data and ICC Rankings](https://query.farm/products/orchard/connectors/cricket/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/cricket/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
