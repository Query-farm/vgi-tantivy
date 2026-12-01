<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">BM25 Full-Text Search with Stemming & Tokenization in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tantivy/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-tantivy/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tantivy/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tantivy?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tantivy/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tantivy</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (Rust, a compiled binary) that brings
**full-text search** — BM25 relevance ranking — plus **tokenization** and
**Snowball stemming** to DuckDB / SQL over Apache Arrow, powered by the
[tantivy](https://github.com/quickwit-oss/tantivy) search engine. DuckDB launches
the worker and talks to it over Arrow IPC; the functions appear under the catalog
`tantivy`, schema `main`.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tantivy/">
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

ATTACH 'tantivy' AS tantivy (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-tantivy'
);

-- Rank a small JSON corpus by BM25 relevance to a query, best score first.
SELECT doc_id, score
FROM tantivy.main.bm25_search(
  '["the cat sat","dogs bark","stock crash"]',
  'cat'
)
ORDER BY score DESC, doc_id;

-- Compute the ad-hoc BM25 score of a single document against a query.
SELECT tantivy.main.bm25_score('the cat sat on the mat', 'cat') AS score;

-- Tokenize text into lowercased word tokens (no stemming).
SELECT tantivy.main.tokenize('Running quickly, CATS!') AS tokens;
```

## Documentation

- **[Orchard: BM25 Full-Text Search with Stemming & Tokenization](https://query.farm/products/orchard/connectors/tantivy/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tantivy/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
