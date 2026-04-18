# AWS CloudFormation Integration

## Role in the system

AWS CloudFormation provides the infrastructure-as-code layer for ALIProWeb.

Rather than maintaining the stack manually, the platform infrastructure is defined and updated through CloudFormation stack definitions.

## Responsibilities

- provision platform resources consistently
- apply controlled infrastructure updates
- support repeatable environment creation
- reduce configuration drift across environments

## Architectural value

CloudFormation strengthens the system in several ways:

- infrastructure becomes versionable
- stack changes become reviewable
- environments become more reproducible
- operational knowledge is less dependent on manual console state

## Relationship to other components

CloudFormation works alongside:

- **Parameter Store** for runtime configuration and secrets
- **Systems Manager** for operational control and administration
- **EC2 / containers** and other AWS services as provisioned stack resources

## Design considerations

- keep templates modular where practical
- avoid embedding secrets directly in stack definitions
- align stack boundaries with ownership and deployment needs
- distinguish clearly between infrastructure provisioning and runtime operations
