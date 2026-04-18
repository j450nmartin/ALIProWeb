# Downstream DBMS Integration

## Role in the system

This is the most operationally critical integration because it is the handoff to the authoritative ALI database workflow.

## Responsibilities

- submit validated changes
- collect response artifacts
- surface rejections and corrections
- support reconciliation

## Design emphasis

The submission boundary should be:
- durable
- observable
- explicit about response state
- safe to retry only when semantics support retry
