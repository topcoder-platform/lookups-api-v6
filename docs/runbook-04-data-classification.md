# lookups-api-v6 — Data flow and classification

## Data in motion

Apply pagination and deletion filters for lookup reads. Privileged maintenance operations validate the catalog-specific DTO before persisting changes. Ordinary reads omit deleted records. Administrative queries can request soft-deleted entries, so compare like-for-like views when diagnosing a missing lookup.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Published catalog identifiers and names, unpublished or soft-deleted entries | Public catalog data and internal maintenance state. |
| Reference catalogs | Country, device and educational institution identifiers and deletion state | Retain stable IDs for historical references. Restrict maintenance and soft-deleted views. |
| Platform lookup readers | Filtered and paginated catalog entries | Only the intended published catalog projection is public. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

Public catalog reads are distinct from administrative maintenance. Country writes declare an administrator role or operation-specific lookup scope. Including soft-deleted results has an additional privilege check.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [prisma/schema.prisma](../prisma/schema.prisma) · [src/modules/countries/countries.controller.ts](../src/modules/countries/countries.controller.ts) · [src/modules/devices/devices.service.ts](../src/modules/devices/devices.service.ts)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
