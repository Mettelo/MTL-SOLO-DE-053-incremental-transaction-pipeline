# Data and resource register

**S1:** dbt Labs Jaffle Shop (fictional order transaction data)

**Publisher landing page:** https://github.com/dbt-labs/jaffle-shop

**Verified resource locator / file instructions:** https://github.com/dbt-labs/jaffle-shop/blob/main/README.md and https://github.com/dbt-labs/jaffle-shop-generator — source file/seed/generator. Record exact asset license/attribution; generator Apache-2.0 is not blanket permission for every file.

**Published rights/attribution:** Jaffle Shop repository and dbt-labs/jaffle-shop-generator publish Apache-2.0. Verify exact seed/download file terms before redistribution; retain notices for copied licensed code. Use source links and local copies by default.

**Required input / bounded scope:** One orders fact, three chronological non-overlapping batches from the existing Jaffle Shop order data, one replay, one controlled duplicate/invalid fixture. No requirement for multi-table warehouse.

Use the Jaffle Shop README seed data / long-term dataset download links or generate using https://github.com/dbt-labs/jaffle-shop-generator. Use raw_orders.csv and optionally raw_order_items.csv only if needed. The README lists raw_orders fields and direct S3 links. Split one fixed dataset into an initial dated period and at least two successive daily/weekly batches. Clearly label batch replay as simulation; no new business records need be invented.

## Acquisition control
Master documentation records publisher/resource information, not validation of local bytes. Participant must record resolved file URL or repository revision, actual file size, SHA-256 (archive and extracted member(s) where applicable), retrieval UTC date, encoding/schema, row count, dates, license notice, credit, source selection, and any conflicting terms in [source manifest](metadata/SOURCE_MANIFEST.md). Generated datasets require seed/version and generated file hashes. Use the actual verified upstream terms; do not redistribute if unclear. Third-party licence does not imply endorsement. Raw files should remain local or sourced directly; do not bundle without file-specific licence review.

## Change control
Unexpected source schema, changed bytes or licensing uncertainty: stop, document source/version change and affected outputs; use only stated fallback or obtain approval. No unsupported datasets. Test fixtures may be authored for logic checks and must be labelled; never represent them as observed source rows.

No paid data source is required. Internet may be needed for initial download. Exact source files, permissions and local execution are not yet certified by this register.