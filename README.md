# Python Web Scraping & Data Pipeline Portfolio

This portfolio package demonstrates production-style Python crawlers and data
pipelines for authorized, public, or licensed sources.

## What this demonstrates

- Pagination, retries, backoff, rate limiting, and resumable progress
- HTML and SvelteKit data extraction
- SQLite storage with WAL mode, deduplication, and queue tracking
- Validation, scoring, classification, and structured exports
- JSONL, CSV, Parquet-ready schemas, and SQLite delivery
- Testable crawler components and operational status reporting

The original local projects processed five domain-specific datasets totaling
286,954 stored records. This public package contains only synthetic examples;
it does not redistribute the original crawl databases or full source content.

## Package layout

```text
public_portfolio/
├── README.md
├── DATA_CARD.md
├── DATA_LICENSE.md
├── LICENSE.md
├── schema/
│   ├── article.schema.json
│   ├── book.schema.json
│   └── common-fields.md
└── sample_data/
    ├── articles.jsonl
    ├── books.jsonl
    ├── games.jsonl
    └── titles.jsonl
```

## Safe publishing policy

Do not add cookies, credentials, private identifiers, raw SQLite databases,
downloaded ebooks, videos, full copyrighted text, or content collected without
permission. Replace samples with licensed or synthetic data when redistribution
rights are unclear. Follow each source's terms, robots policy, and applicable
law.

## Related implementation

The complete crawler implementations remain in the private working folder.
For a public code repository, copy only reviewed source files and tests after
removing all secrets and local state.

## Suggested portfolio description

Built resilient Python web-scraping pipelines that transform paginated web
data into validated JSONL/CSV/SQLite outputs. Implemented retries, rate limits,
resume checkpoints, deduplication, schema validation, scoring, and automated
tests. The private development projects processed 286K+ stored records across
five domains; this public package contains safe synthetic examples.
