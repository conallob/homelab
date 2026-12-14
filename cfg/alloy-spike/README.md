# Alloy -> Google Telemetry API spike

Phase 0 of [`docs/decisions/005-observability.md`](../../docs/decisions/005-observability.md).
Throwaway: it answers "does Alloy's OTLP exporter write metrics that Google
can query with PromQL?" before anything is built on that assumption.

Two arms, same target, same project, so the results compare directly:

* **A (`config.alloy`)**: Alloy. The homelab leg will use Alloy for Kubernetes
  service discovery regardless; this arm proves the OTLP path.
* **B (`vector.yaml`)**: Vector alone. If it works, Home Assistant runs one
  process (Vector) for logs and metrics.

## Run

```bash
export GCP_PROJECT=<scratch project with telemetry.googleapis.com enabled>
export GCP_TOKEN=$(gcloud auth print-access-token)   # ~1h lifetime
export SPIKE_TARGET=192.168.7.2:9313                 # optional, Cloudprober

alloy run --server.http.listen-addr=127.0.0.1:12345 cfg/alloy-spike/config.alloy
```

Arm B (distinct `site` label so the two arms don't overwrite each other:
change `site` in `vector.yaml` to `spike-vector` first):

```bash
vector --config cfg/alloy-spike/vector.yaml
```

Use a scratch project, not the production one. The caller needs
`roles/telemetry.metricsWriter` (verify the exact role name) and
`roles/monitoring.viewer` for the checks below.

## Check

Wait about two minutes, then query Google's PromQL endpoint:

```bash
q() {
  curl -sG -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://monitoring.googleapis.com/v1/projects/${GCP_PROJECT}/location/global/prometheus/api/v1/query" \
    --data-urlencode "query=$1"
}

q 'up{site="spike"}'
q 'rate(alloy_resources_process_cpu_seconds_total{site="spike"}[5m])'
q 'histogram_quantile(0.99, sum by (le) (rate(<a histogram from the target>_bucket{site="spike"}[5m])))'
```

## Record in the ADR

| Question | Result |
| --- | --- |
| Alloy version / bundled OTel Collector version (needs >= 0.140.0) | |
| Points accepted, or rejected for missing `location`? | |
| `location`/`cluster`/`namespace` read from resource attrs or metric attrs? | |
| `site`/`tier` queryable as labels on the series? | |
| Names mangled (dots, suffixes, `target_info`)? | |
| `rate()` and `histogram_quantile` correct on a real histogram? | |
| `otelcol.auth.google` available in this Alloy? | |
| Grafana Prometheus datasource (Google auth) can query it? | |
| Telemetry API quota and Cloud Monitoring pricing for expected sample rate | |
| **Arm B:** Vector version; does the `opentelemetry` sink accept natively scraped metrics at all? | |
| **Arm B:** points rejected for missing `location`? Can it be set without OTLP resource attributes? | |
| **Arm B:** `site`/`tier` queryable; names and types intact; `histogram_quantile` correct? | |
| **Arm B:** disk buffer + retry behave across a 1h WAN cut (only if B passes the above) | |
