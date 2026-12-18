<div align="center">

# Moshe Bogo

### Software & Operations Engineer

**Building software that makes complex systems easier to deploy, operate and recover.**

Linux · Python · Backend Engineering · Automation · DevSecOps

[Engineering projects](#selected-engineering-projects) · [Verified evidence](#engineering-evidence) · [Engineering approach](#engineering-approach)

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](#core-technologies)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](#core-technologies)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](#core-technologies)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](#core-technologies)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](#core-technologies)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](#core-technologies)

</div>

---

## About me

I build software and automation around real operational problems, with an emphasis on Linux systems, backend services, reliable delivery and reproducible troubleshooting.

My engineering projects are designed to be **run, inspected and challenged**. I care about what happens after the happy path: failed deployments, disconnected agents, duplicate events, misconfigured infrastructure and security findings. Each project pairs a working implementation with setup instructions, explicit safety boundaries and verification steps.

## Selected engineering projects

| Area | Project | What to explore |
| --- | --- | --- |
| Linux fleet operations | [FleetOps](https://github.com/Mishkaaass/fleet-management-platform) | Secure remote diagnostics, progressive software and configuration changes, isolated package lifecycle, defensive integrity audits and verified recovery. |
| Software engineering | [AutoGo](https://github.com/Mishkaaass/autogo) | End-to-end automotive service marketplace: booking, assignment, live tracking, simulated payments and operational recovery. |
| DevSecOps & GitOps | [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) | Blue/green deployment, readiness gates, exact rollback, Kubernetes drift and Argo CD reconciliation. |
| Infrastructure as code | [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab) | VPC topology, routing, IAM, security controls and drift in an isolated AWS API emulator. |
| SRE & observability | [Observability Platform](https://github.com/Mishkaaass/observability-platform) | Metrics, logs, traces, SLOs, early warning and controlled incident recovery. |
| Distributed systems | [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) | Real Kafka, durable idempotency, dead-letter handling and recovery across database/offset commit gaps. |
| Reusable engineering | [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template) | Reusable Python/Docker delivery baseline with seven quality and security gates. |

### Explore by engineering challenge

| Challenge | Start here |
| --- | --- |
| Can a failed update be rolled back to the exact previous artifact? | [FleetOps](https://github.com/Mishkaaass/fleet-management-platform) · [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) |
| What happens if an event is delivered twice or a consumer crashes? | [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) |
| How can a real request be investigated through metrics, logs and traces? | [Observability Platform](https://github.com/Mishkaaass/observability-platform) · [AutoGo](https://github.com/Mishkaaass/autogo) |
| How can infrastructure be validated without creating billable cloud resources? | [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab) |
| How can a change move from source code to a verified runtime? | [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) · [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template) |

## Engineering evidence

- **FleetOps:** [stable v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) and [five passing CI gates](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50334864940); four-agent PostgreSQL acceptance and scoped security exercises. Local lab, not production certification.
Evidence is revision-specific. The links below are actual historical runs or documented acceptance records; they are not claims that every subsequent revision has passed.

> **FleetOps release-candidate evidence:** four real Linux containers backed by PostgreSQL, 15 guided operations and verified rollback in the owner-run lab. See [acceptance records](https://github.com/Mishkaaass/fleet-management-platform/blob/main/docs/ACCEPTANCE.md) and [current CI](https://github.com/Mishkaaass/fleet-management-platform/actions). Stable publication is gated by exact-source review and image vulnerability scans.

- **CI/CD Lab:** [passing main CI](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/47652628682); seven configured quality/security gates, with separate local deployment and GitOps exercises.
- **Terraform:** [passing main quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/47652635718). Local emulation is not a live AWS deployment.
- **Observability:** [passing main CI/CD](https://github.com/Mishkaaass/observability-platform/actions/runs/47648143268), including integration, failure/recovery and exact-image verification. [Documented local acceptance](https://github.com/Mishkaaass/observability-platform/blob/5461660a160883553141b360100d8bcdb4912911/docs/RELEASE_READINESS.md) covers nine services and 90 HTTP requests across healthy, slow and failed scenarios. Complete stack remains a pre-release.
- **Event-driven systems:** [passing main CI](https://github.com/Mishkaaass/event-driven-platform/actions/runs/47707013905), including real Kafka integration. The linked run's optional publication job was skipped.
- **AutoGo:** [merged mobile candidate](https://github.com/Mishkaaass/autogo/pull/8) with [successful Android and iOS simulator builds](https://github.com/Mishkaaass/autogo/actions/runs/49350187720). Native compilation is verified; physical-device acceptance and app-store publication are not claimed.
- **Starter template:** [passing main CI/CD workflow](https://github.com/Mishkaaass/devops-starter-template/actions/runs/47642364594).

## Engineering approach

```mermaid
flowchart LR
    A[Design & constraints] --> B[Build]
    B --> C[Verify & secure]
    C --> D[Deploy]
    D --> E[Observe]
    E --> F[Recover & learn]
    F --> A
```

| Principle | What it means in my projects |
| --- | --- |
| Reliability | Explicit states, bounded retries, idempotency and tested failure recovery. |
| Security by design | Least privilege, scoped interfaces, secret isolation and blocking security gates. |
| Operational clarity | A clear entry point, actionable diagnostics and independently checkable evidence. |
| Reproducibility | Versioned source, documented setup and real integration scenarios. |

## Core technologies

| Domain | Technologies |
| --- | --- |
| Languages & backend | Python, Go, TypeScript, Bash, FastAPI, NestJS, gRPC |
| Systems & infrastructure | Linux, systemd, Docker, Docker Compose, Kubernetes, Terraform, AWS concepts |
| Data & messaging | PostgreSQL, SQLite, Apache Kafka |
| Delivery & security | Git, GitHub Actions, Argo CD, Trivy, Gitleaks, SBOM, mutual TLS |
| Observability | Prometheus, Grafana, Loki, Tempo, OpenTelemetry |

---

<div align="center">

**Independent engineering portfolio · real local execution · synthetic lab data**

Explore the repositories, run the verification commands, and inspect the code behind the results.

</div>
