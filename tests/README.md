# Validation tests

Implement or document checks with expected results, actual results and evidence paths:
- Order IDs are unique/non-null and timestamp parsing failures visible.
- Same batch replay introduces no duplicate orders or inflated totals.
- Incremental result matches full rebuild for identical source slices.
- Local setup and test commands work without paid infrastructure; source batch manifest recorded.