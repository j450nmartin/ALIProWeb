# Workload Decision Matrix

This matrix explains when ALIProWeb should use serverless execution, EC2-based container workloads, or AWS Systems Manager initiated operations.

## Decision Table

| Workload type | Preferred execution model | Why |
|---|---|---|
| File-arrival trigger | Serverless | Fast startup, event-driven, low operational overhead |
| Lightweight validation | Serverless | Stateless, scalable, easy to parallelize |
| Short data transformation tasks | Serverless | Good fit for bounded runtime and elastic execution |
| Long-running batch processing | EC2 + containers | Better control over runtime duration and resource allocation |
| Resource-intensive transformation | EC2 + containers | More predictable CPU and memory sizing |
| Persistent integration worker | EC2 + containers | Better fit for continuously running services |
| Retry / replay of failed workflow | Systems Manager | Controlled operator-triggered execution with auditability |
| Diagnostics and support actions | Systems Manager | Secure remote administration without direct shell access |
| Maintenance / remediation task | Systems Manager | Repeatable, approved control-plane operation |
| Secret and runtime config retrieval | Parameter Store | Separation of code from secrets and environment config |

## Practical Selection Rules

### Choose Serverless when:
- the workload is event-driven
- runtime is short-lived and bounded
- the task is stateless
- horizontal scaling is desirable

### Choose EC2 + Containers when:
- the workload is long-running
- the task needs more predictable resource allocation
- a service must remain available continuously
- the execution pattern is batch-oriented or integration-heavy

### Choose Systems Manager when:
- an operator needs to trigger a task manually
- the action is administrative, diagnostic, or recovery-oriented
- audited command execution is required
- direct infrastructure access should be avoided

## Architectural Guidance

The goal is not to force every task into one model. The goal is to pick the simplest model that matches the workload while preserving:
- reliability
- auditability
- security
- operational clarity


## Related platform concern

Infrastructure provisioning and stack updates are handled separately through **CloudFormation**. That concern is adjacent to workload placement: the execution model determines where workloads run, while CloudFormation defines and maintains the infrastructure that supports those workloads.
