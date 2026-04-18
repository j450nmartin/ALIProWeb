# Security Model

## Security goals

- strong authentication
- least-privilege access
- encrypted transport and storage
- traceable operator activity
- controlled handling of sensitive customer and location data
- minimized dependence on direct host access

## Baseline controls

- identity-backed access through Cognito or equivalent identity services
- scoped IAM permissions for services, functions, and operators
- separation of metadata from sensitive payload content where practical
- durable audit logging for operational and administrative actions
- explicit handling and review of return or error files containing sensitive fields

## Secrets Management

Secrets and sensitive configuration are managed using **AWS Systems Manager Parameter Store**.

### What is stored
- API credentials for third-party systems
- DBMS connection or endpoint values
- environment-specific configuration
- secure operational parameters and toggles where appropriate

### Controls
- encrypted parameters protected through KMS-backed mechanisms
- IAM-based access policies per service or function
- no secrets stored in source code or documentation
- runtime retrieval by processing components

### Why this matters
This approach:
- reduces risk of credential leakage
- supports secure rotation of secrets
- keeps development, test, and production environments isolated
- aligns with cloud-native security practices

## Operational Administration Controls

Operational execution is mediated through **AWS Systems Manager (SSM)**.

### Control principles
- only approved operators and services can invoke commands
- permissions should constrain which actions may run and against which resources
- execution history should be logged for auditability
- mobile or API-driven execution should use authenticated, signed requests
- direct server access should be minimized in favor of controlled control-plane operations

### Why this matters
This supports:
- safer production operations
- auditable administrative behavior
- reduced reliance on ad hoc shell access
- more consistent recovery and remediation flows

## Hybrid compute implications

Because the system spans serverless and EC2-based compute:
- permissions must be explicit across both environments
- secrets retrieval paths should be consistent
- observability and audit behavior should not depend on runtime type
- operational execution should remain standardized even when workloads differ


## Infrastructure Change Control

Because the stack is maintained through **AWS CloudFormation**, infrastructure changes can be reviewed, versioned, and applied through a controlled mechanism rather than through ad hoc console edits.

This supports:
- reduced configuration drift
- more consistent environment provisioning
- better traceability for infrastructure changes
- clearer separation between infrastructure definition and runtime operations


## IAM and Authorization

AWS IAM is the primary authorization mechanism across the platform.

It governs:

- runtime permissions for serverless and EC2 workloads  
- operator permissions for Systems Manager actions  
- access to Parameter Store secrets  
- deployment permissions for CloudFormation  
- repository access for CodeCommit  

IAM ensures that all access is:

- explicitly granted  
- scoped to least privilege  
- auditable and traceable  
