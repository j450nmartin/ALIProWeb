# Design Discussion Notes

## Why a durable intake boundary?
Because it separates customer interaction from downstream complexity and supports replay.

## Why hybrid compute?
Because not all workloads share the same runtime shape or operational requirements.

## Why Parameter Store?
Because configuration and secrets should not live in code.

## Why Systems Manager?
Because operator actions should be authenticated, logged, and API-driven rather than dependent on informal host access.

## Why CRM visibility?
Because workflow state often needs to be understood by non-engineering stakeholders.

## Why CloudFormation?
Because the platform itself should be reproducible, reviewable, and less dependent on manual infrastructure changes.
