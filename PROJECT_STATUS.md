# Project status

Last updated: 26 December 2026

**Current milestone:** M0 Set up
**Next task:** merge the M0 pull request, then open M1 pull request 1 (tests that capture today's behaviour, plus failing tests for F1 to F7)

## Milestones

| Milestone | State |
|---|---|
| Audit of upstream commit `4374717` | Done |
| M0 Set up | In progress |
| M1 Correct application (F1 to F8) | Not started |
| M2 Trusted pipeline | Not started |
| M3 Kubernetes and GitOps | Not started |
| M4 Security | Not started |
| M5 Observability | Not started |
| M6 Azure | Not started. Needs written approval of plan and price |
| M7 Final review | Not started |

## M0 checklist

- [x] Fork cloned, `upstream` remote added (`upstream/main` is still `4374717`, the audited commit)
- [x] Handover files committed
- [x] README credits Osomudeya Zudonu and links the original
- [x] Laptop readings recorded below
- [x] Notice added that `make setup` must not be used on this laptop (README and QUICKSTART)

## First M1 pull requests, in order

1. Tests that capture today's behaviour, plus failing tests for F1 to F7
2. Compose health check fix (F8), resource limits, named volumes
3. Money in minor units, input limits, overdraft rule, Alembic migrations
4. Transactional outbox, Redis Streams, stored per-user alerts

## Laptop readings

| Item | Value | Date |
|---|---|---|
| Total memory | 14 GiB usable (16 GB installed), 4 GiB swap | 26 Dec 2026 |
| Free memory at idle | 9 GiB available, 5.0 GiB used, with browser, editor and Claude Code open | 26 Dec 2026 |
| CPU | 8 threads | 26 Dec 2026 |
| Free disk space | 87 GB of 233 GB on `/`, which also holds `/var/lib/docker` | 26 Dec 2026 |
| Docker usage already present | 8.5 GB images, 2.9 GB volumes, 31 stopped containers from other projects | 26 Dec 2026 |
| Ubuntu and kernel version | Ubuntu 25.10, kernel 6.17.0-41, BTF present | 26 Dec 2026 |
| Docker and Compose version | Engine 29.7.2, Compose v5.4.0 | 26 Dec 2026 |
| Kubernetes tools | kubectl 1.36.1, Helm 3.21.0, Terraform 1.15.8. k3d and OpenTofu not installed | 26 Dec 2026 |
| Python | 3.13.7, same minor version as the service images | 26 Dec 2026 |

**What the readings mean**

- Storage plan holds. The 35 to 45 GB budget leaves 42 to 52 GB free, above the 20 GB floor.
- Memory is tighter than the audit assumed. Usable memory is 14 GiB, not 16 GB, and 5 GiB is in use at idle. An 8 GB
  k3d cap would leave about 1 GiB spare. Cap k3d at 7 GB, and expect to close the browser for the
  core + observability profile. Replace the estimates with `kubectl top` readings in M3.
- Ubuntu 25.10 is an interim release with nine months of support, which is believed to have ended around July 2026.
  Confirm with `ubuntu-security-status`. If it is unsupported, upgrade to 26.04 LTS before M3.
- Install k3d before M3 and OpenTofu before M6.

## Verified commands

None on this laptop yet.

## Known issues

See F1 to F20 in `docs/handover/audit.md`. None are fixed.

Existing tests and data that must change when the defects are fixed:

- Overdraft rule (F6): `scripts/test-frontend-integration.sh` expects a balance of -7000, and the frontend's demo data
  goes negative.
- Alerts need a login (F1): step 9 of `scripts/test-frontend-integration.sh` reads `/notifications/alerts` without a
  token. The frontend already sends its token on that request.

## Decisions waiting for the owner

- Disable GitHub Actions on the fork until M2. `ci.yaml` runs on pull requests but needs a self-hosted runner, which
  must never be registered, so its jobs would queue forever.

- Azure or AWS for M6. Azure is adopted, but no work before M6 depends on it.
