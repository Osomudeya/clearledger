# ClearLedger repository audit and implementation plan

Dec 26, 2026 · @Stennis Smith

**The application works, and it is a sound starting point. It is not ready to build a platform on yet.** The money handling, alerting, CI gates and policies contain defects that later stages would hide. Fix the application first, then pipeline, Kubernetes, security, observability and Azure, in that order.

This audit covers commit `4374717` (23 August 2026) of `Osomudeya/clearledger`. Nothing in the repository was changed.

## Key decisions

These six recommendations are adopted and can still be changed. [decisions.md](decisions.md) gives the full reasoning and adds three more.

| # | Decision | Recommendation | Why |
| --- | --- | --- | --- |
| 1 | Whose repository is this? | Fork it, keep the MIT licence notice, and credit Osomudeya Zudonu in the README | It is a public teaching lab with a companion book. Credit the author and keep new work visible in the commit history |
| 2 | May a user’s balance go below zero? | No. Reject the debit | Today any debit is accepted. This is a business rule, so it is yours to set |
| 3 | HashiCorp Vault or OpenBao? | OpenBao locally, Azure Key Vault in the cloud | Vault is no longer under an open-source licence. OpenBao is the open-source fork with a largely compatible API |
| 4 | Which entry point replaces ingress-nginx? | Gateway API | ingress-nginx was retired in March 2026 |
| 5 | What happens to the AWS stage? | Freeze it as reference, unmaintained | About 2,100 lines of Terraform need Azure equivalents. Maintaining both doubles the work |
| 6 | What is out of scope? | Litmus chaos, audit-log shipping, compliance dashboards | They add load to a 16 GB laptop and prove little until the core works |

## What was tested

The services were run directly against PostgreSQL 16 and Redis, using the pinned requirements on Python 3.13.

| Check | Result |
| --- | --- |
| Repository’s own integration script | 12 of 12 passed |
| Repository’s API security tests, as shipped | 2 of 6 passed. Four fail because they register `@clearledger.local` addresses, which the API rejects |
| Same tests with a valid email domain | 6 of 6 passed, including cross-user access and forged tokens |
| Kyverno policies against the repository’s own manifests | 4 workloads rejected |
| Kustomize build and Kubernetes schema check | 33 of 33 base resources valid. The AWS overlay also builds |
| Gitleaks over 69 commits | No leaks beyond the repository’s ignore list |
| Dependency audit | 5 distinct advisories in 4 packages. Two, in python-jose and ecdsa, list no fixed version |
| Unit tests and coverage | None exist |

**Not tested:** container builds, a live cluster, GitHub Actions runs, Terraform validation against the AWS provider, and your laptop. Findings marked “read” in section B come from reading the code only. The book was searched and read in part, not cover to cover.

Run these on the laptop before milestone 1. They only read information:

```bash
free -h; nproc; df -h / /var/lib/docker
lsb_release -ds; uname -r; ls /sys/kernel/btf/vmlinux
docker version; docker compose version; docker system df
kubectl version --client; helm version --short; terraform version
```

## A. Current architecture

Three FastAPI services and a static frontend share one PostgreSQL database and one Redis instance.

![Alerts and money handling are the weak points today (current architecture · 4 services, 2 data stores)](images/current-architecture.png)

Browser\
nginx ingress · routes / , /auth, /ledger and /notifications\
frontend · Static page on nginx · Token in localStorage\
auth-service · Register and log in · Issues HS256 tokens · valid for 60 minutes\
ledger-service · Asks auth to verify · every request · Amounts are floats\
notification-service · Alerts kept in memory · No login needed · to read them\
PostgreSQL 16 · One database and one user · shared by auth and ledger\
Redis 7 publish/subscribe · Carries amounts of 10,000 or more · Undelivered messages are lost\
Needs repair in milestone 1

Around the application, the repository layers its tooling in 11 stage folders:

- **Pipeline:** GitHub Actions on a self-hosted runner inside a virtual machine, publishing to Docker Hub.
- **Delivery:** Kustomize manifests copied to a separate `clearledger-infra` repository, which Argo CD watches.
- **Security:** Kyverno, Vault in development mode, Falco and network policies.
- **Observability:** Prometheus, Grafana, Loki, Tempo and an OpenTelemetry collector.
- **Cloud:** Terraform for AWS (EKS, ECR, RDS, Secrets Manager, GuardDuty and CloudTrail).

The local design assumes a virtual machine with 6 CPUs, 12 GB of memory and 80 GB of disk.

## B. Gap analysis

Twenty defects need fixing. The first eight are in the application, so they come first. “Tested” means the fault was reproduced. “Read” means it was found in the code and still needs reproducing.

### Broken: application

| ID | Defect | Evidence | Fix in |
| --- | --- | --- | --- |
| F1 | Anyone can read every user’s large-transaction alerts without logging in | Tested: `/alerts` returned user IDs and amounts with no token | M1 |
| F2 | One user can break alerts for everyone. An amount of `1e999` is accepted, then `/alerts` returns 500 | Tested. The user’s balance also becomes `null` | M1 |
| F3 | If Redis is down, a large transaction is saved but the client sees an error. A retry records it twice | Tested: two “failed” posts of 20,000 left a balance of 40,000 | M1 |
| F4 | After Redis restarts, alerts stop permanently while the health check still says `ok` | Tested: the listener thread died and later alerts never arrived | M1 |
| F5 | All alerts vanish when notification-service restarts | Tested. *Added 26 Dec 2026:* alert IDs are `ALT-{count+1}`, so after a restart the numbers start again and repeat | M1 |
| F6 | Money is stored as floating point, fractions of a cent are accepted, and debits can overdraw | Tested: `0.001` accepted, and a 5,000 debit on an empty account succeeded | M1 |
| F7 | Empty passwords are accepted, and deactivated users can still log in | Tested. *Added 26 Dec 2026:* no endpoint can deactivate a user; only the database can. A deactivated user's existing token stays valid until it expires, up to 60 minutes, because `/verify` does not check the user | M1 |
| F8 | The Compose stack probably never serves the frontend. Its notification health check imports `httpx`, which that image does not install | Missing package tested. The effect on Compose was read. *Corrected 26 Dec 2026:* the notification Dockerfile's own `HEALTHCHECK` has the same fault, so the image is unhealthy outside Compose too. None of the three Python `HEALTHCHECK`s call `raise_for_status()`, so a 500 response still counts as healthy | M1 |

### Broken: pipeline

| ID | Defect | Evidence | Fix in |
| --- | --- | --- | --- |
| F9 | Pull requests run on your own machine’s runner. Those from branches in the repository can also publish and sign images before merge | Read: `ci.yaml` triggers and the `publish-images` condition | M2 |
| F10 | Failed image signing does not fail the build. Only auth-service gets an SBOM | Read: `ci-publish-image.sh` prints a warning and continues. The troubleshooting guide says this is deliberate, leaving Kyverno to catch it at stage 4. F16 breaks that safety net | M2 |
| F11 | Build provenance records the Git commit where the image digest belongs, so it does not identify the image | Read | M2 |
| F12 | The dynamic security test job cannot log in, because its test address is rejected | Tested: registration returned 422 | M2 |
| F13 | The weekly compliance scan does nothing. No kube-bench job exists in the workflow | Read | M4 |
| F14 | The AWS workflow fails whenever the frontend did not change | Tested in isolation: the scan step’s last line exits with 1 | Frozen |

### Broken: platform

| ID | Defect | Evidence | Fix in |
| --- | --- | --- | --- |
| F15 | The security policies reject the project’s own auth, ledger, PostgreSQL and Redis workloads | Tested with the Kyverno 1.12.6 command line. The Vault stage fixes auth and ledger only | M3 |
| F16 | Current Kyverno ignores these policies. Version 1.20 stopped executing the `ClusterPolicy` type they use, and the AWS script installs an unpinned version | Kyverno upgrade guide | M4 |
| F17 | Secret rotation can erase the database address. The script’s parsing fails, yet it carries on and writes an empty value | Parsing tested in isolation | M4 |
| F18 | Database password rotation cannot finish. PostgreSQL refuses to drop the user running the command | Tested | M4 |
| F19 | Prometheus collects no metrics from auth or ledger. The monitor looks for a port named `http`, and theirs are unnamed | Read | M5 |
| F20 | The AWS bootstrap never builds the frontend image, and asks you to type passwords into a tracked file | Read | Frozen |

### Status by area

| Area | Working | Incomplete | Missing |
| --- | --- | --- | --- |
| Application | Login, transactions, cross-user access checks | Validation, alerts, error handling | Unit tests, migrations, idempotency, login rate limits |
| Containers | Non-root users, slim images, health checks | Python images are single-stage | Digest pinning, Compose limits and volumes |
| Kubernetes | Probes, limits, service accounts, Kustomize base | Network policies kept outside GitOps | Local and Azure overlays, seccomp, disruption budgets, TLS |
| Pipeline | Six scanners arranged as gates | Signing, SBOM, provenance | Linting, unit tests, signature check before deploy |
| GitOps | Argo CD app with pruning and self-heal | Placeholder repository URL | Environment promotion, tested rollback |
| Secrets | Vault agent injection | Development-mode Vault, demo secrets in Git | Persistent storage, working rotation |
| Observability | Six dashboards, alert rules, trace setup | Request counts only | Latency metrics, service objectives, alert delivery |
| Cloud | AWS Terraform and scripts | Local state, one environment | Everything for Azure |

### Where the documentation disagrees with the code

- `docs/LAB-GUIDE.md` is referenced in 26 files but is deliberately excluded from Git. Your PDF is the companion walkthrough.
- The README promises five Grafana dashboards. The repository has six.
- The book costs AWS with three nodes. Terraform creates four.
- The architecture document says both registries behave the same with Kyverno. The Amazon policy only audits, and it leaves out the frontend.
- The compliance mapping claims SLSA Level 2, which F10 and F11 undermine. The interview guide also says PostgreSQL runs as user 999, but the manifest uses 70.
- `lab-env.sh` recommends `make configure`, which does not exist.

### Found when the code was read on 26 December 2026

- Ledger-service connects to PostgreSQL and creates its tables when the module is imported, and builds its Redis
  client at the same time. Auth-service's own comments say import-time table creation crashed its pods, and auth
  moved it to first use. Ledger did not. This affects start-up order in Compose (F8) and how tests import the service.
- Fixing F1 also breaks step 9 of `scripts/test-frontend-integration.sh`, which reads alerts without a token.
- `ci.yaml` runs on pull requests to `main` using self-hosted runners. On this fork no runner exists, so those jobs
  would queue until GitHub cancels them. Keep Actions disabled on the fork until M2 replaces the runners.
- `alembic` is pinned in auth-service's requirements but unused. This agrees with "migrations missing".

## C. Target architecture

The target keeps the four services and replaces what surrounds them. Shaded boxes are the controls that make it secure.

![Only signed images reach the cluster, and no password lives in Git (target architecture on Azure)](images/target-architecture.png)

Azure Kubernetes Service\
Deployment repository · Kustomize base and overlays · Image digests change by · pull request\
GitHub Actions · Test, scan, build, SBOM, sign · GitHub-hosted runners · No stored Azure password\
Container Registry · Images, signatures, SBOMs · and provenance\
Argo CD · Pulls the desired state · and corrects drift\
Gateway API · HTTPS entry point · for browser traffic\
Kyverno · Rejects unsigned images · and unsafe pods\
ClearLedger services · auth, ledger, notification and frontend · Redis Streams carry events with retries · OpenTelemetry sends metrics and traces to the monitoring stack\
External Secrets · Copies secrets in for · the services to use\
Azure PostgreSQL · Private access only · One login per service\
Entra Workload ID · Lets the cluster prove who · it is without a password\
Azure Key Vault · Holds database logins · and signing secrets

The same Kustomize base runs in both places. Only the overlay changes:

| Concern | Laptop | Azure |
| --- | --- | --- |
| Cluster | k3s in Docker (k3d) | AKS, Free tier |
| Images | Local import, or GitHub Container Registry | Azure Container Registry |
| Database | PostgreSQL in the cluster | Azure Database for PostgreSQL |
| Secrets | OpenBao, one node with storage | Key Vault with Workload ID |
| Entry point | Gateway API on Traefik | Gateway API through the AKS routing add-on |

Four application changes support this:

1. Store money as whole minor units (cents or pesewas), with a currency code.
2. Save each transaction and its event together in one database commit. A small worker then publishes the event, so a Redis outage only delays it. This is the outbox pattern. Delivery can repeat, so the receiver must ignore events it has already handled.
3. Replace Redis publish/subscribe with Redis Streams, and store alerts in PostgreSQL per user.
4. Give auth, ledger and notification separate schemas and database logins, managed by Alembic migrations.

## D. Technology selection

Most of your list stands. Five parts of the repository’s stack have been retired, relicensed or superseded, and are marked **change**.

| Need | Choice | Main alternative | Trade-off |
| --- | --- | --- | --- |
| Local cluster | **Change:** k3d instead of MicroK8s in a 12 GB virtual machine | kind | k3d is light and includes a load balancer. It is one step further from AKS than a full cluster |
| Entry point | **Change:** Gateway API instead of ingress-nginx | Traefik with Ingress | A newer API to learn, but it is where Kubernetes and AKS are heading |
| Log shipping | **Change:** Grafana Alloy instead of Promtail | OpenTelemetry collector | Promtail reached end of life on 2 March 2026 |
| Policies | **Change:** Kyverno’s CEL policy types instead of `ClusterPolicy` | Built-in Kubernetes admission policies | A rewrite of five policies, but the old type no longer runs |
| Local secrets | **Change:** OpenBao instead of Vault | Sealed Secrets | OpenBao is less widely known, though the skills carry over to Vault |
| Manifests | Kustomize for the app, Helm for third-party tools | Helm for everything | Avoids templating four simple services |
| Infrastructure code | OpenTofu | Terraform | Open source and near-identical syntax. Terraform is more widely known |
| CI runners | GitHub-hosted | Self-hosted | Removes risk F9 and saves laptop memory. Hosted runners cannot reach a local cluster, so Argo CD pulls instead |
| Scanning | Trivy, Gitleaks, Semgrep, Checkov | Grype | Pin every tool by digest or commit. Trivy’s own releases were compromised in March 2026 |
| Signing | Cosign, using GitHub’s identity instead of a stored key | Key pair, as today | No private key to leak. It records signatures in a public log |
| Tracing | OpenTelemetry with Tempo | Jaeger | Already coded, and shares Grafana |
| Runtime detection | Falco | Tetragon | Needs kernel access, so it is best demonstrated on AKS |
| Token library | PyJWT instead of python-jose | Authlib | Clears the python-jose and ecdsa advisories, which list no fixed version |

## E. Roadmap

Plan for 105 to 153 hours of your time, or about 7 to 13 weeks at 12 to 15 hours a week. These are judgement-based estimates covering review, debugging and learning, not measurements.

![Security and observability can run in either order; the rest is a chain (implementation roadmap · 8 milestones)](images/roadmap.png)

M0 Set up · 3 to 5 hours · Fork, project notes, · laptop baseline\
M1 Correct application · 20 to 28 hours · Fix F1 to F8, add tests · and migrations\
M2 Trusted pipeline · 12 to 18 hours · Test, scan, SBOM, sign · on hosted runners\
M3 Kubernetes and GitOps · 16 to 24 hours · k3d, overlays, Gateway, · Argo CD, network policies\
M4 Security · 16 to 22 hours · Kyverno, OpenBao, · password rotation\
M5 Observability · 12 to 18 hours · Metrics, logs, traces, · alerts that arrive\
M6 Azure · 18 to 26 hours · Starts only after you · approve cost and plan\
M7 Final review · 8 to 12 hours · Failure drills, recorded · demo, interview notes

Milestone 1 gets the most time because every later stage depends on it. If time runs short, stop after M5. A correct local platform is a stronger demonstration than a half-finished cloud one.

The first four pull requests should be:

1. Tests that capture today’s behaviour, plus failing tests for F1 to F7.
2. Fix the Compose health check, then add resource limits and named volumes.
3. Convert money to minor units, with input limits, an overdraft rule and Alembic migrations.
4. Add the outbox and Redis Streams, with stored alerts that each user can see only for themselves.

## F. Local resources

The platform fits a 16 GB laptop only if you run one group at a time. The repository’s own requirement is 24 GB of memory and a 12 GB virtual machine, so do not run `make setup`.

Cap the k3d cluster at 8 GB and keep about 6 GB for Ubuntu, a browser and your editor.

*Corrected 26 Dec 2026, from the laptop readings:* Ubuntu reports 14 GiB usable, not 16 GB, and 5 GiB was in use with
a browser, an editor and Claude Code open. An 8 GB cap leaves about 1 GiB spare. Cap k3d at 7 GB, and close the browser
before running the core + observability profile.

| Profile | What runs | Memory to plan for |
| --- | --- | --- |
| Compose | Four services, PostgreSQL, Redis | 1 to 1.5 GB |
| Core | k3s, the application, Argo CD | 3.5 to 4.5 GB |
| Core + security | Adds Kyverno, OpenBao, External Secrets | 5 to 6 GB |
| Core + observability | Adds Prometheus, Grafana, Loki, Tempo, Alloy | 6 to 7.5 GB |
| Everything together, plus Falco | Not on this laptop | Use AKS |

Only two inputs are firm: k3s with a workload needs about 1.6 GB, and the application’s manifests request 928 MB. The remaining figures are planning estimates to replace with `kubectl top` readings in M3.

In testing, auth and ledger each used about 127 MB when lightly used, and notification used 76 MB. Notification’s 128 MB limit is therefore tight.

**Storage:** allow 35 to 45 GB for images, volumes and build cache. That fits 88 GB free. *Checked 26 Dec 2026:* 87 GB free, so this still holds. Stop and clean up if free space drops below 20 GB, and keep metrics and logs for no more than three days.

## G. Azure deployment and cost control

Treat Azure as a short demonstration environment. It should cost roughly $0.25 an hour while running, about $2 for an eight-hour day, or $180 to $200 if left on for a month.

| Resource | Size | Approximate cost | Basis |
| --- | --- | --- | --- |
| AKS control plane | Free tier | $0 | Microsoft documentation |
| Two nodes | B2ms or B2s v2, 2 CPUs and 8 GB each | $0.18 an hour | Price tracker, North Europe |
| Container Registry | Basic | $0.17 a day | Microsoft documentation |
| PostgreSQL | B1ms, 32 GB storage | About $0.02 an hour, plus storage | Estimate, not confirmed |
| Load balancer and public IP | Standard | About $0.03 an hour | Estimate, not confirmed |
| Disks, Key Vault, traffic | Small | A few dollars a month | Estimate, not confirmed |

Microsoft’s price pages hid the figures from this audit. Price the exact list in the Azure calculator before approving M6. South Africa North is nearer to Accra, but the same node costs about 19% more there than in North Europe.

**Design**

- Use one virtual network with separate subnets for the cluster and database. The database has no public address.
- Use Kubernetes 1.36 on AKS, supported to June 2027, and match it locally. Support for 1.34 ended in November 2026.
- GitHub Actions signs in through federated identity, limited to one repository and environment.
- Use the routing add-on’s Gateway API mode, which Microsoft describes as production-ready. It has no rate limiting, so login limits belong in auth-service.

**Cost rules**

1. Set a $25 monthly budget with alerts at 50%, 80% and 100% before creating anything. Alerts warn you, but they do not stop spending.
2. Show the full plan and priced resource list, then wait for your written approval.
3. Keep the registry and state storage in a small permanent resource group. Put everything else in a disposable one.
4. Destroy the disposable group at the end of each session, then list what remains, including the group AKS creates for its nodes.
5. Avoid a NAT gateway, Azure Firewall, Defender plans and managed Grafana. Each adds cost without supporting the core demonstration.

## H. Definition of Done

A milestone is done when its evidence exists in the repository and you can explain it without notes. Every milestone also needs updated documentation, a decision record for each significant choice, and a short troubleshooting page.

| Milestone | Done when | You can then demonstrate |
| --- | --- | --- |
| M0 Set up | Your fork credits the author. `CLAUDE.md` and `PROJECT_STATUS.md` exist. Laptop readings are recorded | Taking over an unfamiliar codebase |
| M1 Correct application | A test covers each of F1 to F8 and passes. Branch coverage is at least 80%. Compose starts from empty with one command. A Redis outage loses no alert and duplicates no transaction | Transaction integrity, event delivery, API security testing |
| M2 Trusted pipeline | A pull request cannot publish. A planted secret, a vulnerable package and a failed signature each stop the build. All four images have an SBOM and a signature that verifies | Supply-chain security and pipeline design |
| M3 Kubernetes and GitOps | A new cluster reaches a working app from Git alone. A manual change is reverted. A bad release is rolled back by a Git revert. Traffic is denied by default, and blocked paths are proven | Kubernetes operations, drift control and network isolation |
| M4 Security | Every project workload passes policy. Unsigned, root and unlimited pods are rejected. A database password rotates with no failed requests | Admission control and secrets management |
| M5 Observability | One transaction can be followed across metrics, logs and a trace. A forced failure sends an alert to you. One service objective is defined | Finding a fault from its symptoms |
| M6 Azure | You approved the plan and price. The same base deploys to AKS. No long-lived cloud password exists. Falco detects a test shell. After teardown, a listing shows only the approved leftovers | AKS, workload identity and cost control |
| M7 Final review | Three failure drills are written up. A recorded demo runs in under ten minutes. Every claim in the README links to evidence | Explaining and defending the design |

## I. Risk register

The two risks most likely to sink the project are running out of laptop memory and building tools on an incorrect application.

| Risk | Type | Likelihood | Impact | Response |
| --- | --- | --- | --- | --- |
| Laptop runs out of memory | Technical | High | High | One profile at a time, an 8 GB cluster cap, hosted CI runners |
| Tools are added before the application is correct | Technical | High | High | M2 starts only when M1 is done |
| Untrusted pull request runs on your machine | Security | Medium | High | Never register a self-hosted runner on a public repository |
| A CI tool is compromised | Security | Medium | High | Pin actions by commit and images by digest. Give each job the least access |
| Secrets reach Git or infrastructure state | Security | Medium | High | Pre-commit scanning, generated passwords, encrypted remote state with restricted access |
| Demo passwords are reused | Security | Medium | High | Treat every credential in the original repository as public |
| Data is lost during rotation or migration | Operational | Medium | High | Back up first, rehearse the restore, stop scripts on any empty value |
| Components go out of support mid-project | Operational | High | Medium | Pin versions, record end dates, review monthly |
| Azure resources are left running | Financial | Medium | Medium | Budget alerts, a disposable resource group, a listing after teardown |
| Azure quota or node size is unavailable | Technical | Medium | Medium | Check quota in M5, before M6 depends on it |
| Origin of the work is unclear | Portfolio | High | High | Credit the source and lead with your fixes, tests and Azure design |
| Scope grows past the available weeks | Delivery | High | Medium | Stop at M5 if needed. Keep the exclusions in decision 6 |

## Sources

Checked on 26 December 2026. Pages marked \* were seen only as search extracts.

- [ClearLedger repository](https://github.com/Osomudeya/clearledger), commit `4374717`, and its companion book (January 2026)
- [Kyverno upgrade guide](https://kyverno.io/docs/installation/upgrading/)
- [AKS supported Kubernetes versions](https://learn.microsoft.com/azure/aks/supported-kubernetes-versions)
- [AKS application routing with Gateway API](https://learn.microsoft.com/azure/aks/app-routing-gateway-api)
- [Ingress NGINX retirement](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)\*
- [Promtail end of life](https://grafana.com/docs/alloy/latest/set-up/migrate/from-promtail/)\*
- [Trivy security advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)\*
- [OpenBao and Vault licensing](https://infoq.com/news/2026/11/vault-fork-openbao-27)\*
- [k3s resource profiling](https://docs.k3s.io/reference/resource-profiling)\*
- [GitHub Actions security guidance, OWASP](https://cheatsheetseries.owasp.org/cheatsheets/GitHub_Actions_Security_Cheat_Sheet.html)\*
- [AKS cost management](https://learn.microsoft.com/azure/architecture/aws-professional/eks-to-aks/cost-management)\*
- [Azure Container Registry tiers](https://learn.microsoft.com/lt-lt/azure/container-registry/container-registry-skus)\*
- [B2ms price tracker](https://www.devzero.io/instances/azure/Standard_B2ms)\*
