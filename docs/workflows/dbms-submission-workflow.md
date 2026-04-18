# DBMS Submission Workflow

## Flow

1. Validated output is packaged
2. Submission is sent to the downstream ALI DBMS
3. Response or error artifacts are collected
4. Workflow state is updated
5. Customer-visible results and operator alerts are generated

## Key concerns

- retry safety
- response parsing
- reconciliation of partial failures
- preservation of evidentiary artifacts
- clear separation between "submitted", "accepted", and "completed"

## Design notes

This boundary should be treated with special care because it determines whether changes reach the system of record. It should be durable, observable, and safe to replay only when semantics support replay.
