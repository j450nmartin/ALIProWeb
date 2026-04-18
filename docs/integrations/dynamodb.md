# DynamoDB / Metadata Store

## Role in the system

A key-value or document-oriented store supports:
- customer metadata
- upload correlation
- workflow state
- identity mappings

## Why it matters

This layer reduces hidden coupling and gives the workflow a stable source of truth for:
- enrichment
- reconciliation
- stage ownership
- checkpoint-aware replay
