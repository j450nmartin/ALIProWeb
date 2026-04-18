# Failure and Retry Workflow

## Expected failure classes

- malformed upload
- invalid template
- unresolved customer identity
- validation failure
- CRM write failure
- downstream DBMS rejection
- timeout or transport interruption

## Recommended handling pattern

1. Fail loudly and visibly
2. Preserve the original artifact
3. Record the failing stage
4. Provide operator-readable reason codes
5. Support replay from a safe checkpoint

## Remote execution via Systems Manager

Operational tasks can be executed via AWS Systems Manager to:
- replay failed workflows
- trigger manual processing steps
- run diagnostics
- perform targeted recovery actions

## Mobile operations

Approved operators can execute predefined actions via iOS Shortcuts or similar tools using signed AWS requests. This reduces dependence on workstation access while preserving authentication, authorization, and auditability.

## Design notes

Retries should be intentional. Safe retry usually depends on:
- whether the stage is idempotent
- whether downstream side effects already occurred
- whether replay should begin from the start or from a checkpoint
