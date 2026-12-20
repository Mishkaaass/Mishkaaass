<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/identity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/identity-light.svg">
  <img src="assets/identity-light.svg" alt="Moshe Bogo — Operations Engineer" width="100%">
</picture>

I work on Linux-based embedded systems, integration and automation. A lot of my work starts where a manual process stops scaling: provisioning machines, diagnosing failures, rolling out software and making the next run repeatable.

Outside work, I build backend services and operational systems to explore the same problems in environments anyone can run locally.

[**Systems**](#systems-i-build) &nbsp; / &nbsp; [**Engineering notes**](docs/ENGINEERING-GUIDE.md) &nbsp; / &nbsp; [**Repositories**](https://github.com/Mishkaaass?tab=repositories)

---

## Systems I build

### [FleetOps](https://github.com/Mishkaaass/fleet-management-platform) <sub>01 / SYSTEMS ENGINEERING</sub>

<a href="https://github.com/Mishkaaass/fleet-management-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/fleet-management-platform/302a10e8796ef002ec5b721a3c091e524800f8e6/fleetops-overview.png" width="100%" alt="FleetOps console captured during four-agent PostgreSQL browser acceptance"></a>

Fleet operations without a collection of manual SSH sessions. A Python control plane sends scoped jobs to Linux agents, records their outcomes and manages progressive rollouts. If a canary fails, the system restores the expected version and independently verifies the machine state.

<table>
<tr>
<td align="center" width="33%"><b>4 Linux agents</b><br><sub>isolated reference lab</sub></td>
<td align="center" width="33%"><b>96 passing tests</b><br><sub>v1.0.0 release review</sub></td>
<td align="center" width="33%"><b>15 guided milestones</b><br><sub>operator acceptance</sub></td>
</tr>
</table>

<sub>Python · Go · Linux · gRPC · mTLS · PostgreSQL</sub>

[**Repository →**](https://github.com/Mishkaaass/fleet-management-platform) &nbsp; [Release v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) &nbsp; [Browser acceptance](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50621794972) &nbsp; [Engineering notes](docs/ENGINEERING-GUIDE.md#fleetops)

---

### [AutoGo](https://github.com/Mishkaaass/autogo) <sub>02 / PRODUCT ENGINEERING</sub>

<table>
<tr>
<td width="56%" valign="middle">
<a href="https://github.com/Mishkaaass/autogo#product-gallery"><img src="assets/autogo-ui-sequence.gif" width="100%" alt="Animated sequence of original AutoGo browser screenshots: service selection, checkout, customer tracking and provider screens"></a>
</td>
<td width="44%" valign="middle">

A car-service marketplace with separate customer and provider experiences. The backend coordinates bookings, assignment, live status updates, work completion and simulated payments.

The interesting part is keeping both sides consistent when requests fail, a client reconnects or an event is retried.

<sub>React · TypeScript · NestJS · PostgreSQL · WebSockets</sub>

[**Repository →**](https://github.com/Mishkaaass/autogo)

[Mobile builds](https://github.com/Mishkaaass/autogo/actions/runs/49358253000) · [Integration](https://github.com/Mishkaaass/autogo/actions/runs/50624118320)

</td>
</tr>
</table>

<sub>Animated sequence assembled from the project's original browser captures; fictional demo data, earlier UI revisions, not a live screen recording.</sub>

---

### Infrastructure, delivery & reliability

<table>
<tr>
<td width="50%" valign="top">

### [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab)

<a href="https://github.com/Mishkaaass/ci-cd-lab"><img src="https://raw.githubusercontent.com/Mishkaaass/ci-cd-lab/e422b982eba2630e7523c5afc27139d4e88ae899/docs/assets/opsboard-showcase-preview.png" width="100%" alt="CI/CD Lab — project interface"></a>

Reject a bad release before it takes traffic. Promote a healthy image, roll back, and reconcile Kubernetes state through GitOps.

<sub>Docker · GitHub Actions · Kubernetes · Argo CD</sub>

[Code](https://github.com/Mishkaaass/ci-cd-lab) · [Verified CI](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50622572986) · [CD](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50623045600)

</td>
<td width="50%" valign="top">

### [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab)

<a href="https://github.com/Mishkaaass/terraform-aws-lab"><img src="https://raw.githubusercontent.com/Mishkaaass/terraform-aws-lab/99e07e6174e9ebe90f725313a7cf28afb5a8b058/docs/assets/infrastructure-studio-system-map.png" width="100%" alt="Terraform AWS Lab — project interface"></a>

Inspect network topology and permissions; plan, apply and verify infrastructure in an isolated AWS API emulator without touching a cloud account.

<sub>Terraform · VPC · IAM · Floci</sub>

[Code](https://github.com/Mishkaaass/terraform-aws-lab) · [Quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Observability Platform](https://github.com/Mishkaaass/observability-platform)

<a href="https://github.com/Mishkaaass/observability-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/observability-platform/5461660a160883553141b360100d8bcdb4912911/docs/assets/control-center-dark.jpg" width="100%" alt="Observability Platform — project interface"></a>

Create a failure, follow its metrics, logs and traces, then check whether service health has actually recovered.

<sub>Prometheus · Grafana · Loki · Tempo · OpenTelemetry</sub>

[Code](https://github.com/Mishkaaass/observability-platform) · [Current maintenance](https://github.com/Mishkaaass/observability-platform/pull/31)

</td>
<td width="50%" valign="top">

### [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform)

<a href="https://github.com/Mishkaaass/event-driven-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/event-driven-platform/a37af0b827a4cf8bc47f118aafe5e9994f2fcf6a/docs/assets/engineering-studio.png" width="100%" alt="Event-Driven Platform — project interface"></a>

Crash a consumer after a database commit, replay the Kafka event, and verify the business effect happens only once.

<sub>Kafka · Python · FastAPI · PostgreSQL</sub>

[Code](https://github.com/Mishkaaass/event-driven-platform) · [Current maintenance](https://github.com/Mishkaaass/event-driven-platform/pull/13)

</td>
</tr>
</table>

**[DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template)** — a reusable FastAPI starting point with a local development environment, containers and seven automated quality and security gates. [CI/CD](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593)

<sub>All six system previews come from the repositories themselves. They show local demonstration environments, not production customer data.</sub>

## What I work with

| Area | Tools |
| :--- | :--- |
| **Software** | Python, Go, TypeScript, FastAPI, NestJS, REST, gRPC |
| **Systems** | Linux, shell, systemd, SSH, embedded-system integration, provisioning |
| **Data & events** | PostgreSQL, Kafka |
| **Infrastructure** | Docker, Kubernetes, Terraform, networking |
| **Delivery & reliability** | GitHub Actions, Argo CD, Prometheus, Grafana, OpenTelemetry |

## Engineering notes

I keep the longer explanations out of the profile. The [**engineering guide**](docs/ENGINEERING-GUIDE.md) covers the architecture, data flow, failure scenarios and verification steps for each repository.

Some of the questions I worked through:

- How do you prove a rollback restored the machine, rather than just returning exit code zero?
- What happens when a consumer commits to the database but crashes before committing its Kafka offset?
- When should a deployment switch traffic, and when should it leave the working version alone?

<details>
<summary>Reproducing the systems and interpreting the evidence</summary>

These are independent engineering projects. The documented reference environments use isolated local workloads and fictional data. AutoGo commerce flows are simulated; the Terraform AWS path uses an emulator. Native macOS and Windows support varies by repository. Historical test runs are evidence for the linked revision, not a current security certification. The two monitoring repositories have ongoing upstream dependency remediation; see their linked maintenance PRs. No paid account or production infrastructure is needed for the local reference labs.

</details>

<sub>Build notes, launch instructions and verification are in the individual repositories.</sub>
