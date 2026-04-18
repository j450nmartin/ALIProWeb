# CRM Workflow

## Flow

1. Upload is assigned a workflow identifier
2. Ticket or equivalent workflow-visible object is created or updated
3. Contact and company associations are resolved
4. Business metadata is attached
5. Status is updated as the workflow advances

## Why this matters

CRM synchronization makes the operational workflow visible to non-engineering stakeholders. It creates a durable business record of customer interactions and processing outcomes.

## Design notes

The CRM layer should reflect workflow state, not become the workflow authority itself. The technical workflow should remain independently recoverable even if CRM synchronization fails or lags.
