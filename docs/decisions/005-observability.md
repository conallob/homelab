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

Status: **Proposed, partly implemented.** Home Assistant logs (phases 1-2) are
live; metrics, the homelab tier and Grafana are not. Sections marked TODO are
filled in as the phases land.

## Context

Metrics and logs for the lab and for Home Assistant (HA) need one place to be
queried, but they have different reliability needs:

* **Home Assistant** (Woodlands/Taku and Meadow Close) is production. Its
  observability must be stable, and must not depend on the homelab cluster.
* **The homelab cluster** is a learning environment. In-cluster observability
  is best effort and is allowed to break with the cluster (a teachable
  moment, not an incident).

There is still no scraper for `node-exporter`, `kube-state-metrics` or
Cloudprober, and no cluster log pipeline. HA's Vector add-on
(`Home-Assistant-Config/vector/`) now ships logs to `observability-494609`
(it used to write to `unix-logs-storage`, which is no longer the right
project) using a long-lived key file for the `ha-otel-writer` service account.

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

**The spike was skipped** (this is a home lab, not production) and
`cfg/alloy-spike/` removed (see git history). Both arms remain unproven.
Auth is a further problem: the Telemetry API takes an OAuth access token,
which Alloy can obtain from a service account but Vector cannot mint from a key
file. Until that is solved, HA metrics stay off (`vector/metrics.yaml.disabled`),
and the Alloy add-on (installed, stopped) is the fallback.

**Per-tier tooling (leaning):**

* **Homelab: Alloy** for scraping, because its Kubernetes service discovery
  and ServiceMonitor/PodMonitor support are what a cluster with Argo-managed
  apps needs. Vector scrape takes endpoint lists.
* **Home Assistant: Vector only, if it can write the Telemetry API.** HA has
  a few static targets, and one add-on instead of two is a stability win for
  the production tier. Vector's `opentelemetry` sink is beta, and Vector
  documents OTLP pass-through but says OTLP metrics can't be converted to its
  own metric format, so encoding natively scraped metrics to OTLP is
  unproven, and the auth problem above is open. If it fails, HA keeps Alloy
  (metrics) + Vector (logs).
* Alloy-for-everything is not an option: it has no GCS sink, so Vector stays
  for logs in both tiers.

### D2. Local TSDB

Prometheus in remote-write-receiver mode, on a Longhorn PVC, ~15 days.
Alternative: VictoriaMetrics single node (lighter on CM4s). TODO: confirm.

### D3. Logs: Vector agent -> aggregator -> GCS (+ Cloud Logging, optional BigQuery)

* Aggregator has a disk buffer on Longhorn.

**Home Assistant implementation (live).** Vector add-on in `directory` mode,
config in `Home-Assistant-Config/vector/`. Every event gets `site`, `tier` and
`log_source`, and each `log_source` is written to its own GCS objects:

| `log_source` | Input | State |
|---|---|---|
| `remote_syslog` | syslog on 514 (the Unifi devices) | live |
| `home_assistant_core` | the host journal, `SYSLOG_IDENTIFIER=homeassistant`, tracebacks joined by a `reduce` transform | live (since 2026-12-15) |
| `home_assistant_apps` | the host journal, other add-ons' containers | staged as `apps.yaml.disabled` |

Sinks: GCS bucket `taku-obs-logs` under
`ha/woodlands/log_source=<source>/date=/hour=` (gzip, 5 minute / 10 MiB
batches, 512 MiB disk buffer; Nearline after 14 days, deleted after 365) and
Cloud Logging log `home-assistant`. Debug-level remote syslog and the gateway's
DNS ad-block log (`coredns`, which carries client IP/MAC and domains) are
dropped before either sink, and there is no `console` sink, because the add-on
log is kept and shown by Home Assistant.

Gotchas:

* A disk buffer must be at least 268435488 bytes.
* In directory mode every `*.json`/`*.yaml` directly in the directory is loaded
  as config (keys live in a `gcp/` subdirectory).
* Nothing is shipped unless a source is fed.
* **HAOS does not write `/config/home-assistant.log`**, so a file source for
  the core log never produces anything; read the journal instead. That needs
  the add-on's `journald: true` and `journalctl` in the image (Vector add-on
  0.62.0+).
* A journald source with no checkpoint starts at the beginning of the current
  boot, so the first run backfills everything since boot.
* Vector validates a transform's fields when the config loads, and an unknown
  one aborts the reload: the running process keeps the old config and the next
  restart fails. Watch the add-on log for `Configuration error` after each
  change (CI does not read `vector/`).

gzip stays. zstd was tried and dropped: whether the GCS sink accepts it was
never confirmed, and BigQuery cannot load zstd-compressed JSON from GCS.
* To our knowledge Vector has no BigQuery sink; BigQuery is reached by
  loading GCS objects or by a Cloud Logging sink to a linked dataset. TODO:
  verify against the Vector version in use.

### D4. Talos logs

`machine.logging.destinations` (service logs) and the `talos.logging.kernel`
kernel argument. **Changed 2026-12-16:** the receiver is no longer a Vector
instance on the console server (`192.168.6.254`). That machine is being
reinstalled to serve `ser2net` only (see [SOFTWARE.md](../SOFTWARE.md)), so it
carries nothing the cluster depends on and runs no log receiver. Each node
ships service logs to its own agent on `127.0.0.1:6170`
(`cfg/talos/patch-logging.yaml`, `apps/vector` in homelab-apps), which forwards
to the in-cluster aggregator (`apps/vector-aggregator`). The kernel argument
is not applied yet.

Tradeoff: node logs no longer survive a cluster outage, which is when they are
most useful. The fallback for that case is the node's UART through `ser2net`,
or a JetKVM, which show the console live but keep no history. A receiver
outside the cluster stays an option if that proves to hurt; a destination list
can hold more than one.

### D5. Isolation between tiers

* Separate service accounts in `observability-494609`: `ha-otel-writer`
  (Taku Home Assistant), `ha-meadow-close-otel` (Meadow Close Home Assistant),
  `homelab-otel` (homelab metrics only), `homelab-logs` (homelab logs only) and
  `grafana-reader`; each log writer can write only its own prefix
  (`ha/woodlands/`, `ha/meadow-close/`, `homelab/`). The older
  `home-assistant-taku` (Logs Writer only) is superseded by `ha-otel-writer`;
  its key should be revoked. The new accounts are on an
  `infrastructure-as-code` branch, **not yet applied**: a Scalr plan and apply
  would use the last of this month's free runs.
* Every series and log line carries `site` and `tier`.
* HA alerts, and "homelab heartbeat missing", are evaluated in GCP, never in
  the cluster or in a Grafana that runs there.

### D6. Where Grafana runs

TODO (open): homelab / Grafana Cloud / small GCP VM. A homelab Grafana makes
the unified view best effort, so it must never be the alerting path for HA.

## Options considered

* Vector for all metrics: rejected for the homelab (no Kubernetes service
  discovery for scrape targets, as far as we know), open for HA (unproven, see D1).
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

0. Spikes and this ADR (spikes skipped). 1. GCP foundation (done, one IAM
binding pending: infrastructure-as-code#41). 2. HA production (logs done,
metrics blocked on auth). 3. Homelab metrics. 4. Homelab logs. 5. Talos logs.
6. Grafana and dashboards. 7. Alerting and failure drills. 8. Cost and
hardening.
