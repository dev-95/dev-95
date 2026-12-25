# Devesh Chowdary Chalasani

Cloud / DevOps / SRE engineer in Mississauga, Canada. I build cloud platforms with Terraform, Kubernetes, AWS, and Azure, and I document what they actually did under test, including the limits.

Canadian open work permit, no sponsorship needed, open to relocating anywhere in Canada.

**Portfolio:** https://dev-95.github.io/

## Flagship projects

### [CloudTripwire](https://github.com/dev-95/cloudtripwire)
Open-source AWS safety tool, MIT licensed. A daily sweep checks 17 regions for forgotten resources that are still billing, TTL timers stop test instances when they expire, and a leaked-key kill switch deactivates exposed access keys and stops anything launched in the last hour. It stops and deactivates, it never deletes, and it runs entirely in your own AWS account. One-click install is available in 8 regions, with a Terraform module as the other path.

### [Golden Path](https://github.com/dev-95/golden-path)
Self-service Kubernetes platform on k3d with Argo CD GitOps and Kyverno guardrails. An app team adds one folder and opens one pull request, with no Kubernetes YAML to write. A new app was live in dev in 12 minutes, failed requests during rollouts went from 1,217 to 0, and 7 policies are enforced in CI and at admission. Portfolio project, built and tested, no external users yet.

### [LLM Serving on AWS EKS](https://github.com/dev-95/llm-serving-eks)
Open-source LLM served on EKS with Terraform, Helm, autoscaling, and observability. In a 10-minute k6 ramp, the HPA scaled from 1 to 3 pods, 202 requests completed with 0 failures, and peak throughput reached 29.4 tokens/sec on CPU nodes. Prometheus and Grafana tracked tokens/sec, queueing, pod count, CPU, and memory. The stack was destroyed after the test and all 46 resources were verified removed.

Projects are built with AI pair-programming assistance, tested, measured, and documented by me.

## Stack

- **Cloud:** AWS, Azure, GCP fundamentals
- **Containers and platform:** Docker, Kubernetes, Helm, Argo CD, Flux CD, Kyverno
- **Infrastructure as code:** Terraform, Ansible
- **Delivery:** GitHub Actions, Azure DevOps, GitLab CI, Jenkins
- **Observability:** Prometheus, Grafana, Splunk, ELK, Dynatrace
- **Languages and systems:** Python, Bash, PowerShell, Linux

## Certifications

- Microsoft Certified: Azure Administrator Associate (AZ-104)
- Microsoft Certified: Azure Fundamentals (AZ-900)
- HashiCorp Certified: Terraform Associate
- AWS Certified Cloud Practitioner
- AWS Certified AI Practitioner

## Background

PG Diploma in Modern Networks and Cloud Computing, Lambton College. Cloud and DevOps WIL placement with Blue Current Technologies (Lambton College WIL Project), May to August 2025.

Open to Cloud Engineer, DevOps Engineer, SRE, and Platform Engineer roles across Canada. Start with the portfolio: https://dev-95.github.io/
