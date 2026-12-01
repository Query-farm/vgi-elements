<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query the Periodic Table, Isotopes and Chemical Formula Masses in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-elements/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-elements/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-elements/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-elements?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/elements/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-elements</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

All 118 chemical elements and NIST's 3,352 isotopes as SQL tables, plus element lookups and a
chemical-formula parser that computes molar masses and mass percentages. Everything is bundled
in the worker: no network, no API key, and the same answer every time.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/elements/">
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

ATTACH 'elements' AS elements (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-elements'
);

-- Symbols of the first ten elements
SELECT z, elements.main.element_symbol(z) AS symbol
FROM range(1, 11) t(z)
ORDER BY z;

-- Name of element 118
SELECT elements.main.element_name(118) AS name;

-- Normalize symbols to names
SELECT s, elements.main.element_name(s) AS name
FROM (VALUES ('fe'), ('AU'), ('Na')) t(s)
ORDER BY s;
```

## Documentation

- **[Orchard: Query the Periodic Table, Isotopes and Chemical Formula Masses](https://query.farm/products/orchard/connectors/elements/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/elements/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (offline)
make test-sql                  # test/sql/*.test through DuckDB (stdio; TRANSPORT=launch|http)
make lint-explain              # vgi-lint metadata check, examples executed
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
