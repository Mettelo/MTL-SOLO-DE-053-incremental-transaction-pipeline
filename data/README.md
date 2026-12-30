# Data Sources and Acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


## Required dataset
**dbt Labs Jaffle Shop (fictional order transaction data)**

https://github.com/dbt-labs/jaffle-shop

## Acquisition steps
Use the Jaffle Shop README seed data / long-term dataset download links or generate using https://github.com/dbt-labs/jaffle-shop-generator. Use raw_orders.csv and optionally raw_order_items.csv only if needed. The README lists raw_orders fields and direct S3 links. Split one fixed dataset into an initial dated period and at least two successive daily/weekly batches. Clearly label batch replay as simulation; no new business records need be invented.

1. Record publisher, exact selected dataset/file/version URL and date of access before processing.
2. Preserve the source file locally in `data/raw/`; inspect the original headers and source notes. For generated sample data retain version/seed/configuration. Record file size and SHA-256 where practical.
3. Record the fixed scope/subset, data grain, field mapping and actual rows retained. Save derived or cleaned records to `data/processed/`; use relative/configurable paths.
4. Complete the [source manifest](metadata/SOURCE_MANIFEST.md) and data dictionary. If the official download changes or necessary fields are unavailable, stop and report it before using an alternative; use only documented fallback options in the brief.

## Key fields and grain
raw_orders: id, customer, ordered_at, store_id, subtotal, tax_paid, order_total. One row per order; confirm currency units from the source and preserve source values.

## Licence and attribution
Jaffle Shop repository and dbt-labs/jaffle-shop-generator publish Apache-2.0. Verify exact seed/download file terms before redistribution; retain notices for copied licensed code. Use source links and local copies by default.

For CC BY 4.0 information see https://creativecommons.org/licenses/by/4.0/. For OGL see https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/. Record any asset-specific exception and keep upstream notices if redistribution is permitted. Source-link access is used by default: this specification does not mirror raw data, and does not give permission to redistribute files beyond their upstream licences. No personal/confidential data may be added; no re-identification. Keep business context clearly labelled as fictional.

## Data handling
Do not commit bulk source data, model weights, secrets or personal information. Record acquisition and transformation commands. Preserve source codes and note missingness, revisions, measurement definition, sampling and limitations. A small derived aggregate may be included if licence and privacy checks permit it.


## Source freeze and data quality checkpoint
Read [source register](SOURCE_REGISTER.md) before acquisition. Record exact URI/version, bytes/hash, file/member name, observed schema/rows and licence notices. Complete field mapping and freeze project scope before analysis. No raw files are bundled by this master.


## Practical first steps

Follow the [main README's dataset instructions](../README.md#2-start-here-get-the-data) and the [guided walkthrough](../project/GETTING_STARTED.md#milestone-1--first-working-session-3090-minutes-excluding-large-downloadsinstallation) for the exact publisher navigation, file selection and first inspection. Record observed source version before work. Provider-listed links may change; large downloads have not been executed as part of this specification update.
