# range-engine# OLA di‑OS — Operational Forensics & Chaos Range

## Overview
OLA di‑OS is an operational forensics & incident range platform designed to:
- generate controlled incidents,
- correlate logs and artifacts,
- build immutable evidence timelines,
- score system resilience and integrity.

## Modules
- operator/ — central control plane and risk engine
- incidentrange/ — CRD and incident definitions
- scenario-engine/ — chaos and degradation scenarios
- evidence-vault/ — evidence storage and integrity
- observability-layer/ — telemetry correlation and anomalies
- scoring-engine/ — resilience and integrity scoring
- ui-console/ — operator UI

## Quick start
- `scripts/dev-start.sh` — start all core services locally
- `deploy/k8s/` — Kubernetes manifests
- `deploy/helm/` — Helm chart for cluster deployment
apiVersion: ola.di-os/v1
kind: IncidentRange
metadata:
  name: kafka-lag-inferno
spec:
  scenario: KafkaLagInferno
  intensity: high
  duration: 15m
  channels:
    - kafka
  artifacts:
    - logs
    - timeline
    - metrics
  riskLevel: controlled
