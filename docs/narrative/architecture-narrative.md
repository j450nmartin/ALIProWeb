# Architecture Narrative

ALIProWeb is a useful case study because it is fundamentally a workflow-heavy distributed system. Its value is not merely that a customer can upload a file. Its value is that the platform can accept messy real-world data, normalize it, track it, and deliver it to the authoritative downstream system with meaningful reporting and auditability.

A strong mental model is:

- durable intake
- staged workflow processing
- business-visible workflow objects
- authoritative downstream handoff
- observable failure modes
- centralized runtime configuration
- API-driven operational control

## Why the durable boundary matters

Using object storage as the durable first stop after submission decouples customer interaction from processing. That means:
- the intake surface can respond cleanly
- downstream failures do not erase evidence of what was submitted
- operators have a reliable replay point
- the workflow has a natural evidence trail

## Why the workflow is the product

The platform is not just a place to upload files. The value is in:
- validating the submission
- transforming it correctly
- moving it through surrounding business systems
- delivering it to the downstream DBMS
- reporting outcomes in a way people can act on

That makes reliability, traceability, and intelligible failure handling first-class requirements.

## Why the compute model is hybrid

A pure serverless story is attractive, but real systems usually have workloads that do not fit one execution model. Some tasks are short, stateless, and event-driven; others are batch-oriented, long-running, or integration-heavy.

That is why the architecture benefits from:
- serverless execution for short-lived event-driven work
- EC2 + containers for controlled long-running or resource-sensitive work
- Systems Manager for operator-triggered recovery and diagnostics

This is not architectural inconsistency. It is workload-appropriate execution.

## Why Systems Manager matters

The administrative model becomes stronger when operational actions are treated as control-plane actions rather than informal infrastructure access. Using Systems Manager for replay, diagnostics, and recovery moves the system toward:
- safer operations
- logged and attributable administrative behavior
- consistent execution patterns
- support for mobile or remote operational actions

## Why Parameter Store matters

Separating code from configuration and secrets is a foundational operating practice. Parameter Store supports:
- secure runtime configuration
- environment isolation
- easier secret rotation
- fewer opportunities for accidental credential leakage

## What makes this system interesting

This system looks modest at first glance, but it includes many of the concerns that define production engineering:
- asynchronous workflow management
- transformation correctness
- boundary design
- operational supportability
- regulated or sensitive data handling
- multi-system coordination

That combination makes it a strong example of practical systems thinking.


## Why CloudFormation matters

A system like this is stronger when the infrastructure is also treated as part of the design rather than as a manually maintained backdrop. Using **AWS CloudFormation** means the stack itself can be provisioned and updated through versioned infrastructure definitions. That improves repeatability, reduces drift, and makes the overall platform story more credible from an operational standpoint.
