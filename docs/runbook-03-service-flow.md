# lookups-api-v6 — Service flow

## Processing sequence

1. Apply pagination and deletion filters for lookup reads. Privileged maintenance operations validate the catalog-specific DTO before persisting changes.
2. Ordinary reads omit deleted records. Administrative queries can request soft-deleted entries, so compare like-for-like views when diagnosing a missing lookup.

## Failure at the boundary

A record can be present but filtered by deletion state. Confirm identifier, catalog and deletion flag through the approved maintenance view before attempting recreation.

Distinguish empty result sets from permission failures. Capture catalog name, deletion filter and timing without copying request authorization headers.

## References and evidence

- [src/modules/countries/countries.controller.ts](../src/modules/countries/countries.controller.ts) · [src/modules/devices/devices.service.ts](../src/modules/devices/devices.service.ts) · [prisma/schema.prisma](../prisma/schema.prisma)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
