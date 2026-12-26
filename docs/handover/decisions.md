# ClearLedger architecture decisions

**Nine decisions are set, and each can still be changed.** They were made on 26 December 2026 from the repository audit. You can overrule any of them. Changing decision 2 or 3 gets expensive after milestone 1, so check those first.

| # | Decision | Hard to reverse? |
| --- | --- | --- |
| 1 | Work in a credited fork | No |
| 2 | Debits cannot overdraw a balance | After M1 |
| 3 | Store money as whole minor units | After M1 |
| 4 | Save events with transactions, deliver by Redis Streams | Moderately |
| 5 | OpenBao on the laptop, Key Vault on Azure | No |
| 6 | Gateway API as the entry point | No |
| 7 | Network policies and clean secrets from the first cluster | No |
| 8 | Keep application and deployment in two repositories | Moderately |
| 9 | Azure only, with a smaller scope | No |

## 1. Work in a credited fork

- **Choice:** Fork the repository, keep its MIT licence and name Osomudeya Zudonu in the README.
- **Why:** The original is public and comes with a book, so readers may recognise it. Credit is honest, and the commit history shows what you changed.
- **Cost:** You cannot present the starting application as your own design.

## 2. Debits cannot overdraw a balance

- **Choice:** Reject a debit larger than the available balance, with a clear error.
- **Why:** Today an empty account can go 5,000 below zero. A rule makes the ledger defensible and gives you a real concurrency problem to solve.
- **How:** Lock the user’s account row while checking and writing, so two simultaneous debits cannot both pass.
- **Cost:** The demo data and the repository’s integration test both rely on negative balances, so both must change.
- **Change it if:** You want to model credit accounts. Then add an explicit overdraft limit instead.

## 3. Store money as whole minor units

- **Choice:** Store 12.50 as the integer 1250, with a currency code beside it. Keep US dollars as the default, because the interface already shows them.
- **Why:** Floating point cannot represent every decimal amount exactly. The current type also accepts infinity, which breaks the alerts page for everyone.
- **Alternative:** PostgreSQL’s `NUMERIC` is also correct. Integers are simpler to validate and pass between services.
- **Cost:** The API and frontend must convert amounts for display.

## 4. Save events with transactions

- **Choice:** Write each transaction and its alert event in one database commit. A worker then sends the event through Redis Streams, and alerts are stored in PostgreSQL.
- **Why:** Today, if Redis is down, the transaction is saved but the client gets an error. A retry then records it twice.
- **Alternative:** Kafka is stronger at scale, but too heavy for this laptop and this volume.
- **Cost:** One more table and one more process. Events may arrive twice, so the receiver must ignore repeats. Clients must also send a unique key so that a retry is recognised.
- **Term to know:** This is the transactional outbox pattern.

## 5. OpenBao on the laptop, Key Vault on Azure

- **Choice:** Run OpenBao with persistent storage locally. On Azure, External Secrets reads Key Vault using workload identity.
- **Why:** You asked for open source first, and Vault is no longer under an open-source licence. OpenBao began as a fork of Vault, so the concepts carry over.
- **Cost:** OpenBao is less widely known than Vault.
- **Change it if:** A role you want names HashiCorp Vault specifically. Switching locally is a small job.

## 6. Gateway API as the entry point

- **Choice:** Route traffic with Gateway API, using Traefik on the laptop and the AKS routing add-on in Azure.
- **Why:** The project uses ingress-nginx, which was retired in March 2026 and gets no more security fixes. Microsoft names Gateway API as the successor on AKS.
- **Cost:** Existing routing rules must be rewritten. The AKS add-on has no rate limiting, so login limits go into auth-service.

## 7. Network policies and clean secrets from the first cluster

- **Choice:** Block all traffic by default from milestone 3, then open only the paths the services need. Generate passwords, and never commit them.
- **Why:** The original adds both late, at stages 5 and 6. Its own interview guide names this as the thing to do differently next time.
- **Cost:** Milestone 3 takes a little longer, because a missing rule looks like a broken service.

## 8. Two repositories

- **Choice:** Keep application code in one repository and deployment configuration in another, as the project does now.
- **Why:** Argo CD watches only the deployment repository. Deployments get their own history, approval and rollback.
- **Change:** The pipeline will propose each new image by pull request, instead of pushing directly with a personal access token.
- **Alternative:** One repository is simpler for a single developer. It is a fair choice if the second one slows you down.

## 9. Azure only, with a smaller scope

- **Choice:** Freeze the AWS stage as reference. Leave out Litmus chaos testing, audit-log shipping and the compliance dashboards.
- **Why:** Supporting two clouds doubles the work, and the extra tools need memory you do not have.
- **Cost:** About 2,100 lines of existing AWS Terraform go unused.
- **Change it if:** AWS experience becomes the priority. The existing Terraform would make AWS the quicker route. This is the decision most worth challenging.

## How future decisions will work

Small, reversible choices will be made for you and recorded here with a reason. You will be asked first about anything that:

- costs money or creates a cloud resource
- deletes data or changes how it is stored
- makes something public or weakens a security control
- replaces a major technology or adds more than about a day of work
