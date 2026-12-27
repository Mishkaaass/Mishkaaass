# Application gallery

Original repository screenshots and animated sequences of still captures. Each preview opens the corresponding source repository. These captures do not constitute new verification results.

[Back to profile](../README.md)

## FlowOps

[<img src="https://raw.githubusercontent.com/Mishkaaass/automation-mcp-platform/7658f956bbd7b70665070f971e7d19608a865655/evidence/browser/browser-walkthrough.gif" width="100%" alt="Original FlowOps browser walkthrough: fictional open ticket inbox and three ticket details">](https://github.com/Mishkaaass/automation-mcp-platform)

A browser-driven operations lab that demonstrates why automation needs trustworthy inputs, authenticated workflow intake, durable state, scoped tools and explicit human approval. The browser reads a fixed fictional service desk; n8n forwards validated incidents to the FastAPI policy API; PostgreSQL stores state and ordered audit history; MCP independently reads back the persisted results.

[<img src="https://raw.githubusercontent.com/Mishkaaass/automation-mcp-platform/7658f956bbd7b70665070f971e7d19608a865655/evidence/browser/SD-103.png" width="100%" alt="Original synthetic transient-failure ticket from the FlowOps browser exercise">](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/docs/WORKSHOP.md)

**Verified main acceptance:** 32/32 tests and all three hosted CI jobs passed. The browser collected exactly three open tickets and excluded a closed ticket. One healthy incident completed; two awaited approval. Each retained three audit events after exact replay. A separate real Chromium exercise verified operator login, approval, transient failure, retry and mobile layout.

**Capture provenance:** Four actual local Chromium still captures from the 27 December 2026 Linux acceptance, assembled into a cropped/resized slideshow. These are synthetic ticket screens, not fabricated application renders or a continuous recording. The later hosted acceptance is separate evidence. [Evidence ledger](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/evidence/README.md).

**Scope:** Linux/amd64 full-stack teaching lab; no model-driven agents, production remediation, real customer records or external account access. Zero CRITICAL and fixable HIGH findings in the reviewed runtime images; remaining findings are disclosed in the [security guide](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/docs/SECURITY.md).

[Source &amp; setup](https://github.com/Mishkaaass/automation-mcp-platform) · [Verified main](https://github.com/Mishkaaass/automation-mcp-platform/actions/runs/52107530829) · [Workshop](https://github.com/Mishkaaass/automation-mcp-platform/blob/7658f956bbd7b70665070f971e7d19608a865655/docs/WORKSHOP.md) · [v1.0.0 and SBOM/report archive](https://github.com/Mishkaaass/automation-mcp-platform/releases/tag/v1.0.0)

## High-Performance Backend

[<img src="https://raw.githubusercontent.com/Mishkaaass/high-performance-backend/88572f786b365572a6a6558a67c137b6706127e5/docs/media/workshop-preview.gif" width="100%" alt="Actual completed PerfLab guided performance experiments; cropped original screenshot montage">](https://github.com/Mishkaaass/high-performance-backend)

Real 100,000-product catalog with three equivalent execution paths: full scan, indexed lookup and Redis cache-aside. Compare latency, successful throughput, bounded admission and database work. Inspect one real quote, explore capacity and reproduce a cache outage.

[<img src="https://raw.githubusercontent.com/Mishkaaass/high-performance-backend/88572f786b365572a6a6558a67c137b6706127e5/docs/media/quote-trace-detail.png" width="100%" alt="Four real quote responses, showing the source of each response">](https://github.com/Mishkaaass/high-performance-backend/blob/main/docs/WORKSHOP.md)

**Measured local reference:** 5,400 / 5,400 correct responses at 100 offered requests/s; median per-round p95 of 30.481 ms baseline versus 1.121 ms cached, 94.22% fewer store reads vs indexed. This is workload-specific, not a throughput multiplier.

**Capture provenance:** Original CI Chromium images from [run 51551373183](https://github.com/Mishkaaass/high-performance-backend/actions/runs/51551373183), cropped and assembled without changing measured values. The GIF is a sequence of still captures, not a live recording. [Raw capture provenance](https://github.com/Mishkaaass/high-performance-backend/blob/88572f786b365572a6a6558a67c137b6706127e5/evidence/hosted-51551373183/README.md) · [Mobile capture](https://raw.githubusercontent.com/Mishkaaass/high-performance-backend/88572f786b365572a6a6558a67c137b6706127e5/docs/media/captures/mobile.png).

[Source &amp; setup](https://github.com/Mishkaaass/high-performance-backend) · [Verified main](https://github.com/Mishkaaass/high-performance-backend/actions/runs/51579937692) · [Workshop](https://github.com/Mishkaaass/high-performance-backend/blob/main/docs/WORKSHOP.md) · [Releases](https://github.com/Mishkaaass/high-performance-backend/releases)

## Cloud-Native Platform

[<img src="https://raw.githubusercontent.com/Mishkaaass/cloud-native-platform/358e67c2fca96693c2ac9a6b41bff71fb3f847fa/docs/media/console-overview.webp" width="100%" alt="Actual cloud-native-platform guided overview with real cluster observations and read-only operator terminal">](https://github.com/Mishkaaass/cloud-native-platform)

Operate a real isolated Kubernetes cluster with guided experiments, a live process terminal, measured HPA, isolated networks, external secret rotation, recovery, canary, rollback and separately owned Argo CD drift repair. No AWS resources are provisioned.

[<img src="https://raw.githubusercontent.com/Mishkaaass/cloud-native-platform/358e67c2fca96693c2ac9a6b41bff71fb3f847fa/docs/media/console-rotation.webp" width="100%" alt="Actual successful rotation showing new HTTP 200, old HTTP 401 and terminal evidence">](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50808654929/artifacts/17442846280)

**Capture provenance:** These are cropped/resized original Playwright images from successful Helm/console acceptance on main commit `ab27ff87e599fd7e0b745f40fbb8e81f58ab5caa`. The archive and eight original PNG hashes were checked; the first GitOps attempt in that run timed out on Redis readiness. No generated interface, credentials or private session link is shown. [Original capture archive](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50808654929/artifacts/17442846280) (limited retention) · [SHA-256 and crop record](https://github.com/Mishkaaass/cloud-native-platform/blob/358e67c2fca96693c2ac9a6b41bff71fb3f847fa/docs/media/PROVENANCE.md).

[Source & setup](https://github.com/Mishkaaass/cloud-native-platform) · [CI history](https://github.com/Mishkaaass/cloud-native-platform/actions) · [Published v1.0.0 workload release](https://github.com/Mishkaaass/cloud-native-platform/releases/tag/v1.0.0). A newer stable release requires all five exact-main gates and independent Linux reference acceptance.

## FleetOps

[<img src="../assets/showcase/fleet.png" alt="FleetOps — original application preview" width="100%">](https://github.com/Mishkaaass/fleet-management-platform)

Linux fleet management · scoped jobs, canary rollouts and verified recovery.

[Source & setup](https://github.com/Mishkaaass/fleet-management-platform) · [Verification](https://github.com/Mishkaaass/fleet-management-platform/actions/runs/50623246759) · [Release](https://github.com/Mishkaaass/fleet-management-platform/releases/tag/v1.0.0)

## AutoGo

[<img src="../assets/autogo-preview.gif" alt="AutoGo — original application preview" width="100%">](https://github.com/Mishkaaass/autogo)

On-demand automotive services with customer and partner apps, booking and live tracking.

[Source & setup](https://github.com/Mishkaaass/autogo) · [Verification](https://github.com/Mishkaaass/autogo/actions/runs/50624118320) · [Mobile apps](https://github.com/Mishkaaass/autogo/tree/main/mobile)

## CICD Lab

[<img src="../assets/delivery-preview.gif" alt="CI/CD Lab — original application preview" width="100%">](https://github.com/Mishkaaass/ci-cd-lab)

Quality gates, blue/green delivery, safe rollback and Kubernetes reconciliation.

[Source & setup](https://github.com/Mishkaaass/ci-cd-lab) · [Verification](https://github.com/Mishkaaass/ci-cd-lab/actions/runs/50622572986)

## Terraform AWS Lab

[<img src="../assets/showcase/terraform.png" alt="Terraform AWS Lab — original application preview" width="100%">](https://github.com/Mishkaaass/terraform-aws-lab)

Isolated infrastructure-as-code lab for VPC, IAM and AWS API emulation.

[Source & setup](https://github.com/Mishkaaass/terraform-aws-lab) · [Verification](https://github.com/Mishkaaass/terraform-aws-lab/actions/runs/50621922258)

## Observability Platform

[<img src="../assets/showcase/observability.jpg" alt="Observability Platform — original application preview" width="100%">](https://github.com/Mishkaaass/observability-platform)

Diagnose controlled failures through metrics, logs and distributed traces.

[Source & setup](https://github.com/Mishkaaass/observability-platform) · [Verification](https://github.com/Mishkaaass/observability-platform/actions/runs/50637408248)

## Event-Driven Platform

[<img src="../assets/events-preview.gif" alt="Event-Driven Platform — original application preview" width="100%">](https://github.com/Mishkaaass/event-driven-platform)

Kafka event processing, crash recovery, replay and deduplication.

[Source & setup](https://github.com/Mishkaaass/event-driven-platform) · [Verification](https://github.com/Mishkaaass/event-driven-platform/actions/runs/50637365864)

## DevSecOps Starter

[<img src="../assets/showcase/starter-evidence.svg" width="320" alt="Recorded CI evidence: 8 of 8 jobs passed in run 50621927593">](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593/jobs)

Historical CI evidence graphic, not an application screenshot.

[Source & setup](https://github.com/Mishkaaass/devops-starter-template) · [Verification](https://github.com/Mishkaaass/devops-starter-template/actions/runs/50621927593)

[Media provenance](../assets/README.md)
