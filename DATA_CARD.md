# Dataset Card: Crawler Metadata Samples

## Summary

This is a small synthetic dataset created to demonstrate the shape of outputs
from web-scraping and data-pipeline projects. It is not a mirror of any website
and contains no real person, account, or copyrighted source text.

## Contents

- `articles.jsonl`: article metadata and crawl status examples
- `books.jsonl`: book catalog metadata examples
- `games.jsonl`: game catalog metadata examples
- `titles.jsonl`: film/show catalog metadata examples

## Intended use

Use these files to inspect schema design, validation, deduplication keys, and
downstream ETL examples. They are suitable for demos and tests, not for
training or production analytics about real sources.

## Collection and processing

The rows were authored as synthetic examples. No requests were made to collect
the rows in this package. The associated private projects use pagination,
retry/backoff, rate limiting, checkpointing, SQLite WAL storage, and structured
exports when the operator has permission to crawl a source.

## Limitations

The examples are intentionally tiny and synthetic. They do not represent the
quality, distribution, availability, or legal status of any real website's
content.

## License

See `DATA_LICENSE.md`. Code and documentation are covered separately by
`LICENSE.md`.
