# ADR 0002: Static IPs on `nginx_red_compartida` via an Azure PROD-only Compose Override

## Status

Accepted.

## Date

2026-12-17.

## Context

Production (`AzureVM`) runs `gct-landing` and `gct-landing-api` on the external Docker network `nginx_red_compartida` (subnet `172.18.0.0/16`), shared with nginx and other services. nginx proxies to the containers by name, and with a plain upstream it only resolves names on reload: every time the containers are recreated and get a new dynamic IP, nginx keeps pointing at the old one until `nginx -s reload`. Ten other containers on that network already use static addresses.

Fixed IPs were added to the main `docker-compose.yml` twice (`ffb1756`, `cd535c5`) and removed twice (`8e91ddf`, `2e1b8d2`). The same file is also used by the Azure DevOps pipeline agent on `global13` and for local runs, where the network has no matching subnet, so Docker 29 rejected `ipv4_address` and broke the deploy (run 1079).

## Decision

Keep `docker-compose.yml` environment-neutral (no `ipv4_address`) and add `docker-compose.prod.yml`, an override that only sets the network address of each service:

- `landing-page` (`gct-landing`) → `172.18.0.6`
- `landing-api` (`gct-landing-api`) → `172.18.0.3`

Both are the addresses the containers already hold dynamically in production. The override is applied only on Azure PROD, explicitly with `-f docker-compose.yml -f docker-compose.prod.yml`, or through `COMPOSE_FILE` in the server's `.env`.

## Rationale

- Compose merges `networks` per key, so the override adds `ipv4_address` without touching ports, images, env files, healthchecks or restart policy.
- `global13`, the pipeline and local development keep using the main file alone, so their behavior does not change.
- Reusing the current addresses avoids collisions with the ten existing static containers.
- Stable IPs keep nginx's upstream valid across container recreation.

## Consequences

- Azure PROD deploys must include the override; a plain `docker compose up` there silently drops the static IPs (and the container can get a different address). Setting `COMPOSE_FILE` in the server `.env` removes that risk for manual deploys.
- Static and dynamic addresses still share one pool: while a container is down, another container could take `.3` or `.6` dynamically. Separating ranges with IPAM (`--ip-range`) is deferred to a dedicated maintenance window.
- The addresses are now documented in two places (this ADR and `docker-compose.prod.yml`); changing them requires updating both.
