# lookups-api-v6 — Service overview

Serves country, device and educational-institution reference catalogs. Consumers depend on stable identifiers and soft-deletion semantics.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@5126543a`](https://github.com/topcoder-platform/lookups-api-v6/tree/5126543a013d84e7d5634c44297b061505f8b979) and [`master@5e8fc03d`](https://github.com/topcoder-platform/lookups-api-v6/tree/5e8fc03d84a4793caddcef0739da55f1c196186c) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/lookups-api-v6/blob/5e8fc03d84a4793caddcef0739da55f1c196186c/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/lookups-api-v6/blob/5e8fc03d84a4793caddcef0739da55f1c196186c/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/f0e28c40-48ab-48f8-9c11-df9c8ff5d6ca/job/99a6fcf0-e5d7-49b3-a6c2-790c3a51052f) · [Merged production PR](https://github.com/topcoder-platform/lookups-api-v6/pull/37)
