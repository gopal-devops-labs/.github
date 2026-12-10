# DevOps labs

Hands-on DevOps, DevSecOps and platform engineering labs. Each repo is a
complete, tested project: the code, the pipeline, and a README that explains
the design choices and what would change in production.

## Published labs

| Lab | What it shows | Tools |
|---|---|---|
| [terraform-az-lab](https://github.com/gopal-devops-labs/terraform-az-lab) | Terraform modules for a network and a locked-down Linux VM on Azure, remote state in Azure Storage, bootstrap scripts, and a pull-request pipeline that signs in to Azure with OIDC (no stored secrets) | Terraform, Azure, GitHub Actions, TFLint, Checkov, gitleaks |
| [terraform-aws-lab](https://github.com/gopal-devops-labs/terraform-aws-lab) | The same design rebuilt on AWS: VPC and an EC2 instance (IMDSv2, encrypted disk), S3 remote state with native locking, and an IAM OIDC role for GitHub Actions | Terraform, AWS, GitHub Actions, TFLint, Checkov, gitleaks |

The two Terraform labs are a pair: same layout, same pipeline, same
documentation, so they show where Azure and AWS really differ.

## How the labs are built

- **Enterprise practices at lab scale:** reusable modules, remote state,
  pre-commit checks, a plan on every pull request, and deploys only by hand
  from `main` with a typed confirmation.
- **Security by default:** OIDC instead of stored cloud credentials, actions
  pinned to commit SHAs, secret scanning, and scanners that run without cloud
  access.
- **Tested before publishing:** each lab is built, deployed and destroyed end
  to end from a fresh clone before it's made public.
- **AI pair programming:** built with Claude Code. I make the design decisions,
  and run, test and review every change.

## In progress

- A Kafka event pipeline in Python (KRaft mode, idempotent producers,
  dead-letter queue)
- A containerized Python application on Docker and Kubernetes

The labs are shared as is under the MIT license: fork them and use them freely.
They aren't maintained for outside contributions, so issues and pull requests
are turned off.

Built by **Gopal Sudarsanam**, DevOps engineer in Dallas–Fort Worth, TX · [LinkedIn](https://www.linkedin.com/in/gopal-sudarsanam/)
