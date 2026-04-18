# Sample iOS Shortcut → SSM Request Pattern

This example is illustrative and intentionally omits real identifiers, secrets, and production details.

## Concept

1. iOS Shortcut collects operator intent
2. Shortcut calls an approved API endpoint or signed AWS request flow
3. Backend authorizes the operator action
4. AWS Systems Manager executes a predefined command or runbook
5. Result is returned to the operator or logged to an operations channel

## Example actions

- replay failed upload
- trigger retry workflow
- run diagnostics
- fetch workflow status

## Security notes

- use signed requests
- constrain IAM scope tightly
- prefer predefined commands or documents over arbitrary shell input
- log every invocation
