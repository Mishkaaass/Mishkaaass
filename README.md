<div align="center">

# Moshe Bogo

<img src="assets/engineering-header.svg" width="100%" alt="Moshe Bogo — software and operations engineering portfolio; build, verify, deliver, observe, recover" />

**Software & Operations Engineer | Backend · Linux · Automation · DevSecOps**

I build systems that turn complex operations into software: reproducible deployments, secure backend services, reliable infrastructure and measurable recovery.

[**Featured projects**](#featured-projects) · [**Engineering systems**](#engineering-systems) · [**Deep technical guide**](docs/ENGINEERING-GUIDE.md) · [**Verification**](#verification--project-status)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

</div>

---

## What I build

I work at the intersection of software engineering and operations: backend systems, Linux automation, system integration and reliable delivery. My independent projects take an operational or product problem and turn it into a working, inspectable engineering environment.

**The common thread:** design for the unhappy path. A broken release, duplicate event, failing service or security finding should have an explicit response, not a manual guess.

## Featured projects

### FleetOps — Linux fleet management

**Problem:** Individual SSH sessions do not scale into reliable, auditable fleet changes. Operators need to know which nodes were touched, which version is running, and whether recovery actually worked.

<a href="https://github.com/Mishkaaass/fleet-management-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/fleet-management-platform/302a10e8796ef002ec5b721a3c091e524800f8e6/fleetops-overview.png" width="100%" alt="Actual FleetOps Chromium screenshot from a four-agent PostgreSQL acceptance run (synthetic CI lab)." /></a>

<sub>Actual FleetOps Chromium screenshot from a four-agent PostgreSQL acceptance run (synthetic CI lab).</sub>

**How it works:** The control plane scopes jobs and records outcomes. Go helpers execute fixed machine operations; PostgreSQL persists fleet state. Progressive deployment limits the first change to a canary. Independent health and digest checks decide whether to continue or roll back.

**Try it:** Run the four-agent lab, discover nodes, intentionally fail a canary, verify exact rollback and inspect the audit trail.

`Python · Go · gRPC · mTLS · PostgreSQL · Linux · Docker`

[**Explore repository**](https://github.com/Mishkaaass/fleet-management-platform) · [**Architecture & engineering walkthrough**](docs/ENGINEERING-GUIDE.md#fleetops) · [v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) · [5/5 release CI gates](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50334864940) · [actual browser capture](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50621794972)

### AutoGo — Full-stack product engineering

**Problem:** A customer needs automotive service at their location and a professional needs a coordinated booking, assignment and arrival workflow.

<a href="https://github.com/Mishkaaass/autogo"><img src="https://raw.githubusercontent.com/Mishkaaass/autogo/9a96d2e4d9155f4eebd793e37cfb53dc6873b24c/docs/media/storefront.png" width="100%" alt="Actual AutoGo browser QA capture from an earlier development build; synthetic customer data." /></a>

<sub>Actual AutoGo browser QA capture from an earlier development build; synthetic customer data.</sub>

**How it works:** The API owns booking state and business rules. PostgreSQL records the durable transaction. Live updates inform both roles; optional Kafka and observability labs explore asynchronous delivery and troubleshooting. Payment and movement in the local demo are simulated where documented.

**Try it:** Create a booking, accept it as a provider, follow the journey, complete the service and inspect the operator view. Explore separate mobile build candidates.

`TypeScript · React · NestJS · PostgreSQL · WebSockets · Kafka · Docker`

[**Explore repository**](https://github.com/Mishkaaass/autogo) · [**Architecture & engineering walkthrough**](docs/ENGINEERING-GUIDE.md#autogo) · [Mobile build run](https://github.com/Mishkaaass/autogo/actions/runs/49358253000) · [Product gallery](https://github.com/Mishkaaass/autogo#product-gallery)

<details>
<summary><strong>▶ AutoGo product journey — original animated walkthrough</strong></summary>

<img src="https://raw.githubusercontent.com/Mishkaaass/autogo/9a96d2e4d9155f4eebd793e37cfb53dc6873b24c/docs/media/drive.gif" width="660" alt="Illustrated AutoGo service booking, matching, tracking and completion animation" />

<sub>Illustrated product animation, not a recording of live execution.</sub>

</details>

---

## Engineering systems

### [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab)

**Secure software delivery & GitOps.** Deploying a new build directly to the live service can make an unhealthy version visible to users and leave operators unsure how to recover.

`GitHub Actions · Docker · Kubernetes · kind · Argo CD · Trivy`

<details>
<summary><strong>How the system works · what to test · engineering value</strong></summary>

**Architecture:** Git commit → GitHub Actions tests and security gates → immutable container → readiness verification → blue/green traffic switch or rollback; Git desired state → Argo CD reconciliation

Blue/green keeps the existing deployment serving until the candidate passes readiness and identity checks. GitOps separately demonstrates Kubernetes desired-state reconciliation. Security gates scan dependencies, secrets, containers and isolated API behavior before delivery.

**Hands-on scenario:** Run the live showcase; reject a broken candidate, promote a healthy one, verify rollback and cause Kubernetes replica drift so Argo CD reconciles it.

**Engineering value:** Delivery is a controlled change of state, not merely a build-and-push job. Immutable artifacts and verified rollback reduce risk.

**Boundary:** Local educational Docker/Kubernetes environments; full live lab uses Linux reference tooling.

[7/7 maintenance PR gates](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50618327984) · [CD run](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50619291578) · [Deep dive](docs/ENGINEERING-GUIDE.md#ci/cd-lab)

</details>

### [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab)

**Infrastructure as code & networking.** Manual cloud infrastructure is hard to reproduce, review and validate without creating billable resources or accidentally changing real accounts.

`Terraform · AWS VPC/IAM concepts · Floci · Python · Docker`

<details>
<summary><strong>How the system works · what to test · engineering value</strong></summary>

**Architecture:** Versioned HCL → format/validate and mock tests → plan → isolated Floci AWS API emulator → verify topology → destroy lab resources

Terraform expresses desired infrastructure. Provider APIs enact it, state tracks resource identity, and plans expose changes before apply. The Studio helps visualize routing, network boundaries, IAM and security groups; the optional real lab uses guarded local emulation.

**Hands-on scenario:** Open the Studio, inspect VPC/subnets/routes, review a plan, apply to the local emulator, verify the resources and destroy only lab state.

**Engineering value:** IaC makes infrastructure reviewable and repeatable; a plan is not an authorization to target a real account.

**Boundary:** AWS API emulation and mock tests, not a live AWS deployment. Emulator behavior does not establish cloud production parity.

[Latest verified quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258) · [CD run](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50622088698) · [Deep dive](docs/ENGINEERING-GUIDE.md#terraform-aws-lab)

</details>

### [Observability Platform](https://github.com/Mishkaaass/observability-platform)

**SRE & incident investigation.** A running service can still be slow, unreliable or failing. Operators need evidence of user impact and a way to isolate the cause.

`Prometheus · Grafana · Loki · Tempo · Alertmanager · OpenTelemetry`

<details>
<summary><strong>How the system works · what to test · engineering value</strong></summary>

**Architecture:** Instrumented workload → metrics/logs/traces → Prometheus/Loki/Tempo → Grafana and Alertmanager → incident investigation → measured recovery

Metrics quantify latency, errors and throughput; logs explain local events; traces connect work across requests. The collector routes telemetry. Alert rules turn sustained symptoms into actionable signals. Controlled fault scenarios let an operator compare healthy, degraded and recovered states.

**Hands-on scenario:** Generate a normal workload, inject latency or failure, inspect metrics/logs/traces and alert transitions, then restore service and verify recovery.

**Engineering value:** Observability is about answering why a system is behaving badly, not just decorating a dashboard. Recovery is measured against service signals.

**Boundary:** Historical acceptance is not current clearance. Full updated runtime still blocked by Grafana plugin vulnerability checks; no exceptions added.

[Historical integration run](https://github.com/Mishkaaass/observability-platform/actions/runs/47648143268) · [Current remediation](https://github.com/Mishkaaass/observability-platform/pull/31) · [Deep dive](docs/ENGINEERING-GUIDE.md#observability-platform)

</details>

### [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform)

**Distributed backend reliability.** Independent services can fail between processing an event and recording its consumption. Retries and duplicate events can corrupt business state if unhandled.

`Kafka · Python · PostgreSQL · Docker · FastAPI`

<details>
<summary><strong>How the system works · what to test · engineering value</strong></summary>

**Architecture:** Producer → Kafka topic/partition → consumer group → PostgreSQL transaction → offset commit; invalid event → dead-letter handling

Kafka retains and delivers events independently of consumers. Durable idempotency protects business records when a committed event is replayed. Consumer crashes between database commit and offset commit are expected failure modes, not proof of exactly-once transport.

**Hands-on scenario:** Pause consumers, observe lag, crash after a database commit, restart and replay; check that business records are not duplicated and invalid events are isolated.

**Engineering value:** At-least-once delivery needs idempotent effects and explicit recovery. Consumer offsets alone do not guarantee business consistency.

**Boundary:** Real local Kafka/PostgreSQL lab, not a production cluster. Current Grafana plugin security blocker remains open.

[Historical Kafka CI](https://github.com/Mishkaaass/event-driven-platform/actions/runs/47707013905) · [Current remediation](https://github.com/Mishkaaass/event-driven-platform/pull/13) · [Deep dive](docs/ENGINEERING-GUIDE.md#event-driven-platform)

</details>

### [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template)

**Reusable engineering foundation.** Every new repository otherwise repeats environment setup, test wiring and security configuration, leading to inconsistent engineering standards.

`Python · FastAPI · Docker · GitHub Actions · Trivy · Gitleaks`

<details>
<summary><strong>How the system works · what to test · engineering value</strong></summary>

**Architecture:** Template repository → isolated Python environment or container → quality/tests/secrets/dependencies/image/API gates → approved delivery

A small FastAPI sample makes the template runnable. A local venv separates dependencies from system Python, containers package the runtime, and reusable CI checks make verification part of the default development path.

**Hands-on scenario:** Create a project from the template, run tests, start the sample, inspect the seven CI gates and customize the application without removing the controls.

**Engineering value:** A good template encodes practices that teams can repeat. Scanners support engineering judgement rather than replacing it.

**Boundary:** Reference starting point; real production projects require their own threat model, infrastructure and acceptance.

[Passing CI/CD](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50343858672) · [README verification](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621676991) · [Deep dive](docs/ENGINEERING-GUIDE.md#devsecops-starter-template)

</details>

---

## How the projects fit together

These are seven independent repositories, not one deployed distributed platform. Together they explore the engineering lifecycle from product and backend design to infrastructure, delivery, observability and recovery.

```mermaid
flowchart LR
    A[AutoGo: product and backend] --> B[Event-Driven: durable events]
    A --> C[CI/CD Lab: safe delivery]
    D[Terraform: infrastructure] --> C
    E[Starter: reusable baseline] --> C
    C --> F[Observability: evidence]
    F --> G[FleetOps: scoped recovery]
    G -. engineering feedback .-> A
```

<sub>Conceptual learning map; arrows show related engineering practices, not runtime dependencies.</sub>

| Engineering concern | How I approach it |
| --- | --- |
| Backend correctness | Durable data, explicit transitions, scoped APIs and idempotency |
| Delivery | Immutable artifacts, health gates, progressive changes and verified rollback |
| Infrastructure | Declarative plans, isolated environments and reproducible setup |
| Reliability | Real failures, measurable health, bounded recovery and evidence |
| Security | Least privilege, identity boundaries, secret isolation and blocking checks |

## Verification & project status

| Project | Evidence | Current boundary |
| --- | --- | --- |
| [FleetOps](https://github.com/Mishkaaass/fleet-management-platform) | [v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) · [5/5 release CI gates](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50334864940) · [actual browser capture](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50621794972) | Four-node isolated Linux reference environment; macOS/Windows are compatibility paths, not native acceptance. Not production fleet certification. |
| [AutoGo](https://github.com/Mishkaaass/autogo) | [Mobile build run](https://github.com/Mishkaaass/autogo/actions/runs/49358253000) · [Product gallery](https://github.com/Mishkaaass/autogo#product-gallery) | Synthetic data and test payments; no real commercial deployment or App Store publication. Optional monitoring dependencies remain under security review. |
| [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) | [7/7 maintenance PR gates](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50618327984) · [CD run](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50619291578) | Local educational Docker/Kubernetes environments; full live lab uses Linux reference tooling. |
| [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab) | [Latest verified quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258) · [CD run](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50622088698) | AWS API emulation and mock tests, not a live AWS deployment. Emulator behavior does not establish cloud production parity. |
| [Observability Platform](https://github.com/Mishkaaass/observability-platform) | [Historical integration run](https://github.com/Mishkaaass/observability-platform/actions/runs/47648143268) · [Current remediation](https://github.com/Mishkaaass/observability-platform/pull/31) | Historical acceptance is not current clearance. Full updated runtime still blocked by Grafana plugin vulnerability checks; no exceptions added. |
| [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) | [Historical Kafka CI](https://github.com/Mishkaaass/event-driven-platform/actions/runs/47707013905) · [Current remediation](https://github.com/Mishkaaass/event-driven-platform/pull/13) | Real local Kafka/PostgreSQL lab, not a production cluster. Current Grafana plugin security blocker remains open. |
| [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template) | [Passing CI/CD](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50343858672) · [README verification](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621676991) | Reference starting point; real production projects require their own threat model, infrastructure and acceptance. |

Evidence is tied to the linked revision and environment. A new dependency finding can invalidate a later candidate; a historical successful run is not a current security certification. See each repository's Actions and open PRs for current status.

## Explore the portfolio yourself

Every project has a README with prerequisites, startup instructions and its supported environment. The full Linux reference environments are local labs, not billable cloud deployments. macOS and Windows instructions distinguish native support, Docker Desktop and Linux guest paths where appropriate.

| If you want to understand… | Start with |
| --- | --- |
| Safe changes across multiple machines | [FleetOps](https://github.com/Mishkaaass/fleet-management-platform#quick-start) |
| A real end-to-end product idea | [AutoGo](https://github.com/Mishkaaass/autogo#quick-start) |
| What happens when a release fails | [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) |
| How cloud networks are modeled | [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab) |
| How to diagnose an incident | [Observability Platform](https://github.com/Mishkaaass/observability-platform) |
| How distributed consumers recover | [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) |
| How to start with a repeatable baseline | [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template) |

**[Read the complete engineering guide →](docs/ENGINEERING-GUIDE.md)** for the problem, component responsibilities, end-to-end flow, failure cases and interview questions for each project.

---

<div align="center">

**Build deliberately. Verify independently. Recover safely.**

Independent engineering portfolio · Real local execution · Synthetic data · Explicit verification boundaries

</div>
