# Engineering guide — Moshe Bogo

A practical walkthrough of the ten independent engineering projects. Use this to prepare for technical interviews or to reproduce the engineering exercises. Each linked repository is authoritative for its actual startup commands, constraints and verification.

## Read this first

The projects are local educational reference systems. They use real implementations and synthetic data, not an invented production customer fleet or live commercial service. A historical verified revision and a current branch may have different security outcomes. Do not bypass scanners, signatures, permissions or environment checks to force a demo.

## FleetOps

[Source and README](https://github.com/Mishkaaass/fleet-management-platform) · [v1.0.0](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0) · [5/5 release CI gates](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50334864940) · [actual browser capture](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50621794972)

### FleetOps: problem and value

Individual SSH sessions do not scale into reliable, auditable fleet changes. Operators need to know which nodes were touched, which version is running, and whether recovery actually worked.

A successful command is not the same as a verified system state. Control-plane identity, bounded execution and independent readback are essential.

### FleetOps: end-to-end data and control flow

```text
Browser operator → Python controller → authenticated gRPC/mTLS → isolated Linux agents → persistent job and audit state
```

The control plane scopes jobs and records outcomes. Go helpers execute fixed machine operations; PostgreSQL persists fleet state. Progressive deployment limits the first change to a canary. Independent health and digest checks decide whether to continue or roll back.

### FleetOps: hands-on verification

Run the four-agent lab, discover nodes, intentionally fail a canary, verify exact rollback and inspect the audit trail.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### FleetOps: interview questions

**Why mTLS instead of relying on network reachability?**

A client certificate authenticates the peer; role/scope authorization is still required to determine what it may do.

**Why use a canary?**

Reduce the number of nodes exposed to an unverified change; expand only after health and identity are verified.

**What proves rollback?**

Independent observations of expected versions/digests and health, not just a successful rollback command.

### FleetOps: scope and limitations

Four-node isolated Linux reference environment; macOS/Windows are compatibility paths, not native acceptance. Not production fleet certification.

---

## AutoGo

[Source and README](https://github.com/Mishkaaass/autogo) · [Mobile build run](https://github.com/Mishkaaass/autogo/actions/runs/49358253000) · [Product gallery](https://github.com/Mishkaaass/autogo#product-gallery)

### AutoGo: problem and value

A customer needs automotive service at their location and a professional needs a coordinated booking, assignment and arrival workflow.

A marketplace is not just a front end. Consistent state transitions, authorization, transactional boundaries and recovery make the product reliable.

### AutoGo: end-to-end data and control flow

```text
React/PWA → NestJS API → PostgreSQL transaction → assignment and WebSocket updates → customer and partner interfaces
```

The API owns booking state and business rules. PostgreSQL records the durable transaction. Live updates inform both roles; optional Kafka and observability labs explore asynchronous delivery and troubleshooting. Payment and movement in the local demo are simulated where documented.

### AutoGo: hands-on verification

Create a booking, accept it as a provider, follow the journey, complete the service and inspect the operator view. Explore separate mobile build candidates.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### AutoGo: interview questions

**Why PostgreSQL for bookings?**

A durable transaction records related changes consistently; websocket notifications are not the source of truth.

**What if live updates disconnect?**

Recover from durable server-side state rather than treating missed UI events as missing business records.

**What is simulated?**

Local payments and tracking scenarios as documented; there is no claim of a live paid marketplace.

### AutoGo: scope and limitations

Synthetic data and test payments; no real commercial deployment or App Store publication. Optional monitoring dependencies remain under security review.

---

## CI/CD Lab

[Source and README](https://github.com/Mishkaaass/ci-cd-lab) · [Verified main CI](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50622572986) · [CD run](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50623045600)

### CI/CD Lab: problem and value

Deploying a new build directly to the live service can make an unhealthy version visible to users and leave operators unsure how to recover.

Delivery is a controlled change of state, not merely a build-and-push job. Immutable artifacts and verified rollback reduce risk.

### CI/CD Lab: end-to-end data and control flow

```text
Git commit → GitHub Actions tests and security gates → immutable container → readiness verification → blue/green traffic switch or rollback; Git desired state → Argo CD reconciliation
```

Blue/green keeps the existing deployment serving until the candidate passes readiness and identity checks. GitOps separately demonstrates Kubernetes desired-state reconciliation. Security gates scan dependencies, secrets, containers and isolated API behavior before delivery.

### CI/CD Lab: hands-on verification

Run the live showcase; reject a broken candidate, promote a healthy one, verify rollback and cause Kubernetes replica drift so Argo CD reconciles it.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### CI/CD Lab: interview questions

**Why blue/green?**

An existing environment continues serving while another is validated, making promotion and reversal explicit.

**How is GitOps different from CI?**

CI validates and builds artifacts. A GitOps controller reconciles runtime state to declarative Git state.

**What if readiness fails?**

Do not switch traffic; keep the known working environment and investigate the candidate.

### CI/CD Lab: scope and limitations

Local educational Docker/Kubernetes environments; full live lab uses Linux reference tooling.

---

## Terraform AWS Lab

[Source and README](https://github.com/Mishkaaass/terraform-aws-lab) · [Latest verified quality gates](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258) · [CD run](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50622088698)

### Terraform AWS Lab: problem and value

Manual cloud infrastructure is hard to reproduce, review and validate without creating billable resources or accidentally changing real accounts.

IaC makes infrastructure reviewable and repeatable; a plan is not an authorization to target a real account.

### Terraform AWS Lab: end-to-end data and control flow

```text
Versioned HCL → format/validate and mock tests → plan → isolated Floci AWS API emulator → verify topology → destroy lab resources
```

Terraform expresses desired infrastructure. Provider APIs enact it, state tracks resource identity, and plans expose changes before apply. The Studio helps visualize routing, network boundaries, IAM and security groups; the optional real lab uses guarded local emulation.

### Terraform AWS Lab: hands-on verification

Open the Studio, inspect VPC/subnets/routes, review a plan, apply to the local emulator, verify the resources and destroy only lab state.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### Terraform AWS Lab: interview questions

**What are configuration, plan and state?**

Configuration declares intent, the plan describes proposed operations, and state maps declared resources to tracked identities.

**Why use an emulator?**

Exercise provider/API behavior without real account mutations or cloud bills; it cannot prove full AWS parity.

**How does drift happen?**

Runtime infrastructure differs from the declaration. Review the plan and ownership before changing it.

### Terraform AWS Lab: scope and limitations

AWS API emulation and mock tests, not a live AWS deployment. Emulator behavior does not establish cloud production parity.

---

## Observability Platform

[Source and README](https://github.com/Mishkaaass/observability-platform) · [Historical integration run](https://github.com/Mishkaaass/observability-platform/actions/runs/47648143268) · [Current remediation](https://github.com/Mishkaaass/observability-platform/pull/31)

### Observability Platform: problem and value

A running service can still be slow, unreliable or failing. Operators need evidence of user impact and a way to isolate the cause.

Observability is about answering why a system is behaving badly, not just decorating a dashboard. Recovery is measured against service signals.

### Observability Platform: end-to-end data and control flow

```text
Instrumented workload → metrics/logs/traces → Prometheus/Loki/Tempo → Grafana and Alertmanager → incident investigation → measured recovery
```

Metrics quantify latency, errors and throughput; logs explain local events; traces connect work across requests. The collector routes telemetry. Alert rules turn sustained symptoms into actionable signals. Controlled fault scenarios let an operator compare healthy, degraded and recovered states.

### Observability Platform: hands-on verification

Generate a normal workload, inject latency or failure, inspect metrics/logs/traces and alert transitions, then restore service and verify recovery.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### Observability Platform: interview questions

**Metrics versus logs versus traces?**

Metrics quantify behavior, logs describe events, and traces correlate execution paths.

**What makes an alert useful?**

It should indicate an actionable symptom or risk over an appropriate window and have a response path.

**Why is recovery not simply a restart?**

A restart is an action; restored latency, errors and health provide evidence of recovery.

### Observability Platform: scope and limitations

The shared Grafana source image passed both stack integrations and was published in [run 50633125205](https://github.com/Mishkaaass/event-driven-platform/actions/runs/50633125205). The protected maintenance PR passed [all seven checks](https://github.com/Mishkaaass/observability-platform/actions/runs/50637408248) and merged. [Post-merge CI/CD](https://github.com/Mishkaaass/observability-platform/actions/runs/50638692715) records current main evidence. Two Tempo pseudo-version findings have an exact-image, source-proven fixed-status review; raw findings remain visible. Linux/amd64 is the verified reference.

---

## Event-Driven Platform

[Source and README](https://github.com/Mishkaaass/event-driven-platform) · [Historical Kafka CI](https://github.com/Mishkaaass/event-driven-platform/actions/runs/47707013905) · [Current remediation](https://github.com/Mishkaaass/event-driven-platform/pull/13)

### Event-Driven Platform: problem and value

Independent services can fail between processing an event and recording its consumption. Retries and duplicate events can corrupt business state if unhandled.

At-least-once delivery needs idempotent effects and explicit recovery. Consumer offsets alone do not guarantee business consistency.

### Event-Driven Platform: end-to-end data and control flow

```text
Producer → Kafka topic/partition → consumer group → PostgreSQL transaction → offset commit; invalid event → dead-letter handling
```

Kafka retains and delivers events independently of consumers. Durable idempotency protects business records when a committed event is replayed. Consumer crashes between database commit and offset commit are expected failure modes, not proof of exactly-once transport.

### Event-Driven Platform: hands-on verification

Pause consumers, observe lag, crash after a database commit, restart and replay; check that business records are not duplicated and invalid events are isolated.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### Event-Driven Platform: interview questions

**What if a consumer crashes after committing the database?**

It can replay the event because the offset was not committed. A durable idempotency record prevents repeating the business effect.

**What does Kafka lag measure?**

The difference between available and committed consumer offsets; it reflects backlog, not necessarily user-visible latency.

**What is a dead-letter path?**

A way to isolate invalid or repeatedly failing events with enough context to investigate without blocking unrelated work.

### Event-Driven Platform: scope and limitations

Real local Kafka/PostgreSQL lab, not a production cluster. The shared Grafana image and its evidence-scoped review passed [main CI/CD](https://github.com/Mishkaaass/event-driven-platform/actions/runs/50637365864) after protected merge. See SECURITY.md and image sources in the repository.

---

## DevSecOps Starter Template

[Source and README](https://github.com/Mishkaaass/devops-starter-template) · [Passing CI/CD](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593) · [README verification](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621676991)

### DevSecOps Starter Template: problem and value

Every new repository otherwise repeats environment setup, test wiring and security configuration, leading to inconsistent engineering standards.

A good template encodes practices that teams can repeat. Scanners support engineering judgement rather than replacing it.

### DevSecOps Starter Template: end-to-end data and control flow

```text
Template repository → isolated Python environment or container → quality/tests/secrets/dependencies/image/API gates → approved delivery
```

A small FastAPI sample makes the template runnable. A local venv separates dependencies from system Python, containers package the runtime, and reusable CI checks make verification part of the default development path.

### DevSecOps Starter Template: hands-on verification

Create a project from the template, run tests, start the sample, inspect the seven CI gates and customize the application without removing the controls.

Compare the intended state with independently observed outcomes. Inspect the actual code and test output rather than relying on a screenshot or success label.

### DevSecOps Starter Template: interview questions

**Why isolate Python dependencies?**

A project-local environment avoids modifying system Python and makes requirements reproducible.

**Why multiple CI gates?**

Unit tests, dependency checks, secret checks, image checks and API tests cover different failure classes.

**Is passing CI equivalent to production approval?**

No. Deployment context, configuration, identities and operational acceptance still matter.

### DevSecOps Starter Template: scope and limitations

Reference starting point; real production projects require their own threat model, infrastructure and acceptance.


## Cloud-Native Platform

[Source and README](https://github.com/Mishkaaass/cloud-native-platform) · [Stable v1.0.0](https://github.com/Mishkaaass/cloud-native-platform/releases/tag/v1.0.0) · [Hosted console acceptance](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50757388854) · [Latest diagnostic-fix PR verification](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50768599011)

### Cloud-Native Platform: problem and value

A container image does not provide workload scheduling, service discovery, least-privilege communication, scaling or recovery by itself. This lab makes those separate responsibilities observable and experimentally verifiable without spending money on cloud infrastructure.

### Cloud-Native Platform: end-to-end flow

```text
Client -> Kubernetes Service -> ready Go gateway Pods -> authenticated private inventory Service
HPA -> observed CPU utilization -> Deployment replicas
Helm -> controlled release / readiness-gated rollback
Argo CD -> exact Git revision -> live-state reconciliation (separate GitOps lab)
Terraform -> candidate VPC / EKS / IAM / KMS / ECR design
```

The local console reads observed Kubernetes objects and invokes allowlisted, ownership-scoped drills. It shows Secret references, never Secret values. Run the isolation check, delete one gateway Pod through the recovery drill, generate bounded CPU load, measure a canary, then deliberately reject a broken readiness release. Use a separate GitOps-owned cluster for selector drift and reconciliation.

### Cloud-Native Platform: interview questions

**What decides whether a Pod receives traffic?** Readiness and Service selection determine ready endpoints; a running container alone is insufficient.

**What is HPA measuring?** CPU utilization relative to resource requests, not a percentage of the entire machine. HPA adds workload replicas, not nodes.

**Why distinguish Helm and Argo ownership?** One desired-state owner prevents competing controllers. Helm atomic rollback and Argo live-state reconciliation are different mechanisms.

**What does the security drill prove?** The paired same-node authorized control and restricted probe establish the observed network behavior in the actual local cluster. A Secret reference is not proof of rotation or external vault integration.

### Cloud-Native Platform: scope and limitations

Linux/amd64 is the verified reference. No live EKS deployment, cloud cost, external vault, production certification or real AWS apply. Mocked Terraform contracts are not cloud acceptance. The v1.0.0 release has independent local workload verification; newer console acceptance has passed hosted CI and remains pending independent local review. See the repository for current requirements and environmental blockers.

---

## High-Performance Backend · PerfLab

[Source and README](https://github.com/Mishkaaass/high-performance-backend) · [Protected main acceptance](https://github.com/Mishkaaass/high-performance-backend/actions/runs/51579937692) · [Workshop](https://github.com/Mishkaaass/high-performance-backend/blob/main/docs/WORKSHOP.md) · [Hebrew learning guide](https://github.com/Mishkaaass/high-performance-backend/blob/main/docs/LEARN-HE.md)

### Problem and value

A marketplace repeatedly reads popular products. Full scans waste database work; unbounded concurrency and simultaneous cache misses can overload downstream dependencies. Performance engineering must preserve the business result, not simply increase a throughput counter.

### End-to-end flow

```text
Browser / Go / k6 → HTTP or protobuf gRPC → bounded admission → quote service
Baseline → PostgreSQL sequential scan
Indexed  → PostgreSQL primary-key lookup
Cached   → Redis TTL lookup → coalesced miss → bounded indexed fallback
```

All paths return the same SKU, quantity, total and availability decision. The immutable synthetic catalog has 100,000 rows. Independent counters and real query plans expose the work; opt-in pprof samples the Go process.

### Hands-on verification

Run the real stack, compare the same request count across all paths, inspect one quote, repeat a hot SKU, increase concurrency, and run the cache-outage drill. Use the CLI or k6 to control offered rate; the browser is a bounded closed-loop workload. Compare errors and drops before claiming a latency improvement.

### Interview questions

**Why can an index outperform a cache?** A small indexed query may cost less than network and serialization overhead. Cache hit rate and database reads must be evaluated separately from response latency.

**What is backpressure?** Bound in-flight work and reject excess demand instead of letting queue growth exhaust the service. Rate limits and concurrency limits are distinct.

**What is a cache stampede?** Concurrent misses for a key can multiply database work; coalescing shares the fill while bounded fallback protects the database.

**Does a 27.2x p95 latency ratio imply 27.2x capacity?** No. The short local test used an identical 100 offered requests/s. Capacity and whole-stack resource use require further controlled measurements.

### Scope

Verified Linux/amd64 local teaching lab; no production customer data, network exposure, TLS/user-auth claim, cloud deployment or signed registry-image attestation. Native macOS/Windows acceptance remains unverified.

---

## FlowOps · Automation & AI Orchestration Platform

[Source and README](https://github.com/Mishkaaass/automation-mcp-platform) · [Stable v1.0.0](https://github.com/Mishkaaass/automation-mcp-platform/releases/tag/v1.0.0) · [All three main CI gates](https://github.com/Mishkaaass/automation-mcp-platform/actions/runs/52107530829) · [Workshop](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/docs/WORKSHOP.md) · [Hebrew learning guide](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/docs/LEARN-HE.md)

### FlowOps: problem and value

An operational workflow may receive repeated events, untrusted input or a request to execute an action before a person has approved it. A successful automation run is not enough: its input, authorization, durable state and final outcome must be independently verifiable.

FlowOps separates collection, workflow routing, policy enforcement, persistence and restricted tool access. This makes duplicate delivery, explicit approval and retry observable instead of relying on a browser click or success notification.

### FlowOps: end-to-end flow

```text
Chromium / Playwright → authenticated n8n webhook → FastAPI policy API → PostgreSQL state and audit
MCP stdio client → scoped MCP tools → policy API → independent persisted readback
Operator dashboard → operator-only approval / rejection / retry → policy API
```

The browser collects only validated open-ticket fields from a fixed local fixture. n8n uses distinct webhook and API credentials. PostgreSQL transactions record decisions and ordered audit events; an idempotency key makes repeated identical intake safe. MCP discovers three tools to submit and inspect incidents, never to approve an action. The human operator explicitly approves or rejects a synthetic recovery.

### FlowOps: hands-on verification

Run the Linux workshop, inspect the real n8n workflow and PostgreSQL-backed dashboard, collect the three open fictional tickets, and compare the independent MCP readback before and after replay. Use the dashboard to reject a degraded incident or approve and retry a transient failure. Inspect the persisted audit trail and the security reports attached to the release.

### FlowOps: interview questions

**Why separate workflow execution from authorization?** n8n forwards an authenticated request, but the policy API owns role checks and allowed state transitions. A workflow or MCP tool cannot grant itself approval.

**What makes intake idempotent?** A stable identity and matching input return the same persisted incident; conflicting input is rejected. Transactions protect the state and its audit records.

**What does MCP provide?** A standardized tool discovery and invocation interface. This lab uses real SDK stdio tools with restricted submit/read capabilities, not a public HTTP tool server or a model-driven agent.

**What does replay verification prove?** Repeated identical requests preserved the state and audit history for the tested batch. It is not a universal exactly-once delivery guarantee.

### FlowOps: scope and limitations

32 tests and all three hosted jobs passed on the exact published main revision. The release contains checksum-verified runtime SBOMs and full vulnerability reports. The declared scanner gates exclude neither critical nor fixable HIGH findings; other reported findings remain documented. Linux/amd64 is the verified full-stack reference. Synthetic incidents and recovery, no real repairs or external accounts, no LLM, and no production security certification. Native macOS/Windows instructions are not full-stack acceptance.

---

## A useful study order

1. **Starter template:** run the app, follow source → test → container → verification.
2. **CI/CD Lab:** trace a failed candidate, a successful promotion and rollback.
3. **Terraform:** explain the difference between declaration, plan, provider and state.
4. **Event-Driven:** trace an event and crash/replay boundary.
5. **Observability:** correlate a controlled incident with telemetry and recovery.
6. **AutoGo:** connect backend correctness to the customer/provider experience.
7. **FleetOps:** explain identity, scoped operations, state persistence and rollback across machines.
8. **Cloud-Native Platform:** explain readiness, Services, HPA, policies, progressive release and GitOps ownership.
9. **High-Performance Backend:** measure query plans, cache behavior, tail latency, admission and failure recovery.
10. **FlowOps:** trace browser intake, authenticated orchestration, policy, durable state, restricted MCP tools and explicit approval.

For every lab, be able to explain the problem, draw the flow from memory, identify the failure boundary, reproduce one failure, and state what the evidence proves and does not prove.

## What to show in an interview

Choose one real scenario. Explain the initial state, the operation, the failure, the safeguards and the observed final state. Open the implementation and verification evidence. Do not claim that a local lab is a production deployment.
