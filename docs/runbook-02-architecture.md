# lookups-api-v6 — Architecture diagram

Serves country, device and educational-institution reference catalogs. Consumers depend on stable identifiers and soft-deletion semantics.

```mermaid
flowchart LR
    inputNode["Platform catalog clients"] -->|"HTTPS"| serviceNode["lookups-api-v6 on ECS"]
    serviceNode -->|"read and maintain lookup entries"| dep0["PostgreSQL"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/modules/countries/countries.controller.ts](../src/modules/countries/countries.controller.ts) · [src/modules/devices/devices.service.ts](../src/modules/devices/devices.service.ts) · [prisma/schema.prisma](../prisma/schema.prisma)
- [Production target selection](https://github.com/topcoder-platform/lookups-api-v6/blob/5e8fc03d84a4793caddcef0739da55f1c196186c/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/lookups-api-v6/deploy/prod-baseline.json)
