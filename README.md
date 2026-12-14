# Moshe Bogo | Software & Operations Engineering

I build software and automation that solve real operational problems. My portfolio focuses on reliable delivery, backend systems, infrastructure automation, and diagnosing failures with reproducible evidence.

## Selected engineering projects

| Area | Project | What to explore |
| --- | --- | --- |
| Software engineering | [AutoGo](https://github.com/Mishkaaass/autogo) | On-demand automotive service marketplace: booking, partner assignment, live updates, simulated payments and operational recovery. |
| DevSecOps & GitOps | [OpsBoard](https://github.com/Mishkaaass/ci-cd-lab) | Blue/green deployment, readiness validation, exact rollback, Kubernetes drift and Argo CD reconciliation. |
| Infrastructure as code | [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab) | VPC topology, routing, IAM, security controls and drift in an isolated AWS API emulator. |
| SRE & observability | [Observability Platform](https://github.com/Mishkaaass/observability-platform) | Metrics, logs, traces, SLOs, early warning and controlled incident recovery. |
| Distributed systems | [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) | Kafka consumer lag, durable idempotency, dead-letter handling and commit-gap recovery. |
| Reusable engineering | [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template) | Reusable Python/Docker delivery baseline with seven quality and security gates. |

## Engineering evidence

- **OpsBoard:** [passing main CI](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/47652628682); seven configured quality/security gates, with separate local deployment and GitOps exercises.
- **Terraform:** [passing main quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/47652635718). Local emulation is not a live AWS deployment.
- **Observability:** [passing main CI/CD](https://github.com/Mishkaaass/observability-platform/actions/runs/47648143268), including integration, failure/recovery and exact-image verification. Earlier [documented local acceptance](https://github.com/Mishkaaass/observability-platform/blob/5461660a160883553141b360100d8bcdb4912911/docs/RELEASE_READINESS.md) reports nine services and 90 HTTP requests across healthy, slow and failed scenarios. Historical local evidence is revision-specific; the complete stack remains a pre-release.
- **Event-driven systems:** [passing main CI](https://github.com/Mishkaaass/event-driven-platform/actions/runs/47707013905), including real Kafka integration. The latest run's optional publication job was skipped.
- **AutoGo:** [merged mobile candidate](https://github.com/Mishkaaass/autogo/pull/8) with [successful Android and iOS simulator builds](https://github.com/Mishkaaass/autogo/actions/runs/49350187720) for separate customer and partner apps. Native compilation is verified; physical device acceptance and store publication are not claimed.
- **Starter template:** [passing main CI/CD workflow](https://github.com/Mishkaaass/devops-starter-template/actions/runs/47642364594).

These are local engineering labs with synthetic data, not claims of production traffic or production security certification. Every repository contains its own setup instructions, verification boundaries and reproducible exercises.

## Core technologies

Python · Linux · TypeScript · FastAPI · NestJS · PostgreSQL · Kafka · Docker · GitHub Actions · Kubernetes · Argo CD · Terraform · Prometheus · Grafana · OpenTelemetry
