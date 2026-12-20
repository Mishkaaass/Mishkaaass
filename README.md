<div align="center">
<img src="assets/control-hero.svg" alt="Moshe Bogo — Operations Engineer | Software, Linux systems and automation" width="100%">

**Software engineering · Linux systems · Automation · Infrastructure**

[**Explore projects**](#systems-in-action) &nbsp; / &nbsp; [**Failure lab**](#engineering-under-failure) &nbsp; / &nbsp; [**Stack**](#tech-stack) &nbsp; / &nbsp; [**Engineering guide**](docs/ENGINEERING-GUIDE.md) &nbsp; / &nbsp; [**All repositories**](https://github.com/Mishkaaass?tab=repositories)
</div>

I build software and automation for real operational problems: provisioning, deployment, diagnostics and recovery. My work brings backend engineering and Linux system integration together with reliable delivery and observability.

<img src="assets/control-divider.svg" alt="" width="100%">

## Systems in action

Seven independent engineering projects. Explore the source, run the local environment, and inspect how each system behaves.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/fleet-management-platform"><img src="assets/control-fleet.svg" alt="FleetOps — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/fleet-management-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/fleet-management-platform/302a10e8796ef002ec5b721a3c091e524800f8e6/fleetops-overview.png" alt="FleetOps — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/fleet-management-platform">FleetOps</a></h3>
<p>Manage Linux agents, scoped jobs, inventory, canary rollouts, rollback and verified recovery.</p>
<p><sub>Python · Go · gRPC · PostgreSQL</sub></p>
<p><a href="https://github.com/Mishkaaass/fleet-management-platform"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0">Release</a> · <a href="https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50623246759">Checks</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/autogo"><img src="assets/control-autogo.svg" alt="AutoGo — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/autogo"><img src="assets/autogo-preview.gif" alt="AutoGo — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/autogo">AutoGo</a></h3>
<p>Connect customers and mobile automotive professionals through booking, assignment, tracking and completion.</p>
<p><sub>React · NestJS · PostgreSQL · WebSockets</sub></p>
<p><a href="https://github.com/Mishkaaass/autogo"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/autogo#product-gallery">Gallery</a> · <a href="https://github.com/Mishkaaass/autogo/tree/main/mobile">Mobile</a> · <a href="https://github.com/Mishkaaass/autogo/actions/runs/50624118320">Checks</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/ci-cd-lab"><img src="assets/control-delivery.svg" alt="CI/CD Lab — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/ci-cd-lab"><img src="assets/delivery-preview.gif" alt="CI/CD Lab — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/ci-cd-lab">CI/CD Lab</a></h3>
<p>Block unhealthy releases, switch traffic safely, prove rollback and reconcile Kubernetes state.</p>
<p><sub>Docker · GitHub Actions · Kubernetes · Argo CD</sub></p>
<p><a href="https://github.com/Mishkaaass/ci-cd-lab"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50622572986">CI</a> · <a href="https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50623045600">CD</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/terraform-aws-lab"><img src="assets/control-terraform.svg" alt="Terraform AWS Lab — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/terraform-aws-lab"><img src="https://raw.githubusercontent.com/Mishkaaass/terraform-aws-lab/99e07e6174e9ebe90f725313a7cf28afb5a8b058/docs/assets/infrastructure-studio-system-map.png" alt="Terraform AWS Lab — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/terraform-aws-lab">Terraform AWS Lab</a></h3>
<p>Explore VPC and IAM boundaries and inspect infrastructure in an isolated AWS API emulator.</p>
<p><sub>Terraform · VPC · IAM · Floci</sub></p>
<p><a href="https://github.com/Mishkaaass/terraform-aws-lab"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258">CI</a> · <a href="https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50622088698">CD</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/observability-platform"><img src="assets/control-observe.svg" alt="Observability Platform — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/observability-platform"><img src="https://raw.githubusercontent.com/Mishkaaass/observability-platform/5461660a160883553141b360100d8bcdb4912911/docs/assets/control-center.jpg" alt="Observability Platform — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/observability-platform">Observability Platform</a></h3>
<p>Inject failures, correlate metrics, logs and traces, and prove recovery with real signals.</p>
<p><sub>Prometheus · Grafana · Loki · Tempo · OpenTelemetry</sub></p>
<p><a href="https://github.com/Mishkaaass/observability-platform"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/observability-platform/actions/runs/50637408248">PR checks</a> · <a href="https://github.com/Mishkaaass/observability-platform/actions/runs/50638692715">Main run</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/event-driven-platform"><img src="assets/control-events.svg" alt="Event-Driven Platform — animated conceptual system flow" width="100%"></a>
<a href="https://github.com/Mishkaaass/event-driven-platform"><img src="assets/events-preview.gif" alt="Event-Driven Platform — actual application preview" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/event-driven-platform">Event-Driven Platform</a></h3>
<p>Crash a consumer between database and offset commits, replay Kafka events and verify deduplication.</p>
<p><sub>Kafka · Python · FastAPI · PostgreSQL</sub></p>
<p><a href="https://github.com/Mishkaaass/event-driven-platform"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/event-driven-platform/actions/runs/50637365864">CI/CD</a> · <a href="https://github.com/Mishkaaass/event-driven-platform/releases">Releases</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Mishkaaass/devops-starter-template"><img src="assets/control-starter.svg" alt="DevSecOps Starter — animated conceptual system flow" width="100%"></a>
<h3><a href="https://github.com/Mishkaaass/devops-starter-template">DevSecOps Starter</a></h3>
<p>A reusable FastAPI service template with containers, tests, vulnerability scans and a verified release pipeline.</p>
<p><sub>FastAPI · Docker · GitHub Actions · Security</sub></p>
<p><a href="https://github.com/Mishkaaass/devops-starter-template"><b>Explore repository →</b></a> · <a href="https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593">CI/CD</a></p>
</td>
<td width="50%" valign="top">
<h3>Start here</h3>
<p><b>Explore a system, not just a screenshot.</b></p>
<p>Run a project locally using its setup guide, introduce a controlled failure, then inspect the application's behavior and its verification evidence.</p>
<p><a href="docs/ENGINEERING-GUIDE.md"><b>Engineering guide →</b></a><br><a href="https://github.com/Mishkaaass?tab=repositories">Browse source repositories →</a></p>
</td>
</tr>
</table>

<sub>Application previews use original repository screenshots. Animated GIF previews are sequences of arranged still captures, not recordings of live sessions. The schematic animations are conceptual artwork, not live telemetry.</sub>

<img src="assets/control-divider.svg" alt="" width="100%">

## Engineering under failure

<img src="assets/control-failure.svg" alt="Conceptual scenarios: reject an unhealthy release, replay events after a consumer crash, and recover from an unsafe fleet rollout" width="100%">

| Try this | What to verify |
| :--- | :--- |
| [CI/CD Lab](https://github.com/Mishkaaass/ci-cd-lab) — reject a failed candidate | The working version continues serving traffic. |
| [Event-Driven Platform](https://github.com/Mishkaaass/event-driven-platform) — crash after a database commit | Replayed events do not duplicate business records. |
| [FleetOps](https://github.com/Mishkaaass/fleet-management-platform) — verify a canary rollout | Machine state is verified independently of the command result. |

[**Read the engineering guide →**](docs/ENGINEERING-GUIDE.md) — architecture, failure scenarios, testing and implementation notes.

<img src="assets/control-divider.svg" alt="" width="100%">

## Tech stack

<img src="assets/technology-grid.svg" alt="Linux, Python, Go, TypeScript, Docker, Kubernetes, Terraform, GitHub Actions, PostgreSQL, Kafka, Prometheus, Grafana" width="100%">

| Software &amp; systems | Infrastructure &amp; reliability |
| :--- | :--- |
| Python · Go · TypeScript · FastAPI · NestJS · React | Docker · Kubernetes · Terraform · Argo CD |
| Linux · systemd · SSH · shell · embedded integration | GitHub Actions · Prometheus · Grafana · Loki · Tempo |
| PostgreSQL · Kafka · REST · gRPC | OpenTelemetry · networking · release security |

## How I build

<img src="assets/engineering-flow.svg" alt="Build, verify, deliver, observe, recover — a conceptual engineering workflow" width="100%">

I care about what a system actually does when a process crashes, a dependency fails, or a release needs to be reverted. The projects provide local setup instructions and revision-specific verification evidence.

<details>
<summary><b>Environment and verification</b></summary>

The seven projects are independent local reference implementations using fictional data. AutoGo payments are simulated, and the Terraform local lab emulates AWS APIs. The monitoring projects use a reviewed shared Grafana source image; see [its source and integration evidence](https://github.com/Mishkaaass/event-driven-platform/actions/runs/50633125205) and each repository's security policy. Linux/amd64 is the verified reference for that custom image; native arm64 is not certified. CI evidence refers to the linked revision, not a production security certification. See each repository for platform support and setup instructions.

</details>

<img src="assets/control-footer.svg" alt="Build with purpose. Verify with evidence." width="100%">

<div align="center"><sub>Original media · Source code · Reproducible local systems · Moshe Bogo</sub></div>
