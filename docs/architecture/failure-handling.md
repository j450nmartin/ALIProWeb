# Failure Handling Deep Dive

## Philosophy

Failures are expected and designed for. The system should prioritize:
- visibility
- replayability
- deterministic recovery
- understandable state transitions

The goal is not to eliminate all failures. The goal is to make failures detectable, diagnosable, and recoverable.

## Failure categories

### 1. Ingestion failures
Examples:
- malformed request envelopes
- unsupported file types
- failed uploads
- duplicate artifact submission

Handling patterns:
- reject invalid envelopes early
- preserve request metadata where possible
- return operator- or customer-readable feedback
- avoid partially accepted uploads without durable evidence

### 2. Transformation failures
Examples:
- schema mismatch
- missing required fields
- address formatting issues
- template version mismatch

Handling patterns:
- generate validation reports
- track record-level failure reasons
- avoid silent row drops
- preserve enough context to support correction and replay

### 3. Integration failures
Examples:
- CRM write failures
- business-system API errors
- downstream DBMS rejection
- secret retrieval failure

Handling patterns:
- isolate side effects
- mark workflow stage precisely
- retry only where semantics allow
- preserve input and intermediate evidence

### 4. Operational failures
Examples:
- execution timeout
- infrastructure interruption
- command failure during replay
- invalid operator action

Handling patterns:
- prefer controlled Systems Manager execution
- keep execution logs
- surface outcome to operator
- support bounded remediation rather than ad hoc shell recovery

## Replay model

Workflows are replayable when:
- original data is preserved
- state transitions are recorded
- stage ownership is explicit
- side effects are idempotent or compensatable

Replay does not always mean "start from the beginning." In many cases, the correct replay strategy is:
- rerun a single transformation stage
- retry a failed integration call
- resubmit from a packaging checkpoint
- run a diagnostic first, then replay deliberately

## Observability requirements

Failures should be surfaced through:
- logs
- workflow state
- operator notifications
- business-visible records where appropriate

The objective is that an operator can answer:
- what failed
- where it failed
- whether downstream side effects occurred
- whether it is safe to replay
- who initiated any recovery action

## Outcome

A strong failure model makes the system:
- safer to operate
- easier to support
- more trustworthy to customers
- more resilient in real production conditions
