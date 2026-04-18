# System Context

## External actors

### Customer organizations
Submit PS/ALI updates and migrations through the portal or Web API.

### Customer administrators / operators
Prepare files, review results, correct return or error files, and submit follow-up changes.

### Internal support / operations
Monitor failures, troubleshoot workflows, reconcile submissions, and perform controlled recovery actions.

### Mobile or remote operators
Trigger approved operational actions through authenticated tools such as iOS Shortcuts, API-backed controls, or signed AWS request flows.

### Downstream ALI database administrator / DBMS
Receives formatted updates, processes them, and returns confirmation, rejection, or correction artifacts.

## Core systems

### ALIProWeb Portal / Web API
Primary user-facing entry point for uploads, workflow visibility, and controlled administrative interaction.

### Identity provider
Authenticates users and anchors requests to customer identity and authorization scope.

### Object storage
Provides the durable ingress boundary and staging point for inbound and outbound artifacts.

### Processing layer
Validates, enriches, transforms, classifies, and routes workflow actions.

### EC2 / container runtime
Hosts long-running, batch-oriented, or integration-heavy workloads that are not ideal fits for short-lived serverless execution.

### CRM
Tracks workflow execution in a business-visible system of record.

### Accounting / business systems
Align operational activity with account, billing, or customer-management context.

### AWS IAM
Provides authorization and permission control across services, operators, and workloads.

### AWS Systems Manager Parameter Store
Provides centralized runtime configuration and secret management.

### AWS IAM
Provides authorization and permission control across services, operators, and workloads.

### AWS Systems Manager
Provides secure command execution, automation, and operator-driven administration.

### AWS CodeCommit
Provides source control for proprietary application code.

### AWS CloudFormation
Provides infrastructure-as-code management for stack provisioning and controlled updates.

### ALI DBMS
The authoritative downstream destination for compliant updates.

## Architectural concerns

- correctness of transformed location records
- resilience to malformed input
- traceable handoffs between stages
- operator visibility into failures
- secure handling of sensitive location data
- safe workload placement across hybrid compute environments
- avoiding direct infrastructure access for routine administration


## Additional architectural concern

- controlled infrastructure evolution through infrastructure-as-code rather than manual stack maintenance
