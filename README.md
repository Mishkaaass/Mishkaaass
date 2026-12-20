# Moshe Bogo

**Operations Engineer**  
Software engineering · Linux systems · Automation

I work with Linux systems, integration and automation. Most of my projects start with something I want to make less manual: provisioning a machine, deploying a release, keeping services reliable, or finding out why something broke.

I build the software around those problems and test it against real local workloads and controlled failures.

[Selected work](#selected-work) · [Engineering notes](docs/ENGINEERING-GUIDE.md) · [All repositories](https://github.com/Mishkaaass?tab=repositories)

---

## Selected work

<table>
<tr>
<td width="50%" valign="top">

<sub>SYSTEMS ENGINEERING</sub>

### [FleetOps](https://github.com/Mishkaaass/fleet-management-platform)

<a href="https://github.com/Mishkaaass/fleet-management-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/fleet-management-platform/302a10e8796ef002ec5b721a3c091e524800f8e6/fleetops-overview.png" alt="FleetOps project interface" width="100%"></a>

A control plane for Linux machines. Scoped operations, canary rollouts, health-driven recovery and exact rollback, with an audit trail.

<sub>Python · Go · gRPC · PostgreSQL · mTLS</sub>

[Source &amp; setup](https://github.com/Mishkaaass/fleet-management-platform) · [Release v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) · [Acceptance](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50623246759)

</td>
<td width="50%" valign="top">

<sub>PRODUCT & BACKEND</sub>

### [AutoGo](https://github.com/Mishkaaass/autogo)

<a href="https://github.com/Mishkaaass/autogo"><img src="https://raw.githubusercontent.com/Mishkaaass/autogo/5862fa1108ac7e478ee4ad143806b80fc9a44dbd/docs/media/storefront.png" alt="AutoGo project interface" width="100%"></a>

A mobile car-service marketplace, from booking and provider assignment to live status updates and service completion.

<sub>TypeScript · React · NestJS · PostgreSQL</sub>

[Source &amp; setup](https://github.com/Mishkaaass/autogo) · [Integration](https://github.com/Mishkaaass/autogo/actions/runs/50623473459) · [Mobile builds](https://github.com/Mishkaaass/autogo/actions/runs/49358253000)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>DELIVERY ENGINEERING</sub>

### [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab)

<a href="https://github.com/Mishkaaass/ci-cd-lab"><img src="https://raw.githubusercontent.com/Mishkaaass/ci-cd-lab/e422b982eba2630e7523c5afc27139d4e88ae899/docs/assets/opsboard-showcase-preview.png" alt="CI/CD Lab project interface" width="100%"></a>

A broken release is rejected before it receives traffic. A healthy candidate is promoted; rollback and GitOps reconciliation are verified.

<sub>GitHub Actions · Docker · Kubernetes · Argo CD</sub>

[Source &amp; setup](https://github.com/Mishkaaass/ci-cd-lab) · [CI](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50622572986) · [CD](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50623045600)

</td>
<td width="50%" valign="top">

<sub>SITE RELIABILITY</sub>

### [Observability Platform](https://github.com/Mishkaaass/observability-platform)

<a href="https://github.com/Mishkaaass/observability-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/observability-platform/5461660a160883553141b360100d8bcdb4912911/docs/assets/control-center-dark.jpg" alt="Observability Platform project interface" width="100%"></a>

An incident investigation lab: generate traffic, correlate metrics, logs and traces, inspect alerts and verify recovery.

<sub>Prometheus · Grafana · Loki · Tempo · OpenTelemetry</sub>

[Source &amp; setup](https://github.com/Mishkaaass/observability-platform) · [Verification & maintenance](https://github.com/Mishkaaass/observability-platform/pull/31)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>INFRASTRUCTURE AS CODE</sub>

### [Terraform AWS Lab](https://github.com/Mishkaaass/terraform-aws-lab)

<a href="https://github.com/Mishkaaass/terraform-aws-lab"><img src="https://raw.githubusercontent.com/Mishkaaass/terraform-aws-lab/99e07e6174e9ebe90f725313a7cf28afb5a8b058/docs/assets/infrastructure-studio-system-map.png" alt="Terraform AWS Lab project interface" width="100%"></a>

Explore network boundaries and IAM, then plan, apply, inspect and destroy infrastructure against an isolated AWS API emulator.

<sub>Terraform · VPC · IAM · Floci</sub>

[Source &amp; setup](https://github.com/Mishkaaass/terraform-aws-lab) · [Quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258)

</td>
<td width="50%" valign="top">

<sub>DISTRIBUTED SYSTEMS</sub>

### [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform)

<a href="https://github.com/Mishkaaass/event-driven-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/event-driven-platform/a37af0b827a4cf8bc47f118aafe5e9994f2fcf6a/docs/assets/engineering-studio.png" alt="Event-Driven Platform project interface" width="100%"></a>

Crash a Kafka consumer after its database commit, replay the event and verify that business records are not duplicated.

<sub>Kafka · Python · FastAPI · PostgreSQL</sub>

[Source &amp; setup](https://github.com/Mishkaaass/event-driven-platform) · [Verification & maintenance](https://github.com/Mishkaaass/event-driven-platform/pull/13)

</td>
</tr>
</table>

### [DevSecOps Starter Template](https://github.com/Mishkaaass/devops-starter-template)

A reusable starting point for backend projects: a runnable FastAPI service, isolated dependencies, container packaging and seven quality and security checks. [Source &amp; setup](https://github.com/Mishkaaass/devops-starter-template) · [CI/CD](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593)

<sub>Project images are existing repository captures from local demonstration environments; they are not live telemetry.</sub>

## Engineering focus

| | |
| :--- | :--- |
| **Backend** | Python, Go, TypeScript, REST/gRPC, PostgreSQL, Kafka |
| **Systems** | Linux, shell, embedded-system integration, provisioning, diagnostics |
| **Infrastructure** | Docker, Kubernetes, Terraform, networking |
| **Delivery** | GitHub Actions, Argo CD, image scanning, rollout and rollback |
| **Reliability** | Prometheus, Grafana, Loki, Tempo, OpenTelemetry |

## Under the hood

[**Read my engineering notes**](docs/ENGINEERING-GUIDE.md) — architecture, component responsibilities, failure scenarios and how to reproduce the tests for all seven repositories.

A few details worth exploring:

- [FleetOps](https://github.com/Mishkaaass/fleet-management-platform): how a controller verifies the state of a machine independently of a successful command.
- [Event-Driven](https://github.com/Mishkaaass/event-driven-platform): the failure window between a database commit and a Kafka offset commit.
- [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab): the difference between switching traffic and reconciling desired state.
- [Observability](https://github.com/Mishkaaass/observability-platform): how an apparently reachable service can still violate its reliability target.

<details>
<summary>Project scope &amp; verification</summary>

These are independent engineering projects, not a single production deployment. The reference environments are isolated local labs using synthetic workloads. AutoGo uses test commerce flows; Terraform's local AWS path is emulated. Evidence is tied to its tested revision. Observability and Event-Driven have ongoing upstream runtime-security remediation; see the linked PRs above. Each repository documents its setup, constraints and current verification.

</details>

---

<sub>Source code, setup instructions and verification evidence are public in the linked repositories.</sub>
