# Overview

ALIProWeb supports the ingestion, validation, transformation, tracking, and submission of PS/ALI updates. The platform bridges customer-facing submission workflows with business systems and the downstream ALI DBMS.

## Core capabilities

- secure portal and API-based intake
- durable file staging
- transformation from spreadsheet inputs into compliant output formats
- validation and normalization of customer and location data
- CRM-backed workflow visibility
- downstream DBMS submission and result handling
- centralized configuration and secret management via AWS Systems Manager Parameter Store
- secure remote administration via AWS Systems Manager
- hybrid compute using serverless execution and EC2-based containerized workloads

## Architectural posture

The platform is best modeled as a distributed workflow system with:
- a durable intake boundary
- stateless processing where appropriate
- controlled use of persistent or long-running compute
- explicit business-system side effects
- an authoritative system-of-record handoff
- strong operational visibility and replay support

## Reading guide

For a high-level narrative, start with:
- `docs/narrative/architecture-narrative.md`

For the system model, see:
- `docs/architecture/system-context.md`
- `docs/architecture/component-design.md`
- `docs/architecture/data-flow.md`

For operating patterns, see:
- `docs/workflows/*`
- `docs/architecture/failure-handling.md`

For workload placement, see:
- `docs/architecture/workload-decision-matrix.md`


## Infrastructure management

The stack is maintained using **AWS CloudFormation**, which provides a repeatable and versioned way to define the underlying infrastructure. This strengthens the system story by showing that not just the application workflows, but also the platform itself, is managed through controlled change.


## Standards context

The platform operates within a standards-driven environment shaped by NENA expectations for location-data formatting, validation, and interoperability. This adds an external correctness constraint beyond normal application behavior.
