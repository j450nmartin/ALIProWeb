# Component Design

## Portal / API Layer

Responsible for:
- authenticated submission
- request validation
- upload initiation
- result and status visibility
- controlled operator-facing actions

This layer should stay focused on interaction management and avoid owning downstream workflow complexity directly.

## Identity Layer

Responsible for:
- authenticating users
- issuing and validating identity tokens
- determining customer/account context
- constraining permissions for upload and administration actions

Identity is not just an access-control concern here; it is also a core source of contextual enrichment for downstream processing.

## Ingestion Layer

Provides:
- durable storage of inbound uploads
- durable storage of outbound return artifacts
- clean separation between intake and processing
- evidence trail for received files

A durable ingestion boundary is central to replayability and failure recovery.

## Processing Layer

Responsible for:
- file classification
- workflow routing
- validation
- record transformation
- enrichment
- side-effect coordination

This layer is best treated as orchestration and business logic, not as a generic file mover.

## Compute Layer

The system uses a hybrid compute model.

### Serverless Functions
Used for:
- event-driven triggers
- short-lived processing tasks
- lightweight validation and routing
- bounded transformation tasks

These are useful where workloads are stateless and benefit from elastic scaling.

### EC2 + Containerized Workloads
Used for:
- long-running jobs
- batch workflows
- integration services
- specialized processing tasks
- workloads that need more predictable CPU or memory allocation

Containers provide consistent runtime environments and versionable deployment units; EC2 provides controlled compute resources and operational predictability.

### Workload selection principle
The design should not force every workload into serverless execution. Instead, the execution model should be chosen based on workload shape, runtime characteristics, recovery needs, and operational complexity.

## CRM Integration Layer

Responsible for:
- creation or update of workflow-visible business records
- ticket association
- customer-context linkage
- lifecycle-state visibility to non-engineering stakeholders

This layer helps translate technical workflow state into business-observable state.

## Business Integration Layer

Responsible for:
- aligning operational actions with business/accounting systems
- preserving customer/account context
- supporting downstream commercial or administrative workflows

## Configuration & Secrets Layer

Uses AWS Systems Manager Parameter Store to provide:
- runtime configuration to processing components
- secure secret retrieval
- environment-specific overrides
- separation between code and secrets

### Interaction pattern
1. Processing component starts
2. Retrieves required parameters such as API credentials, endpoints, and configuration values
3. Caches values for the execution scope where sensible
4. Uses retrieved values for downstream integrations

### Design considerations
- minimize repeated retrieval calls
- enforce least-privilege IAM access
- separate secure and non-secure parameters
- keep environment-specific values out of code

## Operational Control Layer

Uses AWS Systems Manager (SSM) to enable:
- remote execution of commands
- administrative workflow triggers
- diagnostics
- replay or recovery actions

### Interaction pattern
1. Operator or system triggers an action via API, CLI, or mobile tooling
2. Authenticated request is sent through approved AWS control-plane paths
3. Systems Manager executes the command, document, or automation
4. Results are logged and surfaced for operator review

### Design considerations
- prefer controlled, predefined actions over arbitrary shell behavior
- enforce strict IAM permissions
- make actions idempotent where possible
- log all executions for auditability
- minimize need for direct host access

## DBMS Integration Layer

Responsible for:
- packaging compliant output
- performing downstream submission
- receiving confirmation or rejection artifacts
- feeding response state back into the workflow

This is the most operationally sensitive boundary in the system because it determines whether customer changes reach the authoritative downstream database.

## Observability Layer

Responsible for:
- structured logs
- workflow-state visibility
- alerting
- operator-facing status and failure signals

Observability should be designed into each stage rather than bolted on after the fact.


## Infrastructure Management Layer

The platform infrastructure is maintained using **AWS CloudFormation**.

### Responsibilities

- define infrastructure as code
- provision and update stack resources consistently
- support environment parity across development, test, and production
- reduce manual configuration drift

### Design considerations

- infrastructure changes should be versioned and reviewable
- stack boundaries should align with operational ownership
- sensitive values should remain externalized rather than embedded in templates
- CloudFormation should complement, not replace, runtime operational controls such as Systems Manager


## Authorization Layer

AWS Identity and Access Management (IAM) defines which users, operators, services, and workloads are permitted to perform specific actions within the platform.

### Responsibilities

- control service-to-service access  
- constrain operator administrative actions  
- govern access to Parameter Store secrets and configuration  
- control CloudFormation and deployment permissions  
- scope Systems Manager execution privileges  

### Design considerations

- apply least-privilege access  
- separate runtime roles from administrative roles  
- constrain sensitive actions to narrowly scoped policies  
- ensure permissions align with operational boundaries and ownership  
