# EC2 and Container Runtime

## Role in the system

EC2 provides the compute foundation for workloads that are not well-suited to purely serverless execution.

## Typical use cases

- long-running processing jobs
- batch workflows
- integration services
- containerized application components
- resource-intensive transformation work

## Containerization

Workloads are deployed using containers to support:
- consistent runtime environments
- easier version management
- isolation between components
- more predictable deployment behavior

## Integration with Systems Manager

EC2 instances are managed through AWS Systems Manager, enabling:
- remote command execution
- operational automation
- secure administration without routine SSH dependence

## Architectural impact

This introduces a hybrid compute model:
- serverless for event-driven bounded workloads
- EC2 + containers for controlled long-running execution

That balance reflects real production workload tradeoffs rather than tool preference.
