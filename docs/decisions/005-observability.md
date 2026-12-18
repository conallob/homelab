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

Status: **Proposed, partly implemented.** Home Assistant logs at Woodlands
(phases 1-2) are live. Homelab metrics are live (2026-12-18, D1, D2): Alloy,
a local Prometheus and an allowlist to Google, confirmed from the Google side.
Homelab logs authenticate with Workload Identity Federation (D3); Meadow Close
is merged but not running. Home Assistant metrics and Grafana are not started.
Sections marked TODO are filled in as the phases land.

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
  Vector ─scrape┐                  Alloy ──remote_write──> local Prometheus
  Vector ─logs─┐│                  Alloy ──OTLP (allowlist)──┐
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
* **What Google requires, learned from live 400s (it reports one problem per
  request):** resource attribute `gcp.project_id`; `location` a real Google
  Cloud region or zone (`"global"` is refused; the pipeline sets `europe-west2`,
  London, which is only a label for a cluster outside Google Cloud and starts new
  series if it is ever changed); at most 200 points per request (the batch
  processor is capped at 200). `cluster` is set too. `namespace` has not been
  asked for. Keep the pipeline cumulative; sparse deltas may not query correctly.
* Authentication works as designed: `otelcol.auth.google` with a Workload
  Identity Federation credential (D3) impersonating `homelab-metrics`, which
  holds only `roles/telemetry.metricsWriter`. That component is public-preview,
  so the Alloy instance runs with `stabilityLevel: public-preview`.
* Verified by querying Google's Prometheus-compatible API
  (`.../location/global/prometheus/api/v1/query`): one `up` series per node for
  `kubelet`, `cadvisor` and `prometheus-node-exporter`.

**Homelab implementation (live 2026-12-18).** The Alloy Operator runs Alloy from
an `Alloy` custom resource. What to scrape is not listed in Alloy's config:
`prometheus.operator.servicemonitors` and `podmonitors` watch the whole cluster,
so an app that ships a `ServiceMonitor` is picked up automatically (the CRDs
come from `prometheus-operator-crds`; there is no Prometheus Operator). The
kubelet and cAdvisor are scraped through the API server proxy. One fan-out
`prometheus.relabel` sends everything to the local Prometheus and a ~20-metric
keep-list to Google. Reason for the allowlist: Google bills per sample ingested.

**The Alloy-versus-Vector choice per tier:**

* **Homelab: Alloy**, because of Kubernetes service discovery and monitor CRDs.
  Vector scrape takes endpoint lists.
* **Home Assistant: Vector scrapes and writes OTLP is the preference (stated
  2026-12-18); not built, and the write leg is unsolved.** The earlier decision
  (2026-12-16) was Alloy for metrics and Vector for logs. The preference now is
  Vector for both, to keep one agent on the production tier. The obstacle has not
  moved: Vector's `opentelemetry` sink is beta, and the Telemetry API wants an
  OAuth access token that Vector cannot mint from a key file. Vector's native
  `gcp_stackdriver_metrics` sink does authenticate but writes Cloud Monitoring
  custom metrics, not Prometheus-compatible ones, so it would not join the
  homelab series. Candidates, none tried: (a) Vector scrapes and pushes OTLP to a
  local Alloy add-on that holds the credential (two add-ons again, and Alloy is
  back in the path); (b) a Vector release that can obtain Google tokens for its
  OTLP sink, if one exists (check the release notes before building anything);
  (c) accept `gcp_stackdriver_metrics` for HA and give up one PromQL namespace.
  Decide before building. Until then HA metrics stay off
  (`vector/metrics.yaml.disabled`).
  **Upstream route (filed 2026-12-18):** [vectordotdev/vector#27618](https://github.com/vectordotdev/vector/issues/27618)
  asks for GCP authentication (a token Vector obtains and refreshes itself) on
  the `opentelemetry` sink; the plan is to contribute it. Checked on 2026-12-18
  from the docs for Vector 0.64.0: `auth.strategy` is `aws`, `basic`, `bearer` or
  `custom`, the last two static, and `request.headers` is only templated per
  event. Related and not a fix: [#26320](https://github.com/vectordotdev/vector/pull/26320)
  (Workload Identity Federation for the GCP sinks, open) and
  [#24972](https://github.com/vectordotdev/vector/pull/24972) (gRPC for the
  `opentelemetry` sink, merged 2026-12-07; on gRPC `auth` is rejected and
  credentials go in request headers). Until a release has it, option (a) is the
  fallback. Whether Google's Telemetry API accepts OTLP over gRPC is unchecked.
* Alloy-for-everything is not an option: it has no GCS sink, so Vector stays
  for logs in both tiers.

### D2. Local TSDB

**Decided 2026-12-18: Prometheus (chart 31.x), remote-write receiver, on a
Longhorn PVC** (`apps/prometheus`, one StatefulSet replica, 10 Gi, 15 days or
8 GB). VictoriaMetrics single node was lighter and already familiar; Prometheus
was chosen because the goal of this stack includes learning Prometheus and OTel
in more detail, and a vmagent in front would hide most of it. Consequences: one
replica on an RWO volume means a restart gap in the local tier (Google keeps the
allowlisted series); memory request 768 Mi, limit 2 Gi (no CPU, per the repo
convention). The UI is at `prometheus.lab.taku.ie` behind an `oauth2-proxy`
rather than Argo's pattern, because Prometheus has no authentication and
serves `/-/quit` and `/-/reload`; a network policy admits only the proxy and
Alloy. Pitfall: a `null` value in the chart's `extraArgs` map deletes the key, so
flags go through `server.extraFlags` (see the 2026-12-18 changelog).

### D3. Logs: Vector agent -> aggregator -> GCS (+ Cloud Logging, optional BigQuery)

**Homelab implementation (merged 2026-12-16, not running yet).** Every node
runs a forward-only Vector agent (`apps/vector`, DaemonSet in a privileged
namespace) that reads Kubernetes pod logs and the Talos service-log socket and
sends everything to one `vector-aggregator` (`apps/vector-aggregator`,
StatefulSet, one replica) over Vector's native protocol on port 6000. Only the
aggregator holds a GCP credential, through an ExternalSecret
(`vector/gcp-logging` in the 1Password `Homelab` vault, read by External
Secrets Operator), so a compromised node does not carry a key. The aggregator
stamps `site=homelab`, `tier=besteffort` and writes to three sinks:

* **Longhorn local files** (20 Gi PVC): `log_source=<source>/date=/hour=.json.gz`,
  trimmed by a sidecar after 14 days. This is the best-effort tier's own copy,
  readable with the WAN down.
* **GCS** `taku-obs-logs` under `homelab/log_source=<source>/...` (same layout
  as HA), 320 MiB disk buffer on the PVC that drops new events when full, so
  an outage cannot block the local sink.
* **Cloud Logging**, log `homelab`.

Why this shape: the first design gave every agent the GCP key. It never ran,
because the ExternalSecret could not sync (the 1Password item did not exist),
so all seven DaemonSet pods sat in `ContainerCreating` from 2026-12-14. A
forward-only agent has no secret to wait for, and the key lives in one place.
Costs: one aggregator replica is a single point of failure for shipping (the
agents' 320 MiB disk buffers cover a restart, not a long outage), and there is
no NetworkPolicy on port 6000 yet. Still needed before it ships anything: the
`homelab-logs` service account and key, and the 1Password item.

**Authentication.** Vector 0.62.0 (the HA add-on's version) only reads a
service account key from `credentials_path`. Since 0.63.0 it also accepts a
Workload Identity Federation (`external_account`) file and refreshes the token
itself. **Live since 2026-12-18, created by hand with `gcloud`** (the pool, the
OIDC provider with the cluster's public JWKS uploaded, and the bindings): the
aggregator trades its projected Kubernetes service account token at Google's
STS and impersonates `homelab-logs`, whose roles do not change
([homelab-apps#158](https://github.com/conallob/homelab-apps/pull/158)). The
metrics collector (D1) uses the same pool and provider with its own service
account. The provider's attribute condition names exactly the two Kubernetes
service accounts allowed in, and each may impersonate only its own Google
account. The API server is on a private address, so Google cannot fetch its keys:
the provider carries the JWKS instead. That couples GCP to the cluster's signing
key and issuer: the live issuer is `https://192.168.6.101:6443` (the `.6` VIP
patch, `cfg/talos/patch-apiserver-sa-issuer.yaml`, is a draft not applied), so a
key rotation or an endpoint change breaks log and metric shipping until the JWKS
and issuer are updated. The same setup as OpenTofu, with `import` blocks for
what exists, is `infrastructure-as-code#43`, a draft until January. HA has no
identity provider to federate from, so HA keeps keys. **Status of the Cloud
Logging sink:** returns HTTP 400, unsolved
([homelab-apps#169](https://github.com/conallob/homelab-apps/issues/169)).

**Home Assistant implementation (live).** Vector add-on in `directory` mode,
config in `Home-Assistant-Config/vector/`. Every event gets `site`, `tier` and
`log_source`, and each `log_source` is written to its own GCS objects:

| `log_source` | Input | State |
|---|---|---|
| `remote_syslog` | syslog on 514 (the Unifi devices) | live |
| `home_assistant_core` | the host journal, `SYSLOG_IDENTIFIER=homeassistant`, tracebacks joined by a `reduce` transform | live (since 2026-12-15) |
| `home_assistant_apps` | the host journal, other add-ons' containers (`apps.yaml`, own sinks, Cloud Logging log `home-assistant-apps`) | enabled 2026-12-16; not yet confirmed to ship |

**Meadow Close** (merged 2026-12-16, not running): the same pipeline in
`Home-Assistant-Meadow-Close/vector/` with `site=meadow-close`, prefix
`ha/meadow-close/`, the core log and add-on logs only (no syslog listeners; no
syslog senders are known there). It needs the `ha-meadow-close-otel` key at
`/config/vector/gcp/credentials.json`, the Vector add-on at 0.62.0+ in directory
mode with `journald: true`, and a way for the repo to reach `/config` (it has
no deploy workflow).

**`tier` label:** events are `tier=production` from 2026-12-16
(Home-Assistant-Config#126). Before that the HA config wrongly said
`besteffort`, and objects written earlier keep that label. Homelab events are
`besteffort`.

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
  change. Both HA repos now run `vector validate` on PRs touching `vector/`
  (pinned to a Vector version; keep it equal to the add-on's, or newer
  options will pass CI and fail on the add-on).

gzip stays. zstd was tried and dropped: whether the GCS sink accepts it was
never confirmed, and BigQuery cannot load zstd-compressed JSON from GCS.
* To our knowledge Vector has no BigQuery sink; BigQuery is reached by
  loading GCS objects or by a Cloud Logging sink to a linked dataset. TODO:
  verify against the Vector version in use.

### D4. Talos logs

`machine.logging.destinations` (service logs) and the `KmsgLogConfig` document
(kernel log; `cfg/talos/patch-logging-kernel.yaml`, applied live with no reboot,
unlike the `talos.logging.kernel` kernel argument, which only takes effect on
an upgrade). **Changed 2026-12-16:** the receiver is no longer a Vector
instance on the console server (`192.168.6.254`). That machine is being
reinstalled to serve `ser2net` only (see [SOFTWARE.md](../SOFTWARE.md)), so it
carries nothing the cluster depends on and runs no log receiver. Each node
ships service logs to its own agent on `127.0.0.1:6170`
(`cfg/talos/patch-logging.yaml`, `apps/vector` in homelab-apps), which forwards
to the in-cluster aggregator (`apps/vector-aggregator`). Neither patch
is confirmed applied to the nodes yet.

Tradeoff: node logs no longer survive a cluster outage, which is when they are
most useful. The fallback for that case is the node's UART through `ser2net`,
or a JetKVM, which show the console live but keep no history. A receiver
outside the cluster stays an option if that proves to hurt; a destination list
can hold more than one.

### D5. Isolation between tiers

* Separate service accounts in `observability-494609`: `ha-otel-writer`
  (Taku Home Assistant), `ha-meadow-close-otel` (Meadow Close Home Assistant),
  `homelab-otel` (homelab metrics only; superseded by `homelab-metrics`, which
  Alloy uses through WIF and holds `roles/telemetry.metricsWriter` only),
  `homelab-metrics`, `homelab-logs` (homelab logs only) and `grafana-reader`; each log writer can write only its own prefix
  (`ha/woodlands/`, `ha/meadow-close/`, `homelab/`). The older
  `home-assistant-taku` (Logs Writer only) is superseded by `ha-otel-writer`;
  its key should be revoked. The new accounts are on an
  `infrastructure-as-code` branch, **not yet applied**: a Scalr plan and apply
  would use the last of this month's free runs. Decision 2026-12-16:
  `ha-meadow-close-otel` and `homelab-logs` are created by hand in the GCP
  console and imported through Scalr (`gcp/imports.tf` on that branch, about
  three runs) after the quota resets in January. `homelab-metrics` and the WIF
  pool, provider and bindings were created the same way on 2026-12-18 and are
  added to the same branch's import blocks. Until then they and their
  prefix-scoped bucket bindings exist only if someone made them by hand.
* Every series and log line carries `site` and `tier`.
* HA alerts, and "homelab heartbeat missing", are evaluated in GCP, never in
  the cluster or in a Grafana that runs there.

### D6. Where Grafana runs

TODO (open): homelab / Grafana Cloud / small GCP VM. A homelab Grafana makes
the unified view best effort, so it must never be the alerting path for HA.

## Options considered

* Vector for all metrics: rejected for the homelab (no Kubernetes service
  discovery for scrape targets, as far as we know). Preferred for HA, with an
  unsolved write leg (see D1).
* Alloy for all metrics: rejected for logs only, since it can't write GCS.

TODO: fill from the spike and the open questions (self-hosted Mimir/Thanos,
Loki on the existing `taku_grafana_loki_logs` bucket, GMP self-deployed
collection, Grafana Cloud).

## Consequences

* HA stays up and alerting when the homelab is down, at the price of two
  separate collection stacks to maintain.
* GCP spend scales with samples ingested, so the GMP leg of homelab metrics is
  an allowlist, not everything. TODO: measured rate and monthly estimate.
* Argo apps added to `homelab-apps` for the cluster side: `alloy-operator`,
  `prometheus-operator-crds`, `alloy`, `prometheus`, `vector-agent`,
  `vector-aggregator`. DaemonSets and StatefulSets
  set `rollout.yaml: enabled: false` since the default canary only wraps
  Deployments.
* GCP resources (projects, APIs, service accounts, buckets, budgets) land in
  `infrastructure-as-code/gcp` as one batched PR to limit Scalr runs.

## Phases

0. Spikes and this ADR (spikes skipped). 1. GCP foundation (done, one IAM
binding pending: infrastructure-as-code#41). 2. HA production (logs done,
metrics blocked on auth, D1). 3. Homelab metrics (done 2026-12-18). 4. Homelab
logs (WIF live; Cloud Logging 400 open). 5. Talos logs.
6. Grafana and dashboards. 7. Alerting and failure drills. 8. Cost and
hardening.
