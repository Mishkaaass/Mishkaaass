# Application gallery

Original repository screenshots and animated sequences of still captures. Each preview opens the corresponding source repository. These captures do not constitute new verification results.

[Back to profile](../README.md)

## Cloud-Native Platform

[<img src="../assets/showcase/cloud-native.svg" width="480" alt="Conceptual animated Kubernetes topology, not a screenshot">](https://github.com/Mishkaaass/cloud-native-platform)

Operate an isolated real Kubernetes cluster with live workload status, CPU-driven HPA, authenticated internal service access, canary promotion, readiness failure, rollback and Argo CD drift repair. OpenBao runs outside Kubernetes; External Secrets Operator uses scoped JWT identity and verified TLS to synchronize the encrypted Kubernetes copy. The rotation experiment verifies new HTTP 200, old HTTP 401, audited access and actual workload recovery. Terraform describes a candidate EKS foundation; no AWS resources were provisioned.

**Actual browser evidence:** [Latest successful PR workshop](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50794730846) · [Operator console and rotation screenshots/receipt](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50794730846/artifacts/17436840115) · [Desktop/mobile workload captures](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50794730846/artifacts/17435418499) · [Earlier full main including GitOps](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50782046822). Actions archives have limited retention.

**Stable v1.0.0 workload capture:** [<img src="https://github.com/Mishkaaass/cloud-native-platform/releases/download/v1.0.0/v1-1440.png" width="100%" alt="Original stable v1.0.0 Dispatch workload browser capture">](https://github.com/Mishkaaass/cloud-native-platform/releases/tag/v1.0.0)

[Source &amp; setup](https://github.com/Mishkaaass/cloud-native-platform) · [Stable release](https://github.com/Mishkaaass/cloud-native-platform/releases/tag/v1.0.0). The latest workshop artifacts are from PR #7 head `e7dc14d193a2a3138399caa1d7290f1633874d64`, not the stable v1.0.0 release. The changes have been squash-merged into main `4a56648bc8e8953108471c51165e37c6d18f5447`; [exact-main verification](https://github.com/Mishkaaass/cloud-native-platform/actions/runs/50797744348) and independent Linux reference acceptance are required before publishing a newer stable tag. The animated topology is conceptual, not a screenshot.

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
