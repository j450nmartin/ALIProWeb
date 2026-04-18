# AWS Systems Manager (SSM) Integration

## Role in the system

AWS Systems Manager acts as the operational control plane for ALIProWeb.

It enables secure, remote execution of commands and workflows without requiring direct access to underlying infrastructure.

## Capabilities used

### Command execution
- execute scripts or operational tasks
- run controlled admin actions against managed targets

### Automation
- structured recovery operations
- maintenance tasks
- repeatable remediation workflows

### Related services
- Parameter Store complements execution capabilities by providing configuration and secrets
- SSM provides the control-plane execution path

## API-driven operations

The system can execute SSM operations via:
- AWS SDK
- AWS CLI
- signed API requests
- mobile integrations such as iOS Shortcuts

## Example use cases

- trigger reprocessing of failed uploads
- run validation jobs on demand
- execute administrative scripts
- perform diagnostics
- trigger recovery or retry workflows

## Security model

- IAM policies control who can execute commands
- permissions can constrain which actions may run
- actions are authenticated, logged, and auditable

## Architectural impact

Operations become API-driven instead of infrastructure-driven. That enables:
- safer production operations
- better auditability
- less dependence on direct server access
