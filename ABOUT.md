## About – Backend

The backend is Cannon Ops’ transaction coordination layer. Its goals:

1. **Reliability** – Keep multisig staging available even when the primary Safe Transaction Service is unreachable.
2. **Operability** – Run with minimal dependencies (Node + optional Redis) so protocol teams can self-host.

### Focus areas

- Expanding chain coverage with curated configurations.
- Adding metrics/observability hooks for production deployments.
- Publishing Terraform/Helm examples for HA installations.

Questions or suggestions? Open a discussion with “backend” in the subject.

