# Data Flow

## Primary data path

1. **Customer authenticates**
   - User identity is established and scoped to the appropriate customer/account context.

2. **Upload is submitted**
   - Customer submits a `.DAT`, spreadsheet, or other approved workflow artifact through the portal or API.

3. **Artifact lands in durable storage**
   - File is written to object storage before downstream processing begins.

4. **Metadata is correlated**
   - Request metadata, customer context, and workflow identifiers are attached or resolved.

5. **Workflow is classified**
   - Processing determines whether the artifact is an update, migration, correction, or other supported workflow type.

6. **Content is validated and transformed**
   - Input is normalized into a canonical or compliant downstream representation.
   - Validation issues are recorded.

7. **Business-visible workflow state is updated**
   - CRM and related systems are updated so that workflow progress is observable outside engineering operations.

8. **Submission occurs**
   - Validated output is sent to the downstream ALI DBMS.

9. **Results are collected**
   - Return files, confirmations, rejections, or other downstream artifacts are captured.

10. **Workflow is reconciled**
   - Final status is surfaced to operators and, where appropriate, to customers.

## Administrative data path

1. **Operator triggers action**
   - Operator uses an approved path such as an internal UI, signed API call, CLI action, or mobile shortcut.

2. **Action is authenticated and authorized**
   - Identity and permissions are validated.

3. **Systems Manager executes action**
   - Command or automation runs through AWS Systems Manager rather than through direct infrastructure access.

4. **Execution result is captured**
   - Logs, outcome status, and follow-up actions are recorded.

5. **Workflow state is updated**
   - If the action affects a business workflow, the workflow state is reconciled and made visible.

## Data flow goals

- clear stage boundaries
- minimal hidden state
- recoverable transitions
- safe replay from known checkpoints
- understandable side effects
- auditable administrative paths
