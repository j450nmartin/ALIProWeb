# Transformation Workflow

## Flow

1. Processing reads file and metadata
2. Workflow determines whether the input is already compliant or needs conversion
3. Spreadsheet or other input rows are normalized into a canonical record shape
4. Address and record fields are validated
5. Validation results are produced
6. Output package is prepared for downstream submission

## Key concerns

- schema drift
- template versioning
- deterministic transformation
- validation correctness
- handling partial quality issues without losing traceability

## Design notes

Transformation logic should be testable and deterministic. When records fail validation, the failure should be attributable and visible rather than silently skipped.
