# AWS Systems Manager Parameter Store Integration

## Role in the system

AWS Systems Manager Parameter Store acts as the central configuration and secret management system for ALIProWeb.

## Usage

The platform retrieves the following at runtime:
- third-party API credentials
- DBMS endpoints and configuration values
- environment-specific settings
- secure operational parameters

## Access model

- IAM policies restrict which components can access which parameters
- parameters can be encrypted using KMS-backed protection
- secure strings are used for sensitive values
- non-secret configuration can be stored separately from secure parameters

## Benefits

- eliminates hardcoded secrets
- supports safe secret rotation
- enables consistent configuration across environments
- simplifies deployment and scaling

## Architectural impact

Parameter Store introduces a clean configuration boundary that decouples:
- code
- environment
- secrets
