# DevOps labs

Hands-on DevOps, DevSecOps and platform engineering labs. Each repo is a
complete, tested project: the code, the pipeline, and a README that explains
the design choices and what would change in production.

## Published labs

| Lab | What it shows | Tools |
|---|---|---|
| [terraform-az-lab](https://github.com/gopal-devops-labs/terraform-az-lab) | Terraform modules for a network and a locked-down Linux VM on Azure, remote state in Azure Storage, bootstrap scripts, and a pull-request pipeline that signs in to Azure with OIDC (no stored secrets) | Terraform, Azure, GitHub Actions, TFLint, Checkov, gitleaks |
| [terraform-aws-lab](https://github.com/gopal-devops-labs/terraform-aws-lab) | The same design rebuilt on AWS: VPC and an EC2 instance (IMDSv2, encrypted disk), S3 remote state with native locking, and an IAM OIDC role for GitHub Actions | Terraform, AWS, GitHub Actions, TFLint, Checkov, gitleaks |
| [kafka-event-pipeline-lab](https://github.com/gopal-devops-labs/kafka-event-pipeline-lab) | A 3-node Kafka cluster in KRaft mode, an idempotent Python producer, and an at-least-once consumer with an idempotency store and a dead-letter queue; CI stops brokers on purpose to show that one failure loses nothing and two refuse writes | Kafka (KRaft), Python, Docker Compose, GitHub Actions, pytest, ruff, pip-audit, gitleaks |

The two Terraform labs are a pair: same layout, same pipeline, same
documentation, so they show where Azure and AWS really differ.

## ShopStack: a three-tier app delivered the enterprise way

A small online store (web → API → PostgreSQL) used as the workload for the
platform work. Each service is owned like a separate team's product, and the
platform team owns the shared pipelines and the environments.

| Repo | Owner | What it shows |
|---|---|---|
| [shopstack-api](https://github.com/gopal-devops-labs/shopstack-api) | API team | Hardened image built once, SBOM, keyless cosign signing, a Helm chart that passes Pod Security `restricted` (migration as a hook Job), a published and tested API contract, its own Compose stack |
| [shopstack-web](https://github.com/gopal-devops-labs/shopstack-web) | Web team | The same supply chain for a stateless front end, tested against the API's pinned contract without needing the API; a Helm chart with an optional canary mode (Argo Rollouts) |
| [shopstack-ci](https://github.com/gopal-devops-labs/shopstack-ci) | Platform team | Reusable GitHub Actions workflows: checks, Trivy gates, build once, SBOM, signing, chart publishing; least-privilege tokens and SHA-pinned actions |
| [shopstack-gitops](https://github.com/gopal-devops-labs/shopstack-gitops) | Platform team | A 3-node Kubernetes cluster run by Argo CD from Git: read-only repo access, AppProject guardrails, namespace guardrails, secrets sealed in Git, admission policies that run only our signed images, canary releases for the web tier, and every pinned chart and image signature-checked before merge. 27 failure drills under live traffic |

**Run it on your machine** (Docker with Compose v2, `make`, `python3`), in two terminals:

```bash
# Terminal 1: the API with PostgreSQL on http://localhost:8000
git clone https://github.com/gopal-devops-labs/shopstack-api.git && cd shopstack-api
make compose-test

# Terminal 2: the web tier on http://localhost:8080
git clone https://github.com/gopal-devops-labs/shopstack-web.git && cd shopstack-web
make compose-test
```

Then open <http://localhost:8080> and place an order. On Kubernetes (kind and
Argo CD): see the run steps in
[shopstack-gitops](https://github.com/gopal-devops-labs/shopstack-gitops).

## How the labs are built

- **Enterprise practices at lab scale:** pre-commit checks and a CI pipeline
  on every pull request. The Terraform labs add reusable modules, remote
  state, a plan on every pull request, and deploys only by hand from `main`
  with a typed confirmation.
- **Security by default:** no stored secrets (OIDC for the cloud labs),
  actions pinned to commit SHAs, secret scanning, and scanners that run
  without cloud access.
- **Failure testing:** the Kafka lab's CI stops brokers on purpose and checks
  what the clients see, not only the happy path. The ShopStack drills break the
  Kubernetes environment under live traffic (pods, nodes, migrations, canary
  aborts, rollbacks, the policy engine going down) and record what users saw and what was fixed.
- **Tested before publishing:** each lab is run end to end from a fresh clone
  (and the cloud labs deployed and destroyed) before it's made public.
- **AI pair programming:** built with Claude Code. I make the design decisions,
  and run, test and review every change.

The labs are shared as is under the MIT license: fork them and use them freely.
They aren't maintained for outside contributions, so issues and pull requests
are turned off.

Built by **Gopal Sudarsanam**, DevOps engineer in Dallas–Fort Worth, TX · [LinkedIn](https://www.linkedin.com/in/gopal-sudarsanam/)
