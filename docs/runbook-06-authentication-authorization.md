# lookups-api-v6 — Authentication and authorization

## Trust decision

Public catalog reads are distinct from administrative maintenance. Country writes declare an administrator role or operation-specific lookup scope. Including soft-deleted results has an additional privilege check.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/auth/guards/permissions.guard.ts](../src/auth/guards/permissions.guard.ts) · [src/modules/countries/countries.controller.ts](../src/modules/countries/countries.controller.ts)
- [src/modules/countries/countries.controller.spec.ts](../src/modules/countries/countries.controller.spec.ts)
- [Data flow and classification](runbook-04-data-classification.md)
