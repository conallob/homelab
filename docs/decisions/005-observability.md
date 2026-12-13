---
tags:
  - homelab
  - learning
  - kubernetes
  - observability
  - prometheus
  - grafana
  - gcp
---
# Two-tier observability: Home Assistant (production) and homelab (best effort)

Status: **Proposed.** Sections marked TODO are filled in as the phases land.

## Context

Metrics and logs for the lab and for Home Assistant (HA) need one place to be
queried, but they have different reliability needs:

* **Home Assistant** (Woodlands/Taku and Meadow Close) is production. Its
  observability must be stable, and must not depend on the homelab cluster.
* **The homelab cluster** is a learning environment. In-cluster observability
  is best effort and is allowed to break with the cluster (a teachable
  moment, not an incident).

Today there is no scraper for `node-exporter`, `kube-state-metrics` or
Cloudprober, no cluster log pipeline, and HA ships syslog to Cloud Logging
with a long-lived key file (`Home-Assistant-Config/vector/vector.yaml`).

## Requirements

1. One Grafana can query metrics and logs from both tiers in one GCP project.
2. A homelab outage must not stop HA collection, HA alerting, or the ability
   to see that the homelab is down.
3. Homelab metrics are also kept in a local TSDB, queryable when the WAN is
   down, and by Radar's `query_prometheus`.
4. Logs reach GCS durably, with optional BigQuery and Cloud Logging.
5. Talos node logs join the same pipeline.
6. Cost is bounded and attributable per `site` / `tier`.

## Architecture

```
HA (prod, per site)              homelab (best effort)
  Alloy ──OTLP──┐                  Alloy ──remote_write──> local Prometheus
  Vector ──┐    │                  Alloy ──OTLP (allowlist)──┐
           │    │                  Vector agent (DaemonSet) ─> Vector aggregator
           │    │                  Talos logs ───────────────┘      │
           ▼    ▼                                                   ▼
        Telemetry API / GCS / Cloud Logging  <──────────────────────┘
                     │
                  Grafana (GMP PromQL + logs)
```

TODO: replace with a D2 diagram once the Grafana hosting question is decided.

## Decisions

### D1. Metrics to Google: Alloy -> OTLP -> Telemetry API

Alloy exports OTLP (`otelcol.exporter.otlphttp`, endpoint
`https://telemetry.googleapis.com`) rather than running the
`googlemanagedprometheus` exporter. Billed as Prometheus Samples Ingested.

* Both paths produce different metric descriptors, so **exactly one** is used.
  Mixing them means every query is a union.
* Points need a `location` (plus `cluster`/`namespace`) or are rejected; the
  pipeline sets them explicitly.
* Needs an OTel Collector >= 0.140.0 inside Alloy for Prometheus metrics.
* Keep the pipeline cumulative; sparse deltas may not query correctly.

Spike results: `cfg/alloy-spike/README.md`. TODO: paste the results table.

**Per-tier tooling (leaning):**

* **Homelab: Alloy** for scraping, because its Kubernetes service discovery
  and ServiceMonitor/PodMonitor support are what a cluster with Argo-managed
  apps needs. Vector scrape takes endpoint lists.
* **Home Assistant: Vector only, if spike arm B passes.** HA has a few static
  targets, and one add-on instead of two is a stability win for the
  production tier. Vector's `opentelemetry` sink is beta, and Vector
  documents OTLP pass-through but says OTLP metrics can't be converted to its
  own metric format, so encoding natively scraped metrics to OTLP is
  unproven. If arm B fails, HA keeps Alloy (metrics) + Vector (logs).
* Alloy-for-everything is not an option: it has no GCS sink, so Vector stays
  for logs in both tiers.

### D2. Local TSDB

Prometheus in remote-write-receiver mode, on a Longhorn PVC, ~15 days.
Alternative: VictoriaMetrics single node (lighter on CM4s). TODO: confirm.

### D3. Logs: Vector agent -> aggregator -> GCS (+ Cloud Logging, optional BigQuery)

* Aggregator has a disk buffer on Longhorn.
* To our knowledge Vector has no BigQuery sink; BigQuery is reached by
  loading GCS objects or by a Cloud Logging sink to a linked dataset. TODO:
  verify against the Vector version in use.

### D4. Talos logs

`machine.logging.destinations` (service logs) and the `talos.logging.kernel`
kernel argument. Receiver is a Vector instance on the console server
(`192.168.6.254`) so node logs survive a cluster outage; the in-cluster
aggregator is an optional second destination. TODO: confirm both sinks.

### D5. Isolation between tiers

* Separate service accounts: `ha-obs-writer`, `homelab-obs-writer`,
  `grafana-reader`; each can write only its own prefix/series.
* Every series and log line carries `site` and `tier`.
* HA alerts, and "homelab heartbeat missing", are evaluated in GCP, never in
  the cluster or in a Grafana that runs there.

### D6. Where Grafana runs

TODO (open): homelab / Grafana Cloud / small GCP VM. A homelab Grafana makes
the unified view best effort, so it must never be the alerting path for HA.

## Options considered

* Vector for all metrics: rejected for the homelab (no Kubernetes service
  discovery for scrape targets, as far as we know), open for HA (spike arm B).
* Alloy for all metrics: rejected for logs only, since it can't write GCS.

TODO: fill from the spike and the open questions (self-hosted Mimir/Thanos,
Loki on the existing `taku_grafana_loki_logs` bucket, GMP self-deployed
collection, Grafana Cloud).

## Consequences

* HA stays up and alerting when the homelab is down, at the price of two
  separate collection stacks to maintain.
* GCP spend scales with samples ingested, so the GMP leg of homelab metrics is
  an allowlist, not everything. TODO: measured rate and monthly estimate.
* Argo apps added to `homelab-apps` for the cluster side: `prometheus`,
  `alloy`, `vector-agent`, `vector-aggregator`. DaemonSets and StatefulSets
  set `rollout.yaml: enabled: false` since the default canary only wraps
  Deployments.
* GCP resources (projects, APIs, service accounts, buckets, budgets) land in
  `infrastructure-as-code/gcp` as one batched PR to limit Scalr runs.

## Phases

0. Spikes and this ADR. 1. GCP foundation. 2. HA production. 3. Homelab
metrics. 4. Homelab logs. 5. Talos logs. 6. Grafana and dashboards.
7. Alerting and failure drills. 8. Cost and hardening.
