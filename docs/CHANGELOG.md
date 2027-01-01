---
tags:
  - hardware
  - homelab
  - kubernetes
  - k8s
  - learning
  - rpi
  - raspberry-pi
  - talos
---
# Changelog

## 2027-01-01

* **Argo CD moved to the community `argo-cd` chart, so Dependabot can bump it**
  ([conallob/homelab-apps#203](https://github.com/conallob/homelab-apps/pull/203)).
  Dependabot can't update a version inside a Kustomize remote URL. The
  `argocd` `Application` is still synced by hand. The chart adds an
  `app.kubernetes.io/instance` label to selectors, which can't change in place,
  so the Deployments and StatefulSet were deleted and re-applied with
  `kubectl`. Argo CD stayed on v3.6.7; Dex went to 2.46.1 and Redis back from
  8.10.1 to 8.6.4, the chart's pins.

* **Argo CD's Redis was down for a few minutes during that migration.** The
  steps kept the `argocd-redis` Deployment because its selector matched. A
  server-side apply from `kubectl` doesn't remove fields another field manager
  set, even with `--force-conflicts`, so the old `secret-init` init container
  stayed in the new pod spec, which mounts no service account token, and it
  crashed. The Service already required the new label, so the old pod, still
  running, got no traffic. Deleting the Deployment and applying again fixed it.
  `kubectl diff` showed nothing, for the same reason. When moving a workload
  between installers, recreate every Deployment, not only those whose selector
  changes.

## 2026-12-31

* **Argo CD upgraded from v3.5.6 to v3.6.7**
  ([conallob/homelab-apps#196](https://github.com/conallob/homelab-apps/pull/196)).
  3.6 is tested against Kubernetes 1.37, which the cluster runs; 3.5 is not.
  Synced by hand in about a minute, with every `Application` `Synced` and
  `Healthy` afterwards. It brings Helm 4.3.3, which rejects chart schemas
  with external `$ref`s (`helm.skipSchemaValidation: true` works around it).

* **Trivy Operator was scanning images that weren't running**
  ([#195](https://github.com/conallob/homelab-apps/pull/195)).
  Its reports listed x86_64 packages: Trivy pulls the amd64 variant of a
  multi-arch image unless given a platform, and every node is arm64. Fixed by
  setting `image.platform: linux/arm64` in the Trivy config file.

## 2026-12-30

* **Trivy Operator added as a backstop for Dependabot**
  ([conallob/homelab-apps#194](https://github.com/conallob/homelab-apps/pull/194)).
  It reports fixable HIGH and CRITICAL CVEs in running images, and nothing
  else: no audits, no blocking, no notifications.

* **Argo CD's own `Application` moved into the `homelab-platform`
  ApplicationSet** ([conallob/homelab-apps#193](https://github.com/conallob/homelab-apps/pull/193)),
  replacing a hand-applied manifest. Sync stays manual, with no prune.

* **Hubble's proxy moved to the platform ApplicationSet, with auto-sync**
  ([#193](https://github.com/conallob/homelab-apps/pull/193)). A canary is
  promoted only if an analysis finds it up and still refusing anonymous
  requests. Cilium, the Gateway API CRDs and Argo CD stay manual: the
  `lib/rollout` canary only covers a Deployment.

* **Hubble Relay and UI**, at https://hubble.lab.taku.ie behind Google sign-in
  ([conallob/homelab-apps](https://github.com/conallob/homelab-apps)'s
  `platform/cilium` and `apps/hubble`). Hubble's certificates moved from the
  chart's `helm` method to its `cronJob` one: under Argo CD the former mints a
  new CA on every render, so Relay could not have trusted the agents.
  - **Radar could not reach Relay** at first: the new network policy on Relay
    admitted only `hubble-ui`. Fixed by also admitting Radar's pods
    ([#192](https://github.com/conallob/homelab-apps/pull/192)), rather than
    granting Radar `pods/portforward` in `kube-system`.

* **Seven Argo CD apps were stuck re-syncing** (`StuckDriftLoop`, 300+ self-heal
  attempts since 2026-12-27 by the counter; the drift itself is older). Each
  sync succeeded and left the app `OutOfSync`, because the default diff
  compares the manifest as written with a live object the API server has
  filled in or trimmed: CRD schema defaults (`Gateway`, `ServiceMonitor`,
  `TalosUpgrade`, `Hardware`), `preserveUnknownFields: false` on seven Longhorn
  CRDs, and probably `volumeMode` in `StatefulSet` claim templates. Fixed by
  making server-side diff Argo CD's global default, to match
  `ServerSideApply`
  ([conallob/homelab-apps#190](https://github.com/conallob/homelab-apps/pull/190)),
  not with per-field ignores. It needs a hand sync of the `argocd` app and an
  application controller restart to take effect.
  - **The 2026-12-10 entry was wrong that one `HTTPRoute` fix covered every
    app:** other kinds were drifting too. That fix
    ([#130](https://github.com/conallob/homelab-apps/pull/130)) was also unsafe,
    since `RespectIgnoreDifferences` stops Argo syncing edits to ignored
    fields such as a route's `matches`. #190 removes it.

## 2026-12-26

* **All seven nodes are on Talos v1.14.9**, rolled out by `tuppr` after one
  failed attempt and one drive fault. `TalosUpgrade/cluster` read `Completed`
  at the end, `talosctl version` and the `lab.taku.ie/talos-version` labels
  (filled in by the post-hook this time) show v1.14.9 on every node, and etcd
  has three members, no learner, one raft index and term 38.
  - **Build and canary.** The image comes from
    [conallob/talos-builder#15](https://github.com/conallob/talos-builder/pull/15)
    (a `pkgs` pin and a new tag). `lab-ctrl-3` was upgraded by hand first as the
    canary and passed. `tuppr` was pointed at v1.14.9 in
    [conallob/homelab-apps#180](https://github.com/conallob/homelab-apps/pull/180).
    It completed `lab-ctrl-2`, `lab-ctrl-1`, `lab-node-1` and `lab-node-2`
    (rollout started 2026-12-24 01:29Z).
  - **`lab-node-3` failed, and the cause was never confirmed.** `tuppr`'s Job
    `cluster-lab-node-3-c92a2e7e` ran about 17 minutes (01:29-01:46Z) and
    failed with "Upgrade Job failed while node remained at v1.14.8"; with
    `retries: 0` the `TalosUpgrade` went `Failed` and stays there. The Job pod and
    its logs were gone by the time anyone looked, so there is no trace of why;
    `machined` logs on `lab-node-3` showed no upgrade attempt and the node never
    rebooted. It happened while `lab-node-2` had just come back from its own
    reboot and was about to lose its NVMe (next item), which makes a Longhorn
    drain or eviction stall the likeliest cause, but that is a guess. My first
    hypothesis, a Longhorn PodDisruptionBudget blocking eviction on `lab-node-3`,
    did not hold: its instance-manager had no PDB.
  - **`lab-node-2`'s NVMe controller died** about five minutes after its
    upgrade reboot (kernel log 01:34:36Z: `Device not ready; aborting reset,
    CSTS=0x3`, a function-level reset timing out after 65 s, `Disabling device
    after reset failure`, then XFS shutting the Longhorn filesystem down on the
    log write error at 01:35:46Z). The first Longhorn symptom, `open
    /var/mnt/longhorn/longhorn-disk.cfg: input/output error`, came after the
    kernel's, not before. A soft reboot did not recover it: the PCIe link came
    up `down` (`brcm-pcie fd500000.pcie: link down`) and the drive was not
    enumerated. A full power-off recovered it at 21:07Z: XFS replayed its
    journal, `longhorn-disk.cfg` and `replicas/` were intact, and it has logged
    no NVMe errors since, including through a 33 GB Longhorn rebuild. The drive
    is a DRAM-less Micron/Crucial-type device (PCI ID `c0a9:540a`, 32 MiB host
    memory buffer, `missing or invalid SUBNQN field`); `lab-node-1`, also a CM4
    on v1.14.9, has a working NVMe, so I do not blame the kernel. **Root cause
    unknown**: a drive firmware fault is the likeliest explanation, a power or
    link problem on that blade the other. If it recurs, replace the drive; the
    kernel arguments `nvme_core.default_ps_max_latency_us=0` and
    `nvme.max_host_mem_size_mb=0` are the options I would try first and have not
    been applied.
  - **Longhorn, by hand.** Before retrying `lab-node-3`, the three attached
    volumes (`2079d53f…`, `baf79917…`, `ec7b765d…`) had exactly two replicas,
    on `lab-node-1` and `lab-node-3`, so draining `lab-node-3` would have
    left one copy. I patched `spec.numberOfReplicas` to 3 on each, which put
    a copy on `lab-node-2` (this drifts from the StorageClass's 2 and is
    still set). The two `esphome-device-builder` volumes were empty (0 bytes,
    statefulsets at 0/0, no remote build servers yet), so I deleted their PVCs;
    the claims come back, empty, when the statefulsets scale up. After the
    final rollout `pvc-2079d53f…` read `degraded` while a replica resynced: not
    seen to finish. `longhorn-manager-z98lb` on `lab-node-2` shows 109
    restarts in 23 days, which I have not explained.
  - **How the retry was done.** `Failed` is terminal for `tuppr`. The CRD text
    mentions "the reset annotation" without naming it; the name is in `tuppr`'s
    own operations docs: `kubectl annotate talosupgrade cluster
    tuppr.home-operations.com/reset="$(date)"`. That wipes the runtime
    state (phase, completed and failed nodes, hook progress) and restarts with the
    spec unchanged. `tuppr` checks each node's version, so the already-upgraded
    nodes (including the hand-upgraded `lab-ctrl-3`) were recorded as complete
    rather than upgraded again. With every volume at three copies, `lab-node-3`
    took 2m38s and `lab-node-4` 3m47s, both rebooting, then the
    `label-talos-version` post-hook.
  - **Slips of mine.** Wrong Longhorn namespace (`longhorn-system`; it is
    `longhorn`), and a worker given as a `talosctl` endpoint (endpoints must be
    control planes, never a worker or the API VIP).

* **talos-builder is ported to Talos v1.15.0, untested.**
  [conallob/talos-builder#16](https://github.com/conallob/talos-builder/pull/16)
  moves `pkgs` to `release-1.15` (`v1.15.0-11-g5d965ca`) and the kernel to
  `rpi-7.3.y` pinned by commit (7.3.10, `5dbeae9b…`), because the RPi
  `stable_*` tags are all still 6.18. That branch already carries the macb PCIe
  posted-write flush and EEE/LPI changes, so four patches were dropped and one
  (the TX stall watchdog) was refit. The kernel config was regenerated by hand
  and the `hack/modules-arm64.txt` module list (365 to 261 entries) was derived
  statically, without a kernel build.
  [#17](https://github.com/conallob/talos-builder/pull/17) then dropped our GRUB
  by-UUID patch: Talos 1.15.0 builds GRUB with prefix `(,gpt3)/grub` so GRUB
  reads `grub.cfg` from the disk it booted from, the same root cause. That is
  my reading of the upstream source, not something booted: the acceptance test
  is a CM5 with a blank NVMe fitted that must reach Talos, not `grub>`.
  **Nothing has been built or booted.** The next step is a `v1.15.0-rc0` tag
  (the owner's to push), then a manual canary on `lab-ctrl-3`, not `lab-node-2`.
  Work continues in a separate session on `conallob/talos-builder`.

* **`bin/upgrade-talos-worker.sh` upgrades one worker at a time, for the Talos
  version bumps `tuppr` does not handle** (v1.14 to v1.15,
  [conallob/homelab#74](https://github.com/conallob/homelab/pull/74)). It refuses to start
  while an attached Longhorn volume is degraded, drains the node, runs
  `talosctl upgrade --image` with the node's own Image Factory schematic (read
  from its running `schematic` extension, so `iscsi-tools` and
  `util-linux-tools` survive), sets `lab.taku.ie/talos-version`, uncordons,
  prints `ext-iscsid`, NVMe and PCIe checks, and waits for Longhorn volumes to
  be healthy again before it exits. `-n` is a dry run. Its preflight prints
  `TalosUpgrade/cluster` and reminds you to keep `tuppr` from acting on the node.
  - **Not run against the cluster.** It was tested only against stub `talosctl`
    and `kubectl` (dry run, full run, an unhealthy attached volume blocking it
    before any change, a declined prompt, an upgrade failure printing the
    rollback command). The `awk` that reads the schematic id assumes the
    `talosctl get extensions` table layout seen on `lab-node-1` (v1.14.9).
  - **Why a script and not a `tuppr` change.** The workers' installer image is a
    factory schematic (`patch-cm4-install-image.yaml`), which `tuppr` only
    retags, and the v1.15 move was not something to hand it unattended: kernel
    and `libcrypto` changes had to be seen on the control planes first.

## 2026-12-29

* **Grafana sign-in: role rules were being ignored, and the last fix left it
  open to any Google account.** After
  [conallob/homelab-apps#181](https://github.com/conallob/homelab-apps/pull/181)
  both `conall@taku.ie` and `conall@gmail.com` could log in but were plain
  Viewers. Root cause, read from the Grafana 13.4.0 source and `defaults.ini`
  (not from the running pod): `[auth.google]` defaults to
  `skip_org_role_sync = true`, and with that `UserInfo` skips role extraction, so
  `role_attribute_path`, `role_attribute_strict` and `allow_assign_grafana_admin`
  are never read. The Grafana docs say the default is `false` since 10.3; for
  Google in 13.4 it is not, and generic OAuth and GitHub do default to `false`.
  Consequence of my #181: it dropped `allowed_domains` and relied on strict mode
  to deny unnamed accounts, so until the fix any Google account could sign in as a
  Viewer (LAN only, behind `lab-gateway`). Fix:
  [conallob/homelab-apps#189](https://github.com/conallob/homelab-apps/pull/189)
  sets `skip_org_role_sync: false`. Lesson: when a Grafana auth setting seems to
  do nothing, check the provider's own default for `skip_org_role_sync` before the
  expression, and test a denied account, not only the allowed ones.

## 2026-12-24

* **Grafana sign-in: `conall@gmail.com` admitted, server admin granted.**
  Grafana ([conallob/homelab-apps#179](https://github.com/conallob/homelab-apps/pull/179))
  let `conall@taku.ie` log in through Google but without admin, and denied
  `conall@gmail.com` after a successful Google login. Two causes, one certain
  and one likely. Certain: `auth.google.allowed_domains: taku.ie` admits only that
  domain, and adding `gmail.com` to it would admit every Gmail account.
  Likely (not confirmed: Grafana's logs and live user were not readable from the
  session): the role expression returned `Admin`, which is only the
  organisation role; the server admin needs `allow_assign_grafana_admin` and the
  role `GrafanaAdmin`. Fix in
  [conallob/homelab-apps#181](https://github.com/conallob/homelab-apps/pull/181):
  drop `allowed_domains`, set `role_attribute_strict` so an account the
  expression does not name is denied at login, and map `conall@taku.ie` and
  `conall@gmail.com` to `GrafanaAdmin` and any other `@taku.ie` account to
  Viewer, the same people as the Tinkerbell and Argo CD access rules. The role is
  set on login, so sign out and in again after Argo CD syncs.

## 2026-12-22

* **Grafana added, with Prometheus and Google data sources.**
  [conallob/homelab-apps#179](https://github.com/conallob/homelab-apps/pull/179)
  adds `apps/grafana` (chart 15.5.2 from `grafana-community/helm-charts`:
  the `grafana/helm-charts` copy is no longer maintained, its README says it
  moved; Grafana 13.4.0) at https://grafana.lab.taku.ie, with four provisioned
  data sources: the local Prometheus, Google Cloud Monitoring (also the
  Telemetry API metrics, with the PromQL query type), Google Cloud Logging
  (plugin 1.9.0, Apache-2.0, from Google) and Google BigQuery (plugin 3.6.0).
  The Google ones use `authenticationType: gce`, which the Grafana Google SDK
  resolves with `google.DefaultTokenSource` (I read this in its source), so it
  should follow `GOOGLE_APPLICATION_CREDENTIALS` to a Workload Identity
  Federation file, as Alloy does: no key. They act as the existing read-only
  `grafana-reader` account (Monitoring Viewer, Logs Viewer, object viewer on
  `taku-obs-logs`) rather than a new one; its impersonation binding by
  `grafana/grafana` and two BigQuery roles are added in
  [conallob/infrastructure-as-code#43](https://github.com/conallob/infrastructure-as-code/pull/43)
  (draft, applied in January). Sign-in is Google, restricted to `taku.ie`, with
  the existing "Homelab SSO" client. **Not done, and not verified:** there is
  **no Google Cloud Storage data source**: I found no Grafana plugin for it
  (guessed plugin ids returned "not found"; the catalog's search was blocked,
  so that is not proof). The logs in `taku-obs-logs` can be queried through
  BigQuery with an external table. Nothing here has run on the cluster:
  `gce` auth with a WIF file, the Google sign-in role mapping, and the plugin
  download from grafana.com are all untested.
  **Before the Google data sources work, by hand** (the same way the other
  homelab accounts were made; the first Scalr run in January adopts them, the
  import blocks are in the infrastructure PR):

  ```bash
  gcloud iam workload-identity-pools providers update-oidc talos \
    --project=observability-494609 --location=global --workload-identity-pool=homelab \
    --attribute-condition="assertion.sub in ['system:serviceaccount:vector-aggregator:vector-aggregator', 'system:serviceaccount:alloy:alloy', 'system:serviceaccount:grafana:grafana']"
  ```

  ```bash
  gcloud iam service-accounts add-iam-policy-binding \
    grafana-reader@observability-494609.iam.gserviceaccount.com \
    --role=roles/iam.workloadIdentityUser \
    --member="principal://iam.googleapis.com/projects/430635468733/locations/global/workloadIdentityPools/homelab/subject/system:serviceaccount:grafana:grafana"
  ```

  ```bash
  for role in roles/bigquery.dataViewer roles/bigquery.jobUser; do
    gcloud projects add-iam-policy-binding observability-494609 \
      --member="serviceAccount:grafana-reader@observability-494609.iam.gserviceaccount.com" \
      --role="$role" --condition=None
  done
  ```

  ```bash
  gcloud services enable cloudresourcemanager.googleapis.com --project=observability-494609
  ```

  Also add `https://grafana.lab.taku.ie/login/google` as a redirect URI on the
  "Homelab SSO" Google OAuth client. The first command replaces the provider's
  attribute condition: it must list all three subjects, or Alloy's and the log
  aggregator's tokens stop being accepted.

## 2026-12-20

* **Home Assistant metrics: the Alloy add-on scrapes Home Assistant and Alloy
  itself and writes to Google's Telemetry API at both sites.** Woodlands
  ([conallob/Home-Assistant-Config#131](https://github.com/conallob/Home-Assistant-Config/pull/131))
  and Meadow Close ([conallob/Home-Assistant-Meadow-Close#9](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/9))
  each carry `alloy/metrics.alloy`, loaded through the add-on's
  `extra_config_path`, writing as `ha-otel-writer` and `ha-meadow-close-otel`
  with a service-account key (HA has no identity provider for Workload Identity
  Federation). The add-on ([conallob/hassio-addons#53](https://github.com/conallob/hassio-addons/pull/53))
  gained `stability_level` (needed because `otelcol.auth.google` is
  public-preview) and `google_credentials_path`. Same pipeline as the cluster's
  Google leg: allowlist, `gcp.project_id` and `location=europe-west2`, batches
  of 200. Not yet confirmed: the `homeassistant_*` allowlist names come from
  the integration's documentation, not from either instance's output, and
  neither site had `up{job="home_assistant"}` equal to 1 in Google at the time
  of writing.

* **Bug: both HA scrapes of Home Assistant were `up == 0` from the first
  start.** Alloy logged `Failed to scrape Prometheus endpoint` once a minute,
  naming `up{job="home_assistant"}`, which says nothing about why. **Cause:**
  the Supervisor log showed `Not permitted API access: 4f8920b1_alloy` every
  minute, aligned with the scrape. The add-on's `config.yaml` had no
  `homeassistant_api: true`, so the Supervisor refused the proxy to Core
  (`http://supervisor/core/api/prometheus`); its README's claim that the
  Supervisor token works automatically was wrong. Found on Woodlands only
  (Meadow Close has no Supervisor log tool here); Meadow Close logged the same
  warnings, so it is probably the same cause. **Fix:**
  [conallob/hassio-addons#54](https://github.com/conallob/hassio-addons/pull/54)
  adds the permission and moves the path from `__address__` (which is
  `host[:port]` only) to `metrics_path`. Per review the add-on version stays
  1.23.0, to match upstream, so Supervisor does not offer an update: both
  installs must rebuild the add-on. Not run against a live Supervisor.

* **`site`, `tier` and `node` labels made consistent across the three
  tiers.** In Google, the homelab series had `node` but no `site`, and the HA
  series had `site` but no `node`, so `count by (site, node) (up)` could not
  group them. The cluster's Google leg now adds `site="homelab"` and
  `tier="best-effort"` ([conallob/homelab-apps#178](https://github.com/conallob/homelab-apps/pull/178),
  Google only; the local Prometheus is the homelab's alone), and the HA sites
  add `node="ha-woodlands"` and `node="ha-meadow-close"`
  ([Home-Assistant-Config#132](https://github.com/conallob/Home-Assistant-Config/pull/132),
  [Home-Assistant-Meadow-Close#10](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/10)).
  Those two values are placeholders I chose: I could not read the real
  hostnames, and a site is a single machine. Kube-state-metrics series (pods,
  deployments) carry no `node`, so they still group under an empty one.
  Changing a label later starts new time series in Google rather than
  renaming old ones.

* **Cloudprober is scraped on both HA sites although it does not work there
  yet.** I removed the scrape because the add-on has a config problem and the
  target was always `up == 0`; I restored it on request. Until it is fixed
  `up{job="cloudprober"}` stays 0 and Alloy logs a scrape warning every 30s.
  It runs in the homelab cluster only.

## 2026-12-18

* **Metrics: Alloy (via the Alloy Operator) feeds a local Prometheus on
  Longhorn and, through an allowlist, Google's Telemetry API. Confirmed
  working end to end.** [conallob/homelab-apps#170](https://github.com/conallob/homelab-apps/pull/170)
  (`alloy-operator`), [#171](https://github.com/conallob/homelab-apps/pull/171)
  (`prometheus`, `alloy`, `prometheus-operator-crds`, ServiceMonitors on
  `node-exporter` and `kube-state-metrics`), [#172](https://github.com/conallob/homelab-apps/pull/172),
  [#173](https://github.com/conallob/homelab-apps/pull/173),
  [#174](https://github.com/conallob/homelab-apps/pull/174),
  [#175](https://github.com/conallob/homelab-apps/pull/175),
  [#176](https://github.com/conallob/homelab-apps/pull/176) and
  [#177](https://github.com/conallob/homelab-apps/pull/177).
  Shape: Alloy discovers what to scrape from `ServiceMonitor`/`PodMonitor`
  objects (CRDs only, from the `prometheus-operator-crds` chart; there is no
  Prometheus Operator), plus the kubelet and cAdvisor of every node through the
  API server proxy. Everything goes to `prometheus.remote_write` (Prometheus
  15d / 8 GB on a 10 Gi Longhorn PVC) and a ~20-metric allowlist goes on over
  OTLP to `telemetry.googleapis.com`. Why CRDs: the first version listed
  scrape targets in `alloy.alloy`, so every new workload meant editing it; with
  monitors an app ships its own and nothing here changes. Confirmed from Google
  (`count by (job) (up)` through its Prometheus query API): `kubelet` 7,
  `cadvisor` 7, `prometheus-node-exporter` 7, `kube-state-metrics` 1. Not
  confirmed: an `alloy` self-scrape job (`up` is allowlisted, so it should be
  there); the local `up == 0`.

* **Bug: the local Prometheus returned 404 to every remote write, because a
  flag silently vanished from the chart render.** Alloy logged `remote write
  receiver needs to be enabled with --web.enable-remote-write-receiver`.
  **Cause:** the chart's `server.extraArgs` is a map, and
  `extraArgs: {web.enable-remote-write-receiver: null}` means "delete this key"
  to Helm's values merge, so the flag was dropped. It only showed in the
  Argo CD render: a local `helm template` still printed it, which hid the fault
  until `kubectl get sts -o jsonpath` showed only `--web.enable-lifecycle`.
  **Fix:** [#172](https://github.com/conallob/homelab-apps/pull/172) uses
  `server.extraFlags`, a list, and repeats `web.enable-lifecycle` because the
  list replaces the chart's default. Confirmed by the 404s stopping.

* **Bug: Google's Telemetry API rejected the first writes, one problem at a
  time, and each answer named only the first.** Authentication, Workload
  Identity impersonation, the role and the network path were fine from the first
  request (Google parsed the body); what failed was the data: (1) `Resource is
  missing required attribute "gcp.project_id"` ([#175](https://github.com/conallob/homelab-apps/pull/175));
  (2) `location / region / zone label cannot be set to "global"`, so the
  `location` resource attribute must be a real Google Cloud region
  ([#176](https://github.com/conallob/homelab-apps/pull/176): `europe-west2`,
  London, the closest to Ireland; the cluster is not in Google Cloud, so it is
  only a label, and changing it later starts new time series); (3) `A maximum
  of 200 points can be written in a single request`, while the batch processor
  sent 1369 ([#177](https://github.com/conallob/homelab-apps/pull/177): batch
  size and maximum both 200). `otelcol.auth.google` is public-preview, so the
  Alloy instance runs with `stabilityLevel: public-preview`. The metrics service
  account needs only `roles/telemetry.metricsWriter`, which is just
  `monitoring.timeSeries.create`; the other OTLP accounts also hold
  `roles/monitoring.metricWriter` and `roles/telemetry.writer`, which turned out
  not to be needed here.

* **Prometheus UI at `prometheus.lab.taku.ie`, behind Google sign-in.**
  [#173](https://github.com/conallob/homelab-apps/pull/173). Not exposed like
  Argo CD's: Prometheus has no authentication and runs with
  `--web.enable-lifecycle`, so a route straight to it would let anyone
  reaching the gateway call `/-/quit` and `/-/reload`. Instead the shared `lab`
  Gateway routes to an `oauth2-proxy` (the "Homelab SSO" Google client and
  1Password item, `@taku.ie` and one personal account) and a
  `CiliumNetworkPolicy` accepts port 9090 only from that proxy and from Alloy.
  Two manual steps were needed: the redirect URI
  `https://prometheus.lab.taku.ie/oauth2/callback` on the Google OAuth client,
  and the `oauth2-proxy-cookie` Secret (`openssl rand`), which is created by
  hand because it is generated, not stored. Confirmed working through the
  gateway on 2026-12-18.

* **Workload Identity Federation is live for the homelab, created by hand with
  `gcloud`, for both logs and metrics.** The same pool (`homelab`) and provider
  (`talos`) serve two Kubernetes service accounts, each impersonating its own
  Google account: `vector-aggregator/vector-aggregator` -> `homelab-logs` and
  `alloy/alloy` -> `homelab-metrics`. The provider's attribute condition was
  widened to list both. The live issuer is `https://192.168.6.101:6443`, not the
  `.6` VIP assumed on 2026-12-17; moving it to the VIP is the unapplied
  `cfg/talos/patch-apiserver-sa-issuer.yaml`. Done by hand because December's
  Scalr runs are used up: [conallob/infrastructure-as-code#43](https://github.com/conallob/infrastructure-as-code/pull/43)
  now describes all of it, including `homelab-metrics`, the widened condition and
  `import` blocks for what exists, and stays a draft until January.
  Open from the hand-made setup: the `wiftest` pod and ConfigMap in
  `vector-aggregator`, two test log entries, and a temporary Token Creator
  binding on `homelab-logs` are to be removed.

* **Other observability changes today.** The Cloud Logging 400 from the
  homelab aggregator is unsolved ([conallob/homelab-apps#169](https://github.com/conallob/homelab-apps/issues/169)).
  Vector's `data_dir` is set on both Home Assistant sites. Meadow Close ships
  UniFi syslog. A cheaper NEARLINE storage class for the log bucket is a draft
  on the infrastructure branch ([conallob/infrastructure-as-code#44](https://github.com/conallob/infrastructure-as-code/pull/44)).
  Talos kernel and service logs go to each node's Vector agent
  ([#69](https://github.com/conallob/homelab/pull/69)).

* **CI noise, not a regression.** `validate` and later `ifttt-lint` failed on
  most of today's PRs with `sed: Exec format error` inside `actions/checkout`
  (`git-submodule`, exit 127), before any repository code runs. It reproduced on
  a re-run each time and the other checks passed, so each PR got one comment and
  was merged.

## 2026-12-17

* **Drafted Workload Identity Federation for the homelab log aggregator,
  to run in January.** [conallob/homelab-apps#158](https://github.com/conallob/homelab-apps/pull/158)
  (Vector 0.64.0, projected token, `external_account` config; removes the
  ExternalSecret and the 1Password item) and a commit on the
  `infrastructure-as-code` branch (pool, OIDC provider, impersonation of
  `homelab-logs` by the aggregator's service account only, `sts` API). Not
  applied or run anywhere. Open: `gcp/homelab-jwks.json` is a placeholder that
  makes the plan fail on purpose until the cluster's JWKS is fetched, and the
  issuer (`https://192.168.6.6:6443`) is assumed from the cluster endpoint, not
  read from the cluster. The hand-made key route (above) gets logs flowing
  until then. Home Assistant keeps key files: no identity provider to federate
  from.

* **Meadow Close's first Cloud Logging writes were refused (HTTP 403,
  `Forbidden`).** Seen in the Vector add-on log on `cloud_logging_apps`; the
  batch is dropped, since a 403 is not retried. **Cause: the key in
  `/config/vector/gcp/credentials.json` is for the old, hand-made
  `home-assistant-meadow-close` account, not `ha-meadow-close-otel`.** The
  planned `ha-meadow-close-otel` (and `homelab-logs`) do not exist yet:
  `gcloud iam service-accounts list` shows neither, and `gcloud projects
  add-iam-policy-binding` for the first failed with "does not exist". The old
  account is not in `infrastructure-as-code`, and a role query against the
  project returned nothing: it holds no project roles, so it has nothing that
  lets it write to Cloud Logging. My first guess, a missing role on
  `ha-meadow-close-otel`, was wrong: there was no such account to bind.
  **Fix, in progress:** both accounts were created by hand on 2026-12-17 with
  `logging.logWriter` on the project and `objectCreator` on `taku-obs-logs`
  limited to `ha/meadow-close/` and `homelab/` (condition titles
  `ha-meadow-close-prefix-only`, `homelab-prefix-only`, as in the Terraform).
  Still to do: make a key for each, replace the file at Meadow Close, put the
  other in the 1Password item `vector/gcp-logging`, and revoke the old
  account's key. Until Terraform lands, two older bindings are broader than
  the design: `ha-otel-writer` can create objects under all of `ha/` (so also
  `ha/meadow-close/`), and `homelab-otel` under `homelab/`. In January,
  check the plan for a conflict with the hand-made bindings before applying.

* Moved `lab-node-1`'s CM4 and its NVMe from a ComputeBlade-dev to a
  ComputeBlade-basic, to investigate why `lab-node-5` won't install. Cordoned
  and drained it (instance-manager evicted cleanly: no Longhorn engines or
  replicas on the node), `talosctl shutdown`, swapped, booted. It came back as
  the same node: MAC and IP follow the CM, Talos v1.14.8, `STATE`/`BOOT`/`META`
  on the eMMC, `EPHEMERAL` and the 893 GB Longhorn volume on the NVMe, Longhorn
  node Ready and schedulable after `kubectl uncordon`. `boot-mode` read `0x1`
  (eMMC), unlike the CM5s. The baseboard label is now `computeblade-basic`.
  Two slips along the way: I first gave a worker (`.102`) as the `talosctl`
  endpoint (`PermissionDenied ... no request forwarding`: endpoints must be
  control planes), and checked Longhorn in `longhorn-system` when it lives in
  `longhorn`, so the first "no resources" result meant nothing.

* Corrected the stale `BOOT_ORDER` values in `CLAUDE.md` (`0xf12`) and
  `docs/BOOTSTRAPPING.md` (`0xf21`, plus "NVMe is excluded intentionally"),
  flagged but left alone on 2026-11-28. The CM5 control planes use `0xf162`
  (network, NVMe, eMMC, restart) and boot from NVMe: `boot-mode` on lab-ctrl-2
  read `0x6`. The live EEPROM config was not re-read, and the CM4 workers' value
  is still unverified, so the docs say so rather than asserting one.

## 2026-12-16

* **Log collection widened to the homelab and Meadow Close; the homelab agents
  no longer hold the GCP key.** Merged, **not running yet**: all three halves wait on a
  service account key. ADR 005 (D3, D5) has the detail.
  - **Homelab** ([conallob/homelab-apps#156](https://github.com/conallob/homelab-apps/pull/156)):
    the per-node Vector agents only forward to a new `vector-aggregator`
    (StatefulSet, one replica), which holds the key through an ExternalSecret
    and writes to Longhorn (20 Gi, 14 days), GCS (`homelab/`) and Cloud Logging.
    **Root cause of the stuck agents:** all seven DaemonSet pods sat in
    `ContainerCreating` from 2026-12-14 because ExternalSecret `gcp-logging`
    showed `SecretSyncedError`: the 1Password item `vector/gcp-logging` was
    never created, so the secret volume could not mount. A forward-only agent
    has no secret to wait for.
    - **Tradeoff:** one aggregator replica is a single point of failure for
      shipping, and port 6000 has no NetworkPolicy yet.
    - **Still to do:** create the `homelab-logs` service account and the 1Password
      item; apply `cfg/talos/patch-logging.yaml` if it is not on the nodes.
  - **Meadow Close** ([conallob/Home-Assistant-Meadow-Close#5](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/5)):
    the same pipeline as Woodlands, minus syslog, with `site=meadow-close`.
    The `meadow-close` label turned out to match the Cloudprober configs, so it
    is no longer an assumption.
  - **`tier` label fixed** ([conallob/Home-Assistant-Config#126](https://github.com/conallob/Home-Assistant-Config/pull/126)):
    Woodlands events said `tier=besteffort` and should say `production`. Objects
    written before the fix keep the old label.
  - **Vector config CI** (#126 and Meadow Close#5): `vector validate` on PRs
    touching `vector/`. The `expire_ms` outage of 2026-12-15 would have failed
    here. Meadow Close validates with 0.64.0, Woodlands with 0.62.0, and the add-on is 0.62.0.
  - **Workload Identity Federation is possible, from Vector 0.63.0.** I first
    said it was not, from the v0.62.0 source; the docs page described a newer
    release. It could drop the key from the homelab aggregator if GCP can trust
    the cluster's tokens (unverified). HA has no identity provider, so it keeps keys.
  - **Decided:** Woodlands metrics go through the Alloy add-on, using the
    `ha-otel-writer` account with a second key, not Vector. Not started.
  - **Service accounts:** `ha-meadow-close-otel` and `homelab-logs` will be created
    by hand in the GCP console and imported into the `infrastructure-as-code`
    Terraform after the Scalr quota resets in January.

* **The console server (`192.168.6.254`) will only serve `ser2net`.** It is waiting
  to be reinstalled, and once the cluster is bootstrapped it just exposes each
  node's UART. It no longer runs dnsmasq (DHCP/TFTP for PXE) and it is not the
  Talos log receiver.
  - **Why:** it is the one machine meant to keep working when the cluster does
    not, so it should carry nothing the cluster depends on. PXE is already
    Tinkerbell's smee, in the cluster.
  - **Tradeoffs:** provisioning a node from scratch now needs a node running
    smee (`lab-ctrl-3`), and node service logs no longer survive a cluster
    outage, because the ADR 005 D4 plan of a receiver on this machine is
    dropped for the in-cluster agent and aggregator path. For a dead cluster
    the fallbacks are `rpiboot`, `ser2net` and the JetKVMs. PXE-booting a real
    CM4 or CM5 through smee on `lab-ctrl-3` is **not yet verified**, and CM5
    netboot still fails (2026-11-28).
  - **Docs updated:** `CLAUDE.md` (provisioning flow, network table, smee node),
    `docs/SOFTWARE.md`, `docs/decisions/000-provisioning.md` and `005`
    (D4); `cfg/dnsmasq.conf` and `cfg/compute-blade.ipxe` are marked vestigial.

* **Moved `lab-ctrl-2` to a new Compute Blade dev board, with a new 128 GB NVMe
  (`INTEL SSDPEKKW128G7`) as its system disk**, so all three control planes now
  run from their NVMe ([homelab#63](https://github.com/conallob/homelab/pull/63)
  for the labels). Same Phase 2 procedure as `lab-ctrl-3`
  (2026-12-15 below); the differences are what mattered.
  - **It held three jobs, so the order was different.** `lab-ctrl-2` was the
    etcd leader, the API VIP (`192.168.6.6`) holder and the only `smee` node.
    `etcd forfeit-leadership` moved the leader to `lab-ctrl-1` (term 24 to 25)
    before the cordon; the VIP failed over by itself on shutdown; and `smee`
    was moved first (below). Longhorn held no engines or replicas on the node,
    and its instance-manager PDB was gone after the cordon, so the drain needed
    no `--force`. While it was off etcd ran on 2 of 3 members.
  - **Procedure:** zeroed the new NVMe's first 1 GiB and last ~64 MiB on a Mac
    (the tail `dd` ends in `short write ... Input/output error`, which is just
    the end of the device; both ends read back as zeros), wrote the v1.14.8
    `metal-arm64.raw.xz` (2,355,101,696 bytes, the same as for `lab-ctrl-3`),
    swapped the board, booted from the eMMC, checked the NVMe's `BOOT` was `xfs`,
    then `reset --graceful --wipe-mode system-disk --reboot`, `kubectl delete node`,
    `get systemdisk --insecure` reporting `nvme0n1`, and one `apply-config` with
    `patch-cm5-controlplane-nvme-unattended.yaml`. `STATE`, `EPHEMERAL` and
    `META` all landed on `nvme0n1`; the new etcd member was promoted from learner
    on its own and the node was `Ready` about a minute after the apply.
  - **A wrong inference, and the check that replaced it.** After the swap the node
    reported `META` on the eMMC and its NVMe `META` partition was blank, unlike
    `lab-ctrl-3`'s; GRUB then showed a two-version menu (v1.14.7 and v1.14.8),
    which only an upgraded disk has. That read as "the firmware booted the eMMC
    again, and the NVMe may not boot at all", which would have left a wiped node
    with nothing to boot. It was wrong. The firmware's own record,
    `/proc/device-tree/chosen/bootloader/boot-mode`, read `0x00000006` (NVMe).
    The most likely cause of the misleading signs, **not proven**, is the same
    image on both disks: GRUB's search by UUID finds the eMMC's `BOOT` partition
    first and reads its `grub.cfg`, and Talos keeps the eMMC's `META`. The wipe
    removes the ambiguity, since only the NVMe's `BOOT` is left. Phase 2 in
    [BOOTSTRAPPING](BOOTSTRAPPING.md) now checks `boot-mode` before wiping.
  - **Why it mattered here more than on `lab-ctrl-3`:** `lab-ctrl-2`'s
    2026-11-28 entry records the firmware reaching the NVMe, showing the U-Boot
    splash, then resetting. The v1.14.8 PCIe and GRUB patches should have ended
    that; this swap is the first evidence that they did on this board.
  - **Not tested:** PXE. CM5 netboot is still the `NETBOOT init failed` of
    2026-11-28, and `smee` was not exercised from its new node (see below).

* **Moved `tinkerbell-smee` from `lab-ctrl-2` to `lab-ctrl-3`**
  ([homelab#64](https://github.com/conallob/homelab/pull/64),
  [homelab-apps#157](https://github.com/conallob/homelab-apps/pull/157), a
  comment only), so draining `lab-ctrl-2` no longer takes PXE and the `192.168.7.67`
  VIP down. It is a label flip: the chart selects on `lab.taku.ie/tinkerbell-smee`.
  - **Tradeoff:** the old node file said smee could not live on `lab-ctrl-3`
    because it is on the Workshop Switch, not the CM4s' Shack Switch. The user
    confirmed both switches carry VLAN 5. A capture on `lab-ctrl-3`'s port showed
    frames from a CM4 (`lab-node-2`, `d8:3a:dd:...`) arriving there, but not a CM4's own
    broadcast, and no CM4 was PXE-booted through the new node, so DHCP from a CM4
    to smee on the Workshop Switch is **not yet confirmed**. The node file's
    comment says so.
  - **A label change does not move a running pod.** `nodeSelector` is read only
    at scheduling time, so after both labels were patched live the pod stayed on
    `lab-ctrl-2`. `kubectl -n tinkerbell rollout restart deploy/tinkerbell`
    moved it; the init container created `macvlan0` on `end0` on `lab-ctrl-3`
    (`mode bridge`, `127.1.1.1/32`) and the pod went `Running`.
  - **Seen on the way:** the first `kubectl logs` against a pod on `lab-ctrl-3` failed
    with `Authorization error (user=apiserver-kubelet-client ...)`. The
    kubelet's own log showed its `SubjectAccessReview` `POST` to KubePrism
    (`127.0.0.1:7445`) ending in `unexpected EOF` after hours without a
    request; the retry worked and `lab-node-1` was never affected. Probably a
    stale keep-alive connection, not confirmed. The pile of `Unauthorized`
    lines in the same log were all from the node's first minute, before its
    certificates rotated.

## 2026-12-15

* **Brought the 1Password vault copies up to date** (`talos/20260920/controlplane.yaml`,
  `worker.yaml` and `talosconfig`), closing the last open step of the Kubernetes API VIP
  rollout ([decision 004](decisions/004-kubernetes-api-vip.md)).
  - **Before:** both bases still named the retired `https://192.168.6.101:6443` endpoint (so a
    rebuilt node would have tried to join through `lab-node-1`, now a worker), the control-plane
    base lacked the VIP and its certificate names, the worker base still carried the superseded
    install image `37656798...:v1.14.1` that made `tuppr` refuse the v1.14.8 rollout (see
    2026-12-14), and the `talosconfig` listed only `192.168.6.101` as its endpoint.
  - **Now:** the control-plane base has the endpoint `https://192.168.6.6:6443`, the SANs
    `192.168.6.6`, `api.lab.taku.ie` and `k8s.lab.taku.ie`, and the `Layer2VIPConfig`; the worker
    base has the endpoint and the `4d3af2e8...:v1.14.7` installer; the `talosconfig` lists
    `192.168.6.201`, `.202` and `.203`. Each was built with `talosctl machineconfig patch`,
    validated with `--mode metal`, diffed against the old copy with comments stripped (only
    the intended lines differed), uploaded, then fetched back and compared byte for byte.
    The previous copies are kept in the vault as `<file>.pre-20261215`.
  - **Effect on recipes:** `patch-apiserver-vip.yaml` is no longer applied in a join build, since
    a second application can duplicate the SAN list; the worker build's endpoint and install-image
    patches are now no-ops, kept in the recipe so it builds from an older copy.

* **Observability: Home Assistant core logs fixed, logs split by source**
  (ADR [005](decisions/005-observability.md)).
  - **Per-source GCS prefixes.** [Home-Assistant-Config#121](https://github.com/conallob/Home-Assistant-Config/pull/121)
    writes each `log_source` to its own prefix
    (`ha/woodlands/log_source=<source>/date=/hour=`). The 20 objects written
    before that were moved into `log_source=remote_syslog/` with
    `gcloud storage mv` after checking their contents: all were remote syslog,
    none mixed.
  - **Noise.** [#122](https://github.com/conallob/Home-Assistant-Config/pull/122)
    removes the `console` sink (it echoed every event, remote syslog
    included, into the add-on log that Home Assistant keeps) and drops
    debug-level syslog and the gateway's `coredns` ad-block events, which
    carry each client's IP, MAC and the domains they asked for.
  - **Bug: the core log never reached GCS.**
    - *Symptom:* no `log_source=home_assistant_core/` objects existed, and no
      errors anywhere.
    - *Root cause:* #120 read `/config/home-assistant.log`, which HAOS does
      not write (the only match is a stale `home-assistant.log.fault`), and a
      file source on a missing path is silent.
    - *Fix:* [#124](https://github.com/conallob/Home-Assistant-Config/pull/124)
      reads the host journal (`SYSLOG_IDENTIFIER=homeassistant`, confirmed
      with `ha host logs --identifier homeassistant`) and joins traceback
      lines with a `reduce` transform. Needs the Vector add-on's
      `journald: true` and `journalctl`
      ([hassio-addons#50](https://github.com/conallob/hassio-addons/pull/50),
      0.62.0).
  - **Bug: #124 failed to load.** The `reduce` option is `expire_after_ms`; I
    wrote `expire_ms`. Vector logged `Configuration error` and aborted the
    reload, so the running process kept its old config and only a restart
    would have failed. Fixed in [#125](https://github.com/conallob/Home-Assistant-Config/pull/125).
    The repo's CI does not read `vector/`, so the add-on log is the only check.
  - **Backfill.** With no checkpoint, the journald source starts at the
    beginning of the current boot, so the first run sent everything since the
    host booted (the first object seen was dated 2026-12-11).
  - **Decision: gzip stays.** zstd ([#123](https://github.com/conallob/Home-Assistant-Config/pull/123))
    was closed unmerged: whether the GCS sink accepts `compression: zstd` was
    never confirmed, and BigQuery cannot load zstd-compressed JSON from GCS.
  - **Staged, not live:** other add-ons' logs as `home_assistant_apps`
    (`vector/apps.yaml.disabled`), to be enabled once `journalctl` is
    confirmed to read the host journal.
  - **Service accounts, not applied.** An `infrastructure-as-code` branch adds
    `ha-meadow-close-otel` and `homelab-logs`, makes `homelab-otel`
    metrics-only, and gives each log writer its own prefix. It also adds the
    missing dependency that caused the `grafana-reader` race
    ([#41](https://github.com/conallob/infrastructure-as-code/issues/41)).
    It has no PR because Scalr is at 49 of 50 free runs this month and a PR
    plan plus a merge plan and apply would exceed it; see
    [#42](https://github.com/conallob/infrastructure-as-code/pull/42) for the
    run tracking. The Meadow Close site label `meadow-close` is an assumption.
  - **Still to do:** revoke the old `home-assistant-taku` key; `syslog_udp`
    logs about 2.5 `unable to parse input as valid syslog message` errors a
    second from some sender that is not speaking syslog (a raw `socket` source
    would capture it); the Cloudprober add-on fix still needs a version bump;
    metrics remain off.

* **Moved `lab-ctrl-3` to a new Compute Blade dev board, with a new 128 GB NVMe
  (`SK900-128GB`) as its system disk** (labels `computeblade-dev` /
  `uptime-labs` from [homelab#60](https://github.com/conallob/homelab/pull/60)).
  Before this it ran from its eMMC with no NVMe fitted.
  - **Drain:** the same order as `lab-ctrl-1` above. `etcd status` (3 healthy
    members, `lab-ctrl-2` leader and VIP holder, so `forfeit-leadership` on
    `lab-ctrl-3` was a no-op), cordon, a check that Longhorn held no engines or
    replicas on the node (its instance-manager PDB went away on its own), drain,
    `talosctl shutdown`. `talosctl` used `-e 192.168.6.201`, never the node itself
    or the VIP.
  - **The plan that did not work as stated:** the idea was to reset the node into
    maintenance mode and pick the NVMe as the install disk, before blanking the
    eMMC. A reset limited to `STATE` and `EPHEMERAL` keeps the eMMC image, so the
    node would come back in maintenance mode on the eMMC; the install disk is
    only honoured by a real install (netboot or live media), and CM5 netboot is
    still failing (`NETBOOT init failed`, 2026-11-28). The Phase 2 procedure in
    [BOOTSTRAPPING](BOOTSTRAPPING.md) was used instead.
  - **Procedure:** wrote the v1.14.8 `metal-arm64.raw.xz` to the NVMe on a Mac
    (2,355,101,696 bytes, after zeroing its first 1 GiB), swapped the board, fitted
    the NVMe and booted. Before blanking anything: `get discoveredvolumes` showed
    `nvme0n1p3` `BOOT` as `xfs` and `nvme0n1p1` `EFI` as `vfat`, and `META` was
    already resolving to `nvme0n1p4` while `STATE` and `EPHEMERAL` were still on
    the eMMC. That fits the boards' real `BOOT_ORDER` of `0xf162` (network, then
    NVMe, then eMMC), so the node was probably already booting the NVMe. Then
    `reset --graceful --wipe-mode system-disk --reboot`, `kubectl delete node`,
    `get systemdisk --insecure` reporting `nvme0n1`, and the join config built
    with `patch-cm5-controlplane-nvme-unattended.yaml` (no VIP patch: the vault
    base already carries it) and applied once.
  - **Result:** `STATE`, `EPHEMERAL` (126 GB) and `META` all on `nvme0n1`; it
    joined etcd as a new member (`faae54f0...`), was a learner for about a
    minute, and was promoted to a voting member by itself; three members on the
    same raft index and term, no errors; Node `Ready` with no cordon, since it was
    a fresh Node object.
  - **Slip:** the tail-of-disk zeroing was skipped, because `S` was unset in the
    shell and `dd` rejected the negative `seek`; nothing was written by that
    command. The image write covered the start of the disk, so this had no effect.
  - **Unchanged:** the MAC (`88:a2:9e:51:a1:c7`) and IP (`192.168.6.203`), because a
    CM5's MAC lives on the compute module, not the carrier board, so no Unifi
    reservation or Tinkerbell `Hardware` change followed. The Workshop Switch port
    and `jetkvm-homelab-ctrl-3` attachment are also the same, since the new
    baseboard went onto the existing cables.

* **Moved `lab-ctrl-1` to a new Compute Blade dev board** (`baseboard`
  `cm4-io-base-b` / `waveshare` becomes `computeblade-dev` / `uptime-labs`
  in `cfg/talos/nodes/lab-ctrl-1.yaml` and `docs/HARDWARE.md`). Its 128 GB
  NVMe, the system disk, moved with it.
  - **Order:** `etcd status` first (3 healthy members; `lab-ctrl-2` was the
    leader, so no `forfeit-leadership` was needed), then `kubectl cordon` and
    `kubectl drain --ignore-daemonsets --delete-emptydir-data`, then
    `talosctl shutdown`. While it was off etcd ran on 2 of 3 members, so
    `lab-ctrl-2` and `-3` were left alone and `talosctl` used
    `-e 192.168.6.202`, not the node being swapped.
  - **Longhorn's instance-manager PDB** (`minAvailable: 1`, 0 allowed
    disruptions) would have blocked the drain. Cordoning first made Longhorn
    remove it on its own, because `lab-ctrl-1` has no Longhorn disk and
    held no engines or replicas (checked with
    `kubectl -n longhorn get engines.longhorn.io,replicas.longhorn.io -o wide`).
    The drain then completed without `--force`.
  - **Result:** the node booted from the NVMe into the existing Talos install
    (uptime 327 s at the check), `STATE`, `META` and `EPHEMERAL` all on
    `nvme0n1`, etcd back at 3 members on the same raft index and term, and the
    MAC `88:a2:9e:51:a3:0a` and IP `192.168.6.201` unchanged, so no Unifi
    reservation or Tinkerbell `Hardware` change was needed. Uncordoned
    afterwards.
  - **Fixed on the way:** the `lab-ctrl-1` `Hardware` object in
    `apps/tinkerbell` named `192.168.6.200`, not the node's real
    `192.168.6.201`
    ([homelab-apps#155](https://github.com/conallob/homelab-apps/pull/155)).
    `allowPXE` is `false` for this node, so it had no effect on boot.
  - **Left as is:** the switch port and `jetkvm-homelab-ctrl-1` attachment
    rows in `docs/HARDWARE.md`; update them if either moved.
  - Seen on the way, not caused by this: the `vector` DaemonSet has been
    `ContainerCreating` on all seven nodes for about a day (not yet
    investigated).

## 2026-12-14

* **Observability: Home Assistant logs now flow to GCP** (ADR
  [005](decisions/005-observability.md); [homelab#52](https://github.com/conallob/homelab/pull/52)
  drafted it). Spent a day getting the Home Assistant tier's log path working:
  - **Project and storage:** everything lands in `observability-494609`, not
    the old `unix-logs-storage`. [infrastructure-as-code#39](https://github.com/conallob/infrastructure-as-code/pull/39)
    adds the `taku-obs-logs` bucket (EU, Nearline after 14 days, delete after
    365, write access limited to each writer's own prefix) and a
    `grafana-reader` service account.
    [#40](https://github.com/conallob/infrastructure-as-code/pull/40) lets the
    Scalr service account apply in that project and drops an expired Meadow
    Close Pub/Sub subscription (a `removed` block, so the real subscription
    is left alone).
  - **Home Assistant side:** the Vector add-on runs in `directory` mode on
    `/config/vector`. [Home-Assistant-Config#118](https://github.com/conallob/Home-Assistant-Config/pull/118)
    ships logs to GCS (`ha/woodlands/date=/hour=`) and Cloud Logging
    (`home-assistant`); metrics are staged in `metrics.yaml.disabled`.
    [#119](https://github.com/conallob/Home-Assistant-Config/pull/119) and
    [#120](https://github.com/conallob/Home-Assistant-Config/pull/120) fix
    and extend it (below). Every event carries `site`, `tier` and `log_source`
    (`remote_syslog` or `home_assistant_core`).
  - **Spike skipped, Alloy arm dropped.** `cfg/alloy-spike/` is removed (still
    in git history). Whether Vector can scrape Prometheus metrics and encode
    them as OTLP is **unproven**, and the Telemetry API needs an OAuth access
    token that Vector can't mint from a service-account key, so metrics stay
    off. The stopped Alloy add-on is the fallback.
  - **Bugs, with root causes:**
    - *Scalr 403s on the first apply.* The Scalr service account
      (`scalr-workspaces`) was read-only by design, so creating the bucket and
      service account failed. Fix: write roles on `observability-494609` only,
      applied by hand from `gcp-bootstrap/` (which is local-only).
    - *One IAM binding failed* ("Service account grafana-reader does not
      exist"): IAM bindings refer to service accounts by email string, so
      OpenTofu has no dependency edge and the binding raced the account's
      creation. Left unapplied to save a Scalr run (48 of 50 used);
      tracked in [infrastructure-as-code#41](https://github.com/conallob/infrastructure-as-code/issues/41).
    - *Vector crash-looped* after #118: a disk buffer must be at least
      268435488 bytes (256 MiB + 32) and the `cloud_logging` one was exactly
      256 MiB, so the topology failed to build on every restart. Fixed in #119.
    - *A reload aborted with `unknown field type`.* In directory mode Vector
      loads every `*.json` file directly in the directory, and a
      service-account key was briefly placed there. Keys belong in the `gcp/`
      subdirectory, which is ignored.
    - *No logs for hours despite a healthy Vector.* There was no input:
      the only sources were syslog listeners on 514 and nothing sent to them.
      #120 added the Home Assistant log file as a source (that file does not
      exist on HAOS, so it never produced anything; see 2026-12-15). Separately, Vector
      was listening on 511/udp instead of 514/udp (a config mistake); fixing
      that let the Unifi devices' syslog through.
  - **Still to do (the first two were done on 2026-12-15, below):** the `debug`-level noise from the access points is
    shipped as-is and the `console` sink echoes every event to the add-on
    log; both should be filtered. The `prometheus:` integration needs a
    `filter:` before metrics are enabled. The Cloudprober add-on was crashing
    at start on an `env_vars` parsing bug already fixed in `hassio-addons`
    (`567dd4b`) but apparently not picked up (that commit didn't bump the add-on version,
    so Home Assistant never offered an update). Not yet confirmed fixed.

* **Fix: `tuppr` stuck in `Pending` on the Talos v1.14.8 rollout.** After
  [homelab-apps#128](https://github.com/conallob/homelab-apps/pull/128)
  bumped the target to v1.14.8, the `TalosUpgrade` `cluster` sat in
  `Pending` (reason `BuildTargetImage`), retrying `lab-node-4` every minute.
  - **Root cause:** `tuppr` upgrades by swapping only the tag in
    `machine.install.image`, and refuses if that image's Image Factory
    schematic differs from the one the node runs ("does not embed the
    runtime schematic ... reinstalling would wipe extensions"). All four CM4
    workers run schematic `4d3af2e8...` (`iscsi-tools`, `util-linux-tools`,
    which Longhorn needs), but their *config* still named older ones:
    `lab-node-2..4` the extension-less `6b700850...`, and `lab-node-1`
    (built from the vault `worker.yaml`) `37656798...`. The nodes reached
    `4d3af2e8` through a one-time manual `talosctl upgrade --image` (see
    2026-12-01), which does not touch `machine.install.image`, so nothing had
    ever needed the two to agree until `tuppr` did the upgrade itself.
  - **Fix:** `cfg/talos/patch-cm4-install-image.yaml` points the
    `UnattendedInstallConfig` document's `installer.image` at the `4d3af2e8`
    installer (tag left at `v1.14.7`; `tuppr` replaces it). The first
    version of the patch (#53) targeted `machine.install.image`, which the
    nodes' Talos 1.14 configs don't use; `patch mc --dry-run` rejected it with
    "UnattendedInstallConfig config is incompatible with v1alpha1 config". Apply it
    to `lab-node-1..4` with `talosctl patch mc` (no reboot); the worker build in
    `docs/BOOTSTRAPPING.md` now includes it.
  - **Result:** after the patch, restarting `tuppr` and refreshing the
    `TalosUpgrade`, the run left `Pending` and rolled all seven nodes to
    v1.14.8, workers and control planes. The control planes' schematic-less
    `ghcr.io/conallob/installer` image was not a blocker, which was the open
    question. `lab-node-1` went first because the controller's node is
    upgraded first (the controller was rescheduled and resumed), and it
    briefly showed `NotReady,SchedulingDisabled`: that is the drain and
    reboot, not a forgotten uncordon.
  - Gotcha: `talosctl patch mc` rejects JSON6902 patches on multi-document
    configs; use a strategic-merge patch with a `machine:` key.
  - **Still to do by hand:** the install image in the vault `worker.yaml`
    base, so a rebuilt worker doesn't regress.

* **Known gap: the `lab.taku.ie/talos-version` label only changes at the end
  of a run** ([homelab#56](https://github.com/conallob/homelab/issues/56)).
  The `label-talos-version` hook is a `spec.hooks.post` hook, which `tuppr`
  runs once when the whole `TalosUpgrade` finishes, so during the rollout
  the label was stale on every already-upgraded node and then changed on all
  seven at once. `tuppr` has no per-node hook; the closest upstream request
  is [home-operations/tuppr#630](https://github.com/home-operations/tuppr/issues/630)
  (per-batch hooks), where this use case has been added. A `CronJob`
  running the same script would close the gap now; it was deliberately not
  built, to wait for upstream.

* **Argo CD is now managed from git, and the cluster's workloads got memory
  limits.** Argo CD was a hand-run `kubectl apply` of upstream's
  `install.yaml` plus `kubectl patch`es of `argocd-cm`
  ([homelab-apps#151](https://github.com/conallob/homelab-apps/pull/151), [#152](https://github.com/conallob/homelab-apps/pull/152)).
  - **Adoption (#151):** `bootstrap/argocd/` is upstream's non-HA
    `install.yaml` at v3.5.6 (the live version) with this lab's settings
    (`url`, `server.insecure`, the Google/Dex connector, the `radar` local
    account, RBAC) as patches over the same-named ConfigMaps, so nothing was
    renamed or recreated. Its Application sits in the `platform` project, with
    no `automated` policy and no prune, applied once by hand and not in a
    kustomization Argo CD syncs, so Argo CD can't prune its own Application.
    `argocd-secret` and `argocd-notifications-secret` are deleted from the
    render, and the CRDs are `Prune=false,Delete=false` (deleting a CRD
    deletes every Application). `kubectl diff` before the cutover showed only
    tracking annotations and RoleBinding subject namespaces, i.e. no hand
    edits to any Deployment.
  - **Drift found while adopting:** the README said `kustomize.buildOptions`
    and the `TalosUpgrade` health check had been applied by hand, but the live
    `argocd-cm` had neither; the first sync is what turned them on.
  - **Memory limits (#152, and
    [#150](https://github.com/conallob/homelab-apps/pull/150) for cert-manager, external-secrets and velero):**
    memory only, no CPU limits, with the request set explicitly because
    Kubernetes copies a lone limit into it. At the start 141 of 172 pods had a
    container without a memory limit. Rather than guess, Kyverno generates an
    Off-mode `VerticalPodAutoscaler` per Deployment/StatefulSet/DaemonSet
    (`recommend-*`, 56 of them), and limits are set per app from `kubectl top`
    plus those recommendations. Most workloads sit at the VPA recommender's
    250Mi floor, which says nothing; only Argo CD, Longhorn's manager,
    external-secrets' cert-controller and velero had real signal. The CM4s
    have 8GB each, so limits are generous. Not done yet: Cilium
    (cluster-critical, own PR), Longhorn (chart 1.8.1 exposes no `resources`
    for the manager/UI/CSI sidecars, and instance-manager pods are
    Longhorn-managed, so only a Kyverno mutating policy or an upstream change
    would reach them) and velero's node-agent, to revisit once backups run.
  - **Bug: legacy Kyverno policy.** The first VPA generator
    ([#148](https://github.com/conallob/homelab-apps/pull/148)) was a `kyverno.io/v1` `ClusterPolicy` and Argo CD's sync
    failed because Kyverno v1.20 (chart 3.10.0) denies creating or updating
    the legacy type, even though the CRD still has the fields. It was fixed
    in [#149](https://github.com/conallob/homelab-apps/pull/149) with a `policies.kyverno.io/v1` `GeneratingPolicy`
    (`generateExisting` and `synchronize` on, plus a CEL `matchConditions`
    excluding `esphome-device-builder`, which has its own VPA). Lesson: a CRD
    schema check does not prove the controller still executes the type.

* **Radar Cloud replaces the Cloudflare-tunnelled Radar**
  ([homelab-apps#146](https://github.com/conallob/homelab-apps/pull/146), [#147](https://github.com/conallob/homelab-apps/pull/147)). Radar's pod now dials
  Radar Cloud outbound; the token is in 1Password and synced by an
  ExternalSecret into `radar-cloud-config`. In Cloud mode the pod serves only
  health checks on its own port and application traffic uses the Cloud
  tunnel, so the old `radar.conall.dev` Cloudflare route (and the
  `/mcp-readonly` MCP endpoint behind it, which started returning 404) is
  dead; #147 removed the `TunnelBinding`, and the MCP connector must use the
  Radar Cloud MCP URL. Radar's chart default RBAC grants cluster-wide
  admin/edit, so the owner/member/viewer roles are all pinned to `view` and the
  Argo CD and Velero write integrations are off. Still open: `systemRbac`
  (cluster-wide Secret read) and `aiRbac` are left at their defaults, the
  Cloudflare Access destination in the IaC repo is to be dropped by hand, and
  the Cloud token was pasted into a chat once, so it should be rotated.
  Also noted: Radar's `tlsCertificateExpiry` audit check flags cert-manager
  certificates before cert-manager's own renewal point (the VPA webhook cert
  has a 168h duration and a 24h `renewBefore`, so it is always "expiring in
  2 days"); it is renewal-unaware, and a fix is to go upstream.

## 2026-12-12

* **Cilium and the Gateway API CRDs moved under Argo CD, in a separate
  "platform" tier** ([homelab-apps#135](https://github.com/conallob/homelab-apps/pull/135), [#136](https://github.com/conallob/homelab-apps/pull/136),
  [#137](https://github.com/conallob/homelab-apps/pull/137)). Cilium was a hand-run `helm install` from
  `cfg/talos/`; the live release's values are exactly
  `platform/cilium/values.yaml` and the chart renders a `cilium-config`
  identical to the running one.
  - **Incident:** the first version put Cilium under `apps/*`, the
    git-directory generator that turns every directory into an auto-synced,
    pruned Application the moment it merges. Its exclusion lived in a
    different Argo app (`bootstrap`), so for a window a second Cilium was
    deployed into a `cilium` namespace and the live ClusterRoleBindings were
    repointed at it. A second flaw: a per-generator template there is merged
    field by field with the top-level one, so Cilium ended up auto-synced with
    prune despite saying it wasn't.
  - **Decision:** `platform/` is opt-in (a separate `homelab-platform`
    ApplicationSet with a list generator, so nothing exists until it is
    listed), has no `automated` policy (sync by hand after reading the diff),
    uses a narrower `platform` AppProject (listed namespaces and
    cluster-scoped kinds only), and cannot be deleted by the generator
    (`applicationsSync: create-update`, `preserveResourcesOnDeletion`).
    `cilium-ca` and `hubble-server-certs` are made by `genCA` at render
    time, so their `data` is ignored in the diff and sync. The Gateway API
    CRDs (v1.6.3, standard channel plus TCPRoute and UDPRoute) are
    vendored by `platform/gateway-api/update.sh` and sync first.
  - Argo CD itself joined this tier on 2026-12-14 (above).

## 2026-12-11

* Put the Home Assistant Kubernetes integration's access under GitOps and
  narrowed what its token can change
  ([homelab-apps#132](https://github.com/conallob/homelab-apps/pull/132),
  [#133](https://github.com/conallob/homelab-apps/pull/133),
  [#134](https://github.com/conallob/homelab-apps/pull/134)). The token
  is used only by the Woodlands/Taku Home Assistant (integration 1.18.2);
  Meadow Close doesn't run the integration. The intent is quick access to
  the cluster from a phone to *tweak or tune existing workloads*, never to
  create new ones, and the rules below follow from that.
  - **Adoption (#132):** `apps/homeassistant` wraps the
    `homeassistant-kubernetes-rbac` chart (`oci://ghcr.io/tibuntu/charts`),
    adopting the `ha-k8s-rbac` Helm release that was installed by hand
    before homelab-apps existed (1.13.6, empty values). The Application is
    named after the directory, which is also its namespace and Helm
    release name, so the directory can't be renamed. The SA and token
    Secret keep their names, so the token wasn't regenerated: after the
    first sync the Secret was still 47 days old and the rule set matched
    the old release's 11 rules. The old release record was deleted
    beforehand so Helm and Argo CD didn't both own the objects.
  - **Write scope (#133):** chart 2.0.2 (needs integration 1.18.0 or
    newer) splits the grant into a cluster-wide read ClusterRole and a
    `-write` ClusterRole bound by a RoleBinding per namespace in
    `rbac.writeNamespaces`. The rule is "any non-system, non-privileged
    namespace is writable", which currently resolves to
    `esphome-device-builder`, `mcp-jetkvm` and `unifi-power-controller`.
    The namespace lists are not hand-copied into the chart values:
    `apps/homeassistant/write-scope.yaml` lists the 17 *system*
    namespaces, each with a reason, and `check-ha-write-scope.py` derives
    the 12 *privileged* ones from the Pod Security labels in the
    manifests. CI fails if `writeNamespaces` contains a system, privileged
    or undeployed namespace, or if a deployed namespace is in neither
    list, so a new app has to be classified before it can merge.
    `patch nodes` stays cluster-wide (cordon and uncordon have no
    namespace). Accepted on purpose: `mcp-jetkvm` and
    `unifi-power-controller` hold credentials of their own that the token
    can restart or scale around; `mcp-jetkvm` is being refactored anyway
    and the UniFi controller is explicitly configured.
  - **Why admission policies (#134):** RBAC can only grant, so it can't
    say "patch Deployments but not to add a Secret". Patching a workload
    in a writable namespace is also an indirect way to read a Secret in
    that namespace (mount it, or point an env var at it), and admission
    doesn't check whether the requester may read what a new pod
    references. Three native `ValidatingAdmissionPolicy` objects, each
    matched to this token's username so nothing else is affected
    (`failurePolicy: Fail`, so a broken policy blocks the token, not the
    cluster):
    `homeassistant-token-no-secrets` (the pod spec of workloads and
    CronJobs can't change at all on UPDATE, which still allows restart,
    scale and suspend, and nothing it creates may reference a Secret),
    `homeassistant-token-nodes-cordon-only` (labels, annotations and
    taints on a Node must be unchanged), and
    `homeassistant-token-no-new-jobs`. The chart grants `create` on Jobs
    for "re-run a CronJob"; the Job policy denies it, because that is
    still creating a workload and no CronJob exists in the cluster to
    justify it. If one turns up, the replacement is a Kyverno policy that
    allows a Job only if it is a copy of an opted-in CronJob's template.
    Two more CI scripts keep it that way:
    `check-ha-rbac-no-secrets.py` and `check-ha-rbac-no-creation.py`
    render the chart and fail on any rule reaching Secrets, any `create`
    other than Jobs and `pods/eviction`, any escalation verb, or any
    write to Roles or RoleBindings. The policy CEL is unit-tested with
    `cel-python` (32 cases); that is not the apiserver's CEL, which is why
    the live checks below matter.
  - **Verified live:** Argo CD synced `b56a505` and applied all three
    policies and bindings plus the three RoleBindings; every policy
    reports an empty `status.typeChecking` (the apiserver type-checked the
    CEL with no warnings); the SA's effective rules (Radar) contain
    nothing on `secrets`, and the only cluster-wide write is `patch nodes`.
    The first dry-run as the SA denied a Job create with the policy's own
    message, which proves `no-new-jobs` on a real apiserver.
  - **Bug in the dry-run script, not the policies:** the first run of
    `ha-token-dryrun.sh` failed every `patch` case with `cannot get
    resource "deployments"` (and `"nodes"`). `kubectl patch` GETs the
    object before it PATCHes, and the token deliberately has no `get` on
    Deployments or Nodes, so RBAC stopped the request before admission
    ran. The integration's Python client sends the PATCH directly and is
    unaffected. The script now mints a short-lived token for the SA
    (`kubectl create token`) and sends `dryRun=All` PATCHes with `curl`.
    Those cases (restart, scale, cordon allowed; Secret volume, image
    change, relabel, taint denied) are still to be re-run, so
    `no-secrets` and `nodes-cordon-only` are verified only up to
    type-checking.
  - **CI catch worth remembering:** `check-ha-write-scope.py` first
    counted 13 privileged namespaces against 12 live, because a comment
    in a manifest quoted the Pod Security label and matched the regex. It
    now ignores comment lines.

* **`lab-node-1` retired from the control plane and reinstalled as a worker, with a 1 TB NVMe for Longhorn
  ([conallob/homelab#47](https://github.com/conallob/homelab/pull/47), [#48](https://github.com/conallob/homelab/pull/48)).**
  The runbook in `docs/BOOTSTRAPPING.md` worked as written for the retirement: drain, `etcd forfeit-leadership` (it was the
  leader, raft term 18 to 19, now `lab-ctrl-1`), then `reset --graceful --reboot` with `--system-labels-to-wipe STATE
  --system-labels-to-wipe EPHEMERAL`. `etcd members` then listed exactly `lab-ctrl-1..3` and the node came back in maintenance mode
  on its surviving eMMC image, with no reflash. Before the reinstall the 128 GB NVMe was swapped for a 1 TB one (the 128 GB drive
  moves to a CM5 later). Three things went wrong on the reinstall, all in the volume layout:
  * **`EPHEMERAL` on a 1 TB NVMe takes the whole disk.** `patch-ephemeral-nvme.yaml` sets only `minSize`, and Talos
    provisions `EPHEMERAL` with `grow` on by default (`system_volumes.go`), so it was a single 1.0 TB partition and the
    `longhorn` `UserVolumeConfig` (minSize 100GiB) had no free space left. My first diagnosis here was backwards: I blamed the
    `longhorn` volume for taking the disk. The fix is `patch-ephemeral-nvme-capped.yaml` (`maxSize: 100GiB`) for any node whose NVMe also
    carries Longhorn, with `patch-longhorn-nvme.yaml` added second by `patch mc` once `EPHEMERAL` is ready. A partition cannot be shrunk,
    so it took a second reset. On the node: `EPHEMERAL` 107 GB on `nvme0n1p1`, `u-longhorn` 893 GB on `nvme0n1p2`.
  * **A leftover `EPHEMERAL`-labelled partition on the eMMC would have been reused.** Reading the Talos source, the `EPHEMERAL` volume
    locates its partition by label alone, on any disk (`labelVolumeMatch`); the `diskSelector` only applies when creating one, and a
    label-limited reset wipes a partition but keeps it. I did not observe this happen (the partition was gone by the time of the
    final apply), so treat it as source reading, not a measured result.
  * **Applying a build made before merging the node-file change.** The first apply used a config without `nvme: 1tb` and the Longhorn
    marker label, which left the node past maintenance mode, where `--insecure` is refused with `tls: certificate required`. Labels alone
    can be fixed with `patch mc` and no reset.
  The Longhorn volume ID is `u-longhorn`, not `longhorn`, so the `get volumestatus longhorn` check in `patch-longhorn-nvme.yaml`
  could never have matched; the comment is fixed. `lab-node-2` and `lab-node-3` were checked afterwards and are healthy, with a different layout: `EPHEMERAL` on the eMMC (29 GB)
  and `u-longhorn` on the whole 1.0 TB NVMe, both registered in Longhorn at `/var/mnt/longhorn`. So the uncapped
  patch was never applied to them, and `lab-node-1` is now the only Longhorn node with `EPHEMERAL` on the NVMe. `META` was also on the NVMe while the eMMC held the
  system disk, the duplicate-image situation from `lab-ctrl-1`; the retirement was unaffected. Still open: the vault's
  `controlplane.yaml` and `worker.yaml` need the VIP endpoint, and the talosconfig still lists `192.168.6.101`.

* **agentgateway as a Home Assistant add-on, to front the JetKVM MCP servers
  ([conallob/hassio-addons#48](https://github.com/conallob/hassio-addons/pull/48)).**
  JetKVM 0.5.12 ships a native MCP server on each device (`POST /api/mcp`,
  per-device `jk_` bearer tokens with a role), which made the custom
  [conallob/mcp-jetkvm](https://github.com/conallob/mcp-jetkvm) deployment
  redundant apart from multi-device aggregation. The replacement is one gateway
  that federates the three devices (tools prefixed `ctrl-1_...`), injects each
  device's token itself, and hides `shell`, `call_method` and `list_methods`
  (`shell` is a root shell on the device).
  - Decision, with a tradeoff: it runs on Home Assistant, not in the cluster. The
    JetKVMs are the out-of-band console for recovering the cluster, so a gateway
    that needs the cluster (and its tunnel) up would be unavailable exactly when
    it is needed. The cost is a thinner platform: HA is the more dependable home
    for MCP servers, the cluster for experimental ones.
  - Decision: agentgateway over the alternatives I looked at. A single Rust
    binary, about 54 MB resident when idle in a spike, and its config has a
    published JSON Schema that rejects unknown fields. IBM's ContextForge was
    847 MB at idle in a third-party comparison. Auth is Cloudflare Access (a
    gateway-wide `jwtAuth` policy built from the team hostname and AUD tag, as the
    Obsidian add-on does) rather than the Dex-plus-DCR plan from earlier; the
    existing Access application already has managed OAuth with dynamic client
    registration for claude.ai's callback.
  - Real bug: PR builds in `hassio-addons` never built anything. The discover
    step diffed against `github.event.before`, which is empty on `pull_request`
    events, so `git diff --name-only <sha>` compared the merge commit with the
    working tree, printed nothing and succeeded; the `||` fallback never ran and
    the build matrix was skipped. Every earlier add-on PR was unbuilt in CI. Fixed
    by diffing against the PR's base commit.
  - Real bug: with no `SESSION_KEY`, agentgateway writes a generated session key
    into the config file it was given. The add-on supplies its own persistent key,
    so the user's config is never modified.
  - Real bug: the gateway exits with `Address family not supported by protocol`
    on a network without IPv6, which is what Home Assistant's containers have.
    The add-on sets `IPV6_ENABLED=false`.
  - Trap worth remembering: a policy targeting a gateway that doesn't exist
    passes `--validate-only` and protects nothing. The add-on therefore refuses a
    config with its own top-level `gateways:` or `policies:` when the Cloudflare
    options are set.
  - Not done yet: the add-on has not run on the Home Assistant host, real
    Cloudflare Access tokens are untested (only self-signed tokens and a local
    JWKS), and `apps/mcp-jetkvm` and the `mcp-jetkvm` repo are still in place
    until the replacement works.

* Moved smee/Tinkerbell's node pin from `lab-node-1` to `lab-ctrl-2`
  ([homelab-apps#131](https://github.com/conallob/homelab-apps/pull/131)):
  smee's DHCP proxy needs a macvlan listener on the same physical L2
  segment as the CM4 lab nodes, and `lab-ctrl-2` is on the same Shack
  Switch (`apps/unifi-power-controller`'s port map) as those nodes, so it
  qualifies. Done ahead of "Retire lab-node-1 from the control plane"
  (`docs/BOOTSTRAPPING.md`) specifically to remove that runbook's PXE-down
  cost during the drain -- checked every other app for a `lab-node-1`
  `nodeSelector`/`nodeName` pin first and found none; the other
  `lab-node-1` references in this repo and homelab-apps are either data
  about the node itself (Tinkerbell `Hardware`/`Machine` objects, the PDU
  port map) or unrelated to pod scheduling (the CSR-approver's node-name
  regex, the Kubernetes API VIP migration).
  - Switched the pin itself from a literal `kubernetes.io/hostname` to a
    new `lab.taku.ie/tinkerbell-smee` hardware-flavour label (`"true"` on
    exactly one node, `"false"` everywhere else, same convention as
    `uart-console`/`kvm-hostname` -- see `docs/HARDWARE.md` "Node
    Labels"), set in each node's `cfg/talos/nodes/<node>.yaml` patch. The
    chart's `nodeSelector` now targets the label, not a hostname, so the
    next move is a label flip here, not a homelab-apps PR.

## 2026-12-10

* Confirmed Radar's MCP server (`apps/radar` in
  [homelab-apps](https://github.com/conallob/homelab-apps), see the
  2026-12-05 entry below) actually works end-to-end from a Claude Code
  session: `list_namespaces`/`get_dashboard` returned live, current
  cluster state (7 nodes, 177 pods, Helm releases, the cluster's
  Argo-synced issues list) on the first call, and the exposed tool
  catalog contains only read-style tools (`get_*`, `list_*`, `issues`,
  `diagnose`, `search`, `query_prometheus`, `top_resources`, ...) -- no
  write/apply/delete/exec tool is present anywhere, confirming
  `--mcp-read-only` does what it's supposed to. Used it to root-cause a
  PDB question (Longhorn's per-node `instance-manager-<hash>` PDBs have
  `disruptionsAllowed: 0` by construction -- 1 expected pod + minAvailable
  1 -- not a misconfiguration, but it does mean every node's drain,
  including future `tuppr` Talos upgrades, will stall on it unless
  handled via Longhorn's own Node Drain Policy or a manual cordon +
  replica migration first) without needing to relay `kubectl`/`talosctl`
  output by hand.

* Dug into the 9 Argo CD Applications reported `OutOfSync`, using Radar's
  `diagnose` tool on each `Application` resource. Two distinct root
  causes, not one:
  - **`radar` itself**: a `ComparisonError` (manifest generation failure,
    not drift) -- `apps/radar`'s `Chart.lock` is out of sync with its
    `Chart.yaml` in [homelab-apps](https://github.com/conallob/homelab-apps);
    needs `helm dependency update` re-run and the regenerated lock file
    committed.
  - **The other 8** (`cloudprober`, `esphome-device-builder`, `headlamp`,
    `lab-gateway`, `longhorn`, `mcp-jetkvm`, `tinkerbell`, `tuppr`): every
    one is stuck in a self-heal loop (`autoHealAttemptsCount` in the
    50s+) on its `HTTPRoute` resource specifically, not any other
    resource -- Argo syncs it cleanly, it drifts again immediately, forever.
    Each app's `ignoreDifferences` only covers the HTTPRoute's `/status`
    field; something (almost certainly the Gateway API controller
    defaulting/rewriting a `spec` field Argo wasn't told to ignore) is
    mutating the HTTPRoute's spec after every apply. This is systemic --
    it'll recur on any app with an `HTTPRoute`, not specific to these 8 --
    so the fix belongs in `lib/rollout` or wherever HTTPRoutes are
    templated, as an added `ignoreDifferences` entry for whichever spec
    field is actually drifting, not per-app.

* Removed `headlamp` ([homelab-apps#129](https://github.com/conallob/homelab-apps/pull/129)):
  its cluster read/manage web UI is now redundant with `apps/radar`,
  which covers the same job (a web dashboard) plus gives Claude Code
  direct, read-only MCP access that Headlamp never did. Dropping the
  `apps/headlamp` directory is enough for Argo CD to prune it on the next
  sync (apps are discovered by directory glob, not an explicit list).

## 2026-12-05

* Added two out-of-band connectivity labels to every node's hardware-flavour
  set in `cfg/talos/nodes/<node>.yaml`: `lab.taku.ie/uart-console` (`true`/
  `false`) and `lab.taku.ie/kvm-hostname` (a JetKVM device name, or `none`).
  Both follow the existing `nvme: none` convention -- always set, rather than
  omitted when absent, so `kubectl get nodes -l lab.taku.ie/kvm-hostname!=none`
  works the same way `-l lab.taku.ie/nvme!=none` already does.
  `uart-console` is `false` on every node for now: the planned 8-port UART
  console server (`docs/SOFTWARE.md` "Console Server") isn't built yet.
  `kvm-hostname` mirrors the existing JetKVM device table in
  `docs/HARDWARE.md` ("IP KVM (JetKVM)") -- `jetkvm-homelab-ctrl-1/2/3` for
  `lab-node-1`/`lab-ctrl-2`/`lab-ctrl-3`, `none` everywhere else.

## 2026-12-04

* **Cloudprober now shows which control plane holds the API VIP
  ([conallob/homelab-apps#118](https://github.com/conallob/homelab-apps/pull/118)).**
  This replaces the ad-hoc `openssl s_client` loop used in the 2026-12-03 failover
  test. Cloudprober's HTTP probe does TLS itself, so the `openssl` binary isn't
  needed (the cloudprober image doesn't ship it anyway). There is one probe per
  control plane, every 10s, each doing `GET https://192.168.6.6:6443/livez` with
  `tls_config.server_name` set to that node's name and the CA from the
  `kube-root-ca.crt` ConfigMap (mounted at `/etc/k8s-ca`). Each apiserver's
  certificate names only its own node (`DNS:lab-ctrl-N`), so only the VIP holder
  passes verification for its name. Each probe carries a `holder` label.
  `count(rate(success{probe=~"k8s_api_vip_holder_.*"}[1m]) > 0) == 1`
  is true while exactly one control plane holds the VIP; 0 means the VIP is
  unheld and more than 1 means a split. The probes are
  generated from a `$cpNodes` list in `cloudprober.cfg`, so adding or removing a
  control plane is a one-line change there. Tested by building cloudprober
  v0.14.7 from source and running `--configtest` and `--dumpconfig`.

## 2026-12-03

* **VIP failover test: rebooting the holder moved `192.168.6.6` to another
  control plane with no failed probe.** `lab-ctrl-2` held the VIP (confirmed with
  `talosctl get addresses`), so it was cordoned, drained and rebooted through
  `lab-ctrl-3`'s endpoint, with a probe running from a Mac (a `curl` of
  `https://192.168.6.6:6443/livez` every 2 seconds, plus the apiserver certificate,
  which names the serving node as `DNS:lab-ctrl-N`). The drain evicted 23 pods
  cleanly and nothing blocked on a Longhorn disruption budget. The VIP moved from
  `lab-ctrl-2` to `lab-ctrl-3` between 21:00:51 and 21:00:53, as the node began
  shutting down and before it became unavailable, and **no probe failed**, so any
  outage was under about 2 seconds. After the reboot all four etcd members were
  present, nothing was a learner, exactly one node held the VIP (`lab-ctrl-3`, no
  failback) and `lab-ctrl-2` was `Ready` again. `kubectl` through
  `k8s.lab.taku.ie` worked while the cluster drained. After the uncordon and one
  stale pod deleted (below), `kubectl get pods -A` showed nothing outside
  `Running` or `Succeeded`.
  - **What it did not test:** a hard power loss, where the holder gets no chance to
    hand the VIP over; that is where a real failover time would show. Each probe
    opens a new connection, so a long-lived watch through the VIP would have had to
    reconnect. The Headlamp and Argo CD logins after this reboot were not checked
    (they were fine after the earlier rollout). Whether any Longhorn volume was
    attached to `lab-ctrl-2` was not recorded, though the drain did not block.
  - **Things this turned up:** the Mac that ran the probe is not on the lab's
    layer-2 segment, so `arp` showed no entry for the VIP and could not identify
    the holder, which is why the probe reads the certificate instead.
    `lab-ctrl-2` carried a large share of the cluster (the ARC controller and its
    three runner listeners, both `onepassword-connect` replicas, Longhorn's
    manager, instance-manager and CSI sidecars, cert-manager, the Cloudflare tunnel,
    the Tinkerbell oauth2-proxy, the Headlamp Tailscale proxy, `mcp-jetkvm`, VPA),
    so a bare reboot would have dropped all of it for minutes; drain first. A stale
    `Error` VPA updater pod on `lab-node-4` was deleted (two other replicas were
    running). `lab-node-4` had restarted about three hours earlier: its kernel log
    starts at 18:05:20 UTC on 2026-12-03 with a clean cold boot, no panic or
    watchdog message, and the command line `BOOT_IMAGE=/B/vmlinuz`, the B slot of
    Talos's A/B boot entries, which fits an upgrade-triggered reboot (the cluster
    runs `tuppr`). That reading is not confirmed, and `dmesg` cannot say why the
    previous boot ended.

* **ESPHome remote-build servers are now reachable on port 6055 through the
  `lab` Gateway.** `esphome-builder-ha-N.lab.taku.ie` didn't work as a build
  server from Home Assistant. Root cause: ESPHome's pairing UI dials the hostname
  on port 6055, but the shared Gateway only had listeners on 80 and 443, so
  nothing answered on `192.168.7.1:6055` and the HTTPRoute was never consulted
  (an HTTPRoute can't change the client-facing port; only a Gateway listener can).
  The peer-link is a WebSocket, so it stays an HTTPRoute rather than a TCPRoute.
  Fix in [conallob/homelab-apps](https://github.com/conallob/homelab-apps): a
  plain-HTTP `esphome-peer-link` listener on 6055 in `apps/lab-gateway`, with the
  builder routes attached to it instead of `https`. Plain HTTP because the
  stream is Noise-encrypted at the application layer. Untested end to end: the
  builders are scaled to 0 and the pairing needs HA.

* **The Kubernetes API VIP `192.168.6.6` is live, and the cluster endpoint now
  points at it on every node except `lab-node-1`.** Rolled out after the plan in
  [decisions/004](decisions/004-kubernetes-api-vip.md): explicit DNS records
  first (`k8s.lab.taku.ie` an A record, `api.lab.taku.ie` an alias of it, both
  resolving to the VIP), then the VIP and certificate names
  (`patch-apiserver-vip.yaml`) on `lab-ctrl-2`, `lab-ctrl-3` and `lab-ctrl-1`,
  then the endpoint (`patch-cluster-endpoint.yaml`) on the three CM5 control
  planes and the three workers. `lab-node-1` was left alone: it is being retired.
  Checked: every interface is `end0` (MACs matching `docs/HARDWARE.md`); each
  dry-run diff was exactly the intended lines; each CM5's certificate carries
  `api.lab.taku.ie`, `k8s.lab.taku.ie` and `192.168.6.6`; exactly one node holds the
  VIP at a time (`lab-ctrl-2`) and `livez` through it answers `ok`; every node's
  endpoint was read back (six on the VIP, `lab-node-1` on `192.168.6.101`); all
  seven nodes stayed `Ready` throughout; Headlamp and the Argo CD login both still
  work afterwards, which is what broke after the last control-plane API change.
  - **Two claims in the plan were wrong, and were found by watching.** I had
    written that the certificate change restarts the apiserver and the endpoint
    change does not. It was the other way round: the new certificate names were
    loaded live (on `lab-ctrl-1` with the pod 102 minutes old), while changing the
    endpoint recreated the kube-apiserver, kube-controller-manager and
    kube-scheduler pods on each control plane and nothing on the workers.
    Separately, a few apiserver pods were recreated minutes after a patch for a
    reason that was not found. `BOOTSTRAPPING.md` and the decision record are
    corrected. Also: macOS `openssl` is LibreSSL with no `-ext`, so the SAN check
    uses `-text`; and `Apply was skipped: no changes detected` meant `lab-ctrl-1`
    already had the endpoint, which its recreated pods had suggested.
  - **Not done yet:** the vault's `controlplane.yaml` and `worker.yaml` still carry
    the old endpoint, so a node that joins or reinstalls today would try
    `192.168.6.101`; that has to be updated before `lab-node-1` is reset, and the
    kubeconfig refresh is not recorded as done. The VIP is failover, not load
    balancing, so it does not change the apiserver skew from 2026-11-30. A VIP
    failover was not tested.

* **Decision: the Kubernetes API gets a Talos-managed VIP, `192.168.6.6`, with
  the names `api.lab.taku.ie` and `k8s.lab.taku.ie`. Prepared and validated,
  not applied.** This is the endpoint change that retiring `lab-node-1` from the
  control plane depends on; the reasoning and the alternatives are in
  [decisions/004](decisions/004-kubernetes-api-vip.md). Two patches
  (`cfg/talos/patch-apiserver-vip.yaml` for the VIP and the certificate names,
  control planes only; `cfg/talos/patch-cluster-endpoint.yaml` for the endpoint)
  and a rollout runbook in `BOOTSTRAPPING.md`. Validated with a v1.14.7
  `talosctl`: both on a generated control-plane base, the endpoint patch also on
  a worker base, and the VIP patch is correctly refused on a worker. Not checked:
  against the vault's real `controlplane.yaml` and `worker.yaml`, the live
  apiserver restart, or `lab-node-1`'s interface name (assumed `end0`). The
  endpoint is the IP, not a name, so the cluster does not depend on DNS to find
  its API server. An L2 VIP is failover, not load balancing: clients using it all
  reach one control plane's apiserver, so this does not fix the apiserver skew
  from 2026-11-30. DNS needs explicit A records because `*.lab.taku.ie` is a
  DNS-only Cloudflare wildcard to the Gateway (`192.168.7.1`). `CLAUDE.md` now
  lists `192.168.6.6` as planned; the old `192.168.6.250` row is gone.

* **A block for Talos-managed VIPs, and a smaller DHCP pool.** Retiring
  `lab-node-1` from the control plane needs a Kubernetes API endpoint that is not
  `lab-node-1` itself (still `https://192.168.6.101:6443`), so a VIP is needed
  that Talos, not Cilium, manages. Decision: put it in `192.168.6.2–192.168.6.99`,
  not in Cilium's `192.168.7.0/24`. Both are on-link in the `/23`, so reachability
  is not the reason; the reasons are that Cilium's pool allocates the lowest free
  address, so a Talos VIP inside it could be handed to a Service, and that the API
  endpoint must keep working when Cilium does not (Talos's `Layer2VIPConfig` is
  elected through etcd and announced by Talos). The old `192.168.6.250` sat inside
  the DHCP range. The Unifi DHCP pool was changed from `192.168.6.10–.254` to
  `192.168.6.100–192.168.6.230`, which also frees `.231–.254`; `CLAUDE.md` now
  states the range and the convention (workers `.101+`, control planes `.201+`,
  VIPs assigned by hand), and `docs/decisions/002-cilium-l2-vips.md` has a dated
  update. The lease time is 86400 seconds, so a client that already held an
  address in `.10–.99` keeps it for up to a day; that was not checked. No VIP is
  allocated yet, and the repo's `cfg/dnsmasq.conf` still has its own old
  `dhcp-range=192.168.6.10,192.168.6.128` (whether that file is what is running,
  or the proxy-mode dnsmasq in `docs/SOFTWARE.md`, was not checked).

* **Three "dead" 1 TB NVMe drives were fine: the adapter was the problem.** None
  of the three appeared when connected to the Mac through a bare M.2-to-USB-C
  adapter board, and the first conclusion was RMAs. The bare board held the
  (Crucial P3 Plus) drive propped at an angle with no screw, hung unsupported off
  the port, had no heatsink, and its LED came on after a reseat and then went
  off. A different, enclosed adapter showed all three drives, each with the right
  capacity, and an 8 GB read test (`dd ... bs=16m count=500`) passed on each with
  no errors, at about 40 MB/s, which is USB 2.0 speed and means the cable or port
  limits it, not the drives. One carried a Talos image layout with 998 GB free (it
  had been flashed and never installed, so it held no data); the other two were
  already blank. The imaged one was zeroed at both ends, so all three are blank
  1 TB drives ready as Longhorn data disks (subject to the CM5 `grub>` caveat
  above for any CM5 on the current image). Whether the three were distinct
  drives was not confirmed from their serial numbers.
  - **A wrong inference worth recording:** an empty `system_profiler
    SPUSBDataType` was read as "the Mac does not see the adapter". On current
    macOS that data type is the deprecated one (`SPUSBHostDataType` is the one that
    lists USB devices), so the empty output meant nothing. The conclusion that the
    first adapter was at fault still held, because a different adapter fixed it,
    not because of that output.
  - **The 128 GB drive from `lab-ctrl-3`** also did not appear in the good
    enclosure, with its seating at the 2242 size unverified and the control test
    (a known-good drive of the same model) not run. The drive is covered by a
    Waveshare RMA that was already submitted and accepted, with the replacement
    arriving in a recent Waveshare order, so it was not investigated further. The
    earlier note that its bootloader `PCIe timeout` could be the slot or the drive
    is unresolved, not disproved.
  - **Moving a node onto a replacement NVMe:** Phase 2 in `BOOTSTRAPPING.md` is
    now the procedure used on `lab-ctrl-1` (image on the NVMe first, then a
    whole-disk reset), and `docs/HARDWARE.md` records which nodes have no NVMe
    fitted. `lab-ctrl-1` was added to its labels table, where it was missing.

* **`lab-ctrl-1` is the fourth control plane, with the NVMe as its system disk
  and etcd store.** Joined at `192.168.6.201`, hostname `lab-ctrl-1` in etcd and
  Kubernetes, `Ready` with its Cilium, controller-manager and scheduler pods
  running, and an etcd member that is not a learner with its applied index equal
  to the index. Its `kube-apiserver` pod was `0/1` at 13 seconds (the new nodes
  all start that way); its final readiness was not recorded. The path to it was
  not straight, and the middle of it is the useful part.
  - **The board was not booted the way it was described.** It came up in Talos
    maintenance mode with the image on both its eMMC and its NVMe, so
    `talosctl get systemdisk --insecure` said `mmcblk0` and
    `discoveredvolumes` showed two sets of `EFI`, `BIOS`, `BOOT` and `META`: the
    duplicate-image trap from `lab-ctrl-2`. `talosctl get links` also confirmed
    the MAC `88:a2:9e:51:a3:0a` for `end0`, which `docs/HARDWARE.md` had only by
    elimination (updated).
  - **Real bug: it joined on the eMMC even though the config named the NVMe.**
    The config was applied before the eMMC was cleared, and
    `patch-cm5-controlplane-nvme-unattended.yaml`'s `/dev/nvme0n1` selector did
    nothing, because the `UnattendedInstallConfig` disk is only used by a real
    install. A flashed disk already has META, so Talos runs from whichever disk
    it discovered first. Result: `STATE` on `mmcblk0p5` and `EPHEMERAL` (60 GB,
    so etcd) on `mmcblk0p6`, with the NVMe's copy of the image untouched.
  - **Fix, entirely over the API, with no `rpiboot` and no reflash:**
    `talosctl reset --graceful --wipe-mode system-disk --reboot`. The Talos
    source confirms what `system-disk` does (`ResetSystemDisk` wipes the whole
    device with `partition.WipeWithSignatures`, partition table included), so
    the eMMC became blank, the node left etcd cleanly (back to three members) and
    rebooted onto the NVMe. That is safe only because the NVMe held an identical
    image (its `BOOT` showed as `xfs`); with no second copy it would have meant a
    reflash. Not the same as `--system-labels-to-wipe`, which keeps the image and
    was used earlier for `lab-ctrl-3`'s wrong-hostname join.
  - **It did not stop at `grub>`**, which was the risk with a blank eMMC next to
    an image on the NVMe on a build without the UUID patch. That is one more
    observation that the NVMe is numbered ahead of the eMMC (the first was
    `lab-ctrl-2`'s original `grub>`), not a proof.
  - **A stale cordoned Node object** from the graceful drain
    (`NotReady,SchedulingDisabled`) would have come back cordoned, so it was
    deleted before the second apply. The same config then put `STATE` on
    `nvme0n1p5` and `EPHEMERAL` (126 GB) on `nvme0n1p6`, with four voting etcd
    members.
  - **Decision: four members is a stepping stone, not the plan.** `lab-node-1`
    (the overloaded 8 GB CM4) is to be retired from the control plane and
    reinstalled as a worker, leaving three CM5 control planes. It is not done.
    Retiring it first would have left two etcd members, so `lab-ctrl-1` had to
    join first. The blocker is the cluster endpoint, still
    `https://192.168.6.101:6443`, which is `lab-node-1` itself: a kubeconfig,
    talosconfig or `worker.yaml` pointing at it breaks when it stops being a
    control plane, and reinstalling it as a worker with that endpoint would be
    circular. The fix is a VIP with the certificate SANs it needs, on all three
    CM5s; not started.
  - **Leftovers, unrelated to the join:** four `Error` pods about 37 hours old
    (kube-state-metrics, Longhorn's csi-provisioner, reloader and the VPA
    recommender), all on `lab-node-4`, so that worker was shut down or rebooted
    then. The likely cause, from memory and not verified: `lab-node-4` was taken
    down while its NVMe was being worked on. Each pod had running replacements
    and the stale ones were deleted.

## 2026-12-01

* **Real bug:** the first `apps/cloudflare-operator` sync sat in
  `ComparisonError` ("error reading helm chart from .../apps/cloudflare-operator/Chart.yaml:
  no such file or directory"), and kept coming back after deleting the
  Application and restarting the ApplicationSet controller. Root cause, from
  `kubectl diff` against the live object: the `homelab-apps` ApplicationSet
  is applied by hand from `bootstrap/` and had drifted behind `main`
  (generation 3, also missing earlier `ignoreDifferences` rules), so it had
  no exclusion or Kustomize generator for the new directory. The generic
  `apps/*` template gave the Application a `helm:` block on every source,
  which makes Argo CD treat it as Helm regardless of the
  `kustomization.yaml`. Fix: [conallob/homelab-apps#115](https://github.com/conallob/homelab-apps/pull/115)
  adds a `bootstrap` Application that syncs the AppProject and ApplicationSet
  from `main` (self-heal on, prune off, `default` project, not listing
  itself), applied once by hand. Decision: no pruning, because deleting the
  ApplicationSet would cascade to every generated Application.

* **Public exposure via Cloudflare Tunnel.** Added
  [conallob/homelab-apps#114](https://github.com/conallob/homelab-apps/pull/114):
  `apps/cloudflare-operator` runs
  [adyanth/cloudflare-operator](https://github.com/adyanth/cloudflare-operator)
  v0.14.0 and a `homelab` `ClusterTunnel` for `taku.ie`, so a chosen few
  Services (first candidate: radar's MCP endpoint, for Claude) can be reached
  from the internet without a port forward. Decision: use per-Service
  `TunnelBinding`s that route straight to the Service, **not** a second
  Gateway/HTTPRoute path. The tradeoff is losing Gateway-level controls
  (`allowedRoutes` label gating, HTTPRoute path matches, `request: 0s`
  timeouts); in exchange the internet-facing path is one object per exposed
  Service and easy to audit (`kubectl get tunnelbindings -A`), and the LAN
  `*.lab.taku.ie` Gateway stays untouched. Each exposed service must still
  authenticate itself. No Service is bound yet.

* **Real bug:** Longhorn's `longhorn-manager` pods crashlooped on every
  CM4 `lab-node-<N>` immediately after
  [decisions/003-longhorn-csi.md](decisions/003-longhorn-csi.md) synced --
  `failed to check environment, please make sure you have iscsiadm/
  open-iscsi installed on the host ... nsenter: failed to execute
  iscsiadm: No such file or directory`. Root cause, traced to the actual
  schematic content (not guessed): the CM4 schematic in use
  (`6b700850e8...`, see 2026-09-19 below) carries no Talos system
  extensions at all -- `iscsi-tools` (what the crash names) and
  `util-linux-tools` (Longhorn's other commonly-needed one) were never
  on these nodes' images. Generated a new schematic
  (`4d3af2e8595753f0e4df3ee2c49a61f47188781fb21df7d02da09d79631f11f1`)
  carrying the same overlay/console args plus both extensions; each of
  the 6 CM4 nodes needs `talosctl upgrade --image
  factory.talos.dev/installer/4d3af2e8...:v1.14.7` to pick it up --
  this is a one-time manual step, `cfg/talos/nodes/<node>.yaml`'s
  per-node patches don't carry installer-image references.

* Added Longhorn as the cluster's CSI -- see
  [decisions/003-longhorn-csi.md](decisions/003-longhorn-csi.md) for why,
  and the node-selection-by-label approach. `cfg/talos/patch-longhorn-nvme.yaml`
  (new) dedicates each storage node's NVMe free space (after `EPHEMERAL`)
  to Longhorn, auto-mounted at `/var/mnt/longhorn`; `lab-node-2` and
  `lab-node-3` (the two nodes with a real 1TB NVMe) get the matching
  `node.longhorn.io/create-default-disk` label. `apps/longhorn` in
  [homelab-apps](https://github.com/conallob/homelab-apps) is a separate PR
  there.

* Installed [Skyhook Radar](https://github.com/skyhook-io/radar) as
  `apps/radar` in [homelab-apps](https://github.com/conallob/homelab-apps)
  ([homelab-apps#106](https://github.com/conallob/homelab-apps/pull/106),
  [#107](https://github.com/conallob/homelab-apps/pull/107),
  [#110](https://github.com/conallob/homelab-apps/pull/110)) -- a read-only
  Kubernetes MCP server + web UI, so Claude can inspect the cluster
  directly instead of relaying every `kubectl`/`argocd` command through a
  person. Deliberately read-only on three independent layers: the chart's
  default ClusterRole is `get/list/watch` only, `--mcp-read-only` drops
  write tools from the MCP catalog entirely, and the signed-in OIDC
  identity (reusing the shared "Homelab SSO" Google client, see below) is
  bound to a dedicated read-only ClusterRole, never cluster-admin. Also
  wired up Radar's own Argo CD API integration (a dedicated, read-only
  `radar` local Argo CD account) for sync status/history in its GitOps
  views. Served at `https://radar.lab.taku.ie` (renamed from
  `radar-mcp.lab.taku.ie` after the first pass).

* **Real bug:** after enabling Google OIDC on Radar, its own web UI showed
  most CRDs (Argo, Cilium, cert-manager, Longhorn, ...) correctly but
  `tuppr.home-operations.com`'s `KubernetesUpgrade`/`TalosUpgrade`
  (`apps/tuppr`) as "no access" -- even though Radar's ServiceAccount
  itself could already read them (`kubectl auth can-i list
  applications.argoproj.io --as=system:serviceaccount:radar:radar` => yes).
  Root cause: Radar gates every cluster-scoped kind and CRD a *second*
  time, per-kind, against the *signed-in user's own* RBAC, separately from
  its ServiceAccount's -- and the built-in `view` ClusterRole we'd bound
  that identity to only covers CRDs whose own chart opts into
  view/edit/admin aggregation itself, which most popular projects do
  (Argo, Cilium, cert-manager, Longhorn) but narrower ones like tuppr
  don't. Fixed by replacing that `view` binding with a dedicated wildcard
  `get/list/watch` ClusterRole for the same identity
  ([homelab-apps#108](https://github.com/conallob/homelab-apps/pull/108))
  -- still strictly read-only, just not chasing every CRD group by name.
  That fix's first attempt failed sync outright with `roleRef: ... field
  is immutable`: a `ClusterRoleBinding`'s `roleRef` can't be repointed at a
  different `ClusterRole` in place, so the binding had to be renamed
  rather than edited
  ([homelab-apps#109](https://github.com/conallob/homelab-apps/pull/109)).

* Exposed Longhorn's UI at `https://longhorn.lab.taku.ie`
  ([homelab-apps#112](https://github.com/conallob/homelab-apps/pull/112))
  -- it had no `HTTPRoute` at all before this, only reachable via
  `kubectl port-forward`. Fronted by `oauth2-proxy` rather than exposed
  directly, same pattern as Tinkerbell: the dashboard has no auth of its
  own and can delete/detach volumes, and its `longhorn-frontend` Service
  is a plain ClusterIP with no network restriction, so a
  `CiliumNetworkPolicy` now restricts it to only `oauth2-proxy`.


## 2026-11-30

* `lab-ctrl-2` was recorded as Shack Switch port 10 -- actually port 7.
  Fixed here (`docs/HARDWARE.md`) and in
  [homelab-apps](https://github.com/conallob/homelab-apps)'s
  `apps/unifi-power-controller/values.yaml` (`nodes.lab-ctrl-2.port`).

* **After the `lab-node-1` reboot, two things stayed broken for about eleven
  hours: Headlamp sign-in and Argo CD login. Both are fixed.** Neither showed
  up in any of the checks made at the time (nodes `Ready`, etcd in sync, load
  moved), and both only appeared when someone tried to sign in.
  - **Headlamp (fixed).** The two new control planes had no Google `jwt` issuer
    in their `KubeAuthenticationConfig` (see the entry below), so their
    apiservers answered Headlamp's ID tokens with 401. Confirmed before changing
    anything: `accounts.google.com` appeared in `lab-node-1`'s live config and in
    neither new node's. `talosctl patch mc --patch
    @cfg/talos/patch-apiserver-oidc.yaml` was applied to `lab-ctrl-3`, then
    `lab-ctrl-2`; the dry-run diff for each was only `jwt: []` becoming the Google
    issuer block. The first attempt failed on a v1.11.0 `talosctl` (Linux arm64)
    with `"KubeAuthenticationConfig" "v1alpha1": not registered`: that client
    predates the document kind, which the v1.14.7 nodes know. The retry
    succeeded; the client version used is not recorded. Afterwards both
    `kube-apiserver` pods were `1/1 Running` with no probe failures, the apiserver
    logged `OIDC: No x509 certificates provided, will use host's root CA set` (its
    JWT authenticator initialising), and Headlamp sign-in worked.
  - **Argo CD (fixed): the UI loaded but login returned 502.** `argocd-server`
    was healthy: Running, backed by endpoints, `/` and `/healthz` both 200 through
    the Gateway, and Headlamp on the same Gateway was fine. Its log repeated
    `http: proxy error: dial tcp 10.99.97.80:5556: connect: connection refused`,
    the proxy from `/api/dex` to Dex. Root cause: the Dex pod on `lab-ctrl-3`
    started at 02:02:28 and at 02:02:59 failed to open its Google connector
    (`lookup accounts.google.com: i/o timeout`), logged `failed to open all
    connectors (1/1)` and never listened on 5556, while the pod stayed `1/1
    Running` with 0 restarts and stayed in the Service's endpoints, so nothing
    restarted it. That pod only existed on `lab-ctrl-3` because the Dex pod on
    `lab-node-1` was terminated when the node shut down (it was left in `Error`),
    and its replacement started during the reboot window. Fixed with `kubectl -n
    argocd rollout restart deploy/argocd-dex-server`: the new pod listened on
    5556, 5557 and 5558 with no connector error, and login worked.
  - **A wrong hypothesis, and one still open.** The first guess was a
    single-replica CoreDNS on the rebooting node. CoreDNS had two replicas (on
    `lab-ctrl-2` and `lab-node-2`), and a pod pinned to `lab-ctrl-3` resolved
    `accounts.google.com` fine afterwards, so DNS was not the lasting cause. Why
    that one lookup timed out at 02:02 is **not known**. Whether the Dex container
    has a readiness or liveness probe was **not confirmed** (the check was run but
    its output was not recorded); if it has none, that is why a dead Dex stayed
    `Ready`, and a probe on Dex's health endpoint would have made the failure
    visible. Argo CD is installed by hand, not from this repo, so that would be a
    manual patch on its Deployment.
  - **Other leftovers from the reboot.** Kubernetes marked the pods on
    `lab-node-1` as terminated when it shut down, which left five stale pods in
    `Error` (the old Dex, both `onepassword-connect` replicas, a VPA admission
    controller). Replacements were already running for all of them (including
    two healthy `onepassword-connect` pods, so secrets could still refresh) and
    the stale ones were deleted. Both `onepassword-connect` replacements are on
    `lab-ctrl-2`, so one node loss would take them both: no spreading
    constraint, not changed.
  - **Process lesson.** Rebooting a control plane to rebalance clients is not
    finished when the node is `Ready` and etcd is in sync. After it, check
    `kubectl get pods -A` for `Error` pods and pods that started during the
    window, and sign in to the things that depend on the control plane (Headlamp,
    Argo CD). The checks I suggested then covered nodes, etcd and load but not
    these, which is why both problems waited for a user to hit them.

* **`lab-ctrl-2` joined as the third control plane, and the control-plane load
  moved off `lab-node-1`.** `lab-ctrl-2` took the same path as `lab-ctrl-3`
  (eMMC system disk, explicit `hostname: lab-ctrl-2`, same patch set,
  `nodes/lab-ctrl-2.yaml`), after its NVMe was physically removed: with the image
  on both its eMMC and its NVMe the labels and UUIDs were duplicated, and with a
  blank NVMe fitted the current image's GRUB stops at `grub>` (see above). It
  joined as `lab-ctrl-2` in etcd and Kubernetes, `Ready`, system disk `mmcblk0`,
  a 53 MB database with its raft applied index equal to the index. etcd now has
  three voting members, so one can be lost or rebooted at a time.
  - **The load, measured rather than assumed.** `lab-node-1` (the CM4) sat at
    1661m CPU (42%) and 3.6 GiB (50%) while the CM5s idled at 4-5%. The cause was
    not workloads, which are tens of millicores each: `kube-apiserver-lab-node-1`
    alone was 418m and 1.67 GiB while the new apiservers were 25-38m. Cordoning
    `lab-node-1` therefore did nothing useful, and it would have stopped the
    pods pinned there by `nodeSelector` (smee) from rescheduling; it was
    uncordoned.
  - **Moving the etcd leader (`talosctl etcd forfeit-leadership`) did not help**
    (the apiserver went up to 595m, `lab-node-1` to 1803m). Root cause: an
    apiserver only gets new connections, and kubelets, Cilium, Argo CD, Kyverno
    and the rest already held long-lived watches open against `lab-node-1`'s, so
    adding two more apiservers moved nothing by itself.
  - **What did work: rebooting `lab-node-1`**, once etcd had three healthy
    members and it was not the leader, so its clients reconnected across all
    three. Its apiserver went from 595m to about 90-150m, the other two took
    95-220m each, and the node fell to 1107m CPU (28%) and 2.3 GiB (31%).
    Transient cost: the Cilium agent on it was replaced (a fresh pod name) and ran
    at 1.4-1.7 cores for about five minutes while it reloaded its eBPF state
    before settling at about 120m. Probable cause, not confirmed: the pod was
    marked terminated at node shutdown and the DaemonSet recreated it. The
    reboot also took the pinned pods (Tinkerbell, the cloudprober pair,
    onepassword-connect, Argo CD dex, velero) down for its duration.
  - **What this does not fix.** Anything using `https://192.168.6.101:6443`
    (the cluster endpoint, in kubeconfigs and talosconfig) still goes to
    `lab-node-1` alone, and the next restart of any apiserver will skew the
    spread again in the other direction. A client-facing endpoint that balances
    all three control planes, with the certificate SANs it needs, is the real fix
    and is not done.
  - **Real bug, found after the rebalance: Headlamp sign-in broke.** Both new
    control planes were joined without `patch-apiserver-oidc.yaml`, so their
    apiservers had no Google `jwt` issuer and answered Headlamp's ID tokens with
    401. It stayed hidden while all API traffic went to `lab-node-1`; it surfaced
    once the reboot spread clients across all three apiservers. The root cause of
    the miss: the join was planned from a grep of `lab-node-1`'s live config for
    `oidc`, which never matches (the setting is a `KubeAuthenticationConfig`
    document with an `accounts.google.com` issuer), and "no match" was read as
    "not applied". The patch header says control-plane nodes only, so it belonged
    in the join all along. Fixed the same day (next entry; BOOTSTRAPPING.md now
    includes the patch). Lesson, again: absence in a grep of a guessed string is
    not evidence; check for the thing itself.
  - **Open:** both CM5s register `lab.taku.ie/nvme: 128gb` with no NVMe fitted,
    which a selector on that label would trust.

* **`lab-ctrl-3` is the second control plane**, running from its eMMC
  (`mmcblk0`, no NVMe fitted), at `192.168.6.203`: `Ready`, with its
  `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` and Cilium pods
  running and an etcd member named `lab-ctrl-3`. It took two attempts, and the
  first one is the useful part:
  - **Real bug: it joined as `talos-7u3-jpy`.** The vault's `controlplane.yaml`
    has `HostnameConfig` `auto: stable`, while `lab-node-1` sets
    `auto: 'off'` with its name explicitly. Applying the base without a hostname
    patch gave the node a generated name, and etcd names its member from the
    hostname, so the member and the Kubernetes node were both `talos-7u3-jpy`.
    Nothing in the repo set a name, and the first check of `lab-node-1`'s config
    grepped for `vip` and `cni` but not for its hostname, which is how the draft
    missed it. Fixed by putting `hostname:` in each node's patch
    (`cfg/talos/nodes/lab-ctrl-2.yaml`, `lab-ctrl-3.yaml`), not by renaming
    afterwards, which would leave the etcd member with the old name.
  - **How it was undone:** `talosctl reset --graceful --reboot
    --system-labels-to-wipe STATE --system-labels-to-wipe EPHEMERAL`. The label
    flags matter: the default `--wipe-mode all` wipes the whole eMMC, including
    the Talos image, which would have needed a reflash. The graceful reset made
    the node leave etcd (back to one member), then `kubectl delete node
    talos-7u3-jpy` removed the stale Node object. `EFI`, `BIOS`, `BOOT` and
    `META` survived, so the same image booted to maintenance mode and the
    corrected config went on cleanly.
  - **Three other things the real vault base differed on**, all of which a
    generated test base had hidden: its install section is
    `UnattendedInstallConfig`, so `patch-cm5-controlplane-unattended.yaml`
    applies; it lacks `lab-node-1`'s cluster patches (Cilium, kubelet TLS
    bootstrap, Talos API access); and `patch-controlplane-scheduling.yaml` fails
    on it (see the entries below). The lesson is the one from the MAC bug:
    validate against the real inputs, not a regenerated stand-in.
  - **While it was the second member**, etcd had two voting members and needed
    both for quorum, so neither node could be rebooted. That ended when
    `lab-ctrl-2` joined (above). `lab-ctrl-3` still carries
    `lab.taku.ie/nvme: 128gb` with no NVMe fitted.
  - **Checked after the join:** `talosctl get systemdisk` reports `mmcblk0`, as
    intended for phase 1. `etcd status` on the new member shows a 53 MB database
    (23 MB in use), not a learner, with its raft applied index (29020670) equal
    to the index and `lab-node-1` as leader, so it is fully caught up. That is a
    snapshot taken within minutes of joining; etcd latency on the eMMC is still
    unmeasured, and is the number to watch for the stopgap.

* **`lab-ctrl-2` stopped at a bare `grub>` prompt after being reflashed, because
  the image's GRUB only looks for its config on `hd0`.** Root cause, from the
  v1.14.7 image itself rather than guessed:
  - `EFI/BOOT/BOOTAA64.EFI` in the `metal-arm64.raw` image is built with the
    prefix `(hd0,gpt3)/grub` (`grubPrefix` in Talos'
    `bootloader/grub/install.go`, used by `generateGrubImage` in image mode), so
    GRUB reads `grub.cfg` from the third partition of whichever disk the
    firmware numbers first. The image's `BOOT` partition is intact (XFS, label
    `BOOT`, `grub/grub.cfg` with the `A - Talos v1.14.7` entry), and the GRUB
    binary has XFS support, so the image is not at fault.
  - It worked while the NVMe was invisible, because the eMMC was then the only
    disk and so `hd0`. v1.14.7 adds `dtparam=pciex1`
    ([talos-builder#9](https://github.com/conallob/talos-builder/pull/9)), which
    makes the NVMe visible to U-Boot too, and with an NVMe fitted it is numbered
    before the eMMC. GRUB then looks at the NVMe's `gpt3` and drops to the shell.
  - Reproduced, not just argued: an x86_64-efi GRUB built with the same prefix
    under OVMF/QEMU stops at `grub>` with a blank first disk and the image on the
    second.
  - **Two wrong theories, kept so nobody repeats them.** First, that the NVMe's
    old Talos partition layout was confusing GRUB. Zeroing 400MiB of it, then
    erasing it with `diskutil` (which writes a fresh GPT), then zeroing both
    ends, changed nothing. Partial zeroing does leave the backup GPT and the old
    META behind, which is worth knowing, but it was not the cause. Second, that
    GRUB's `$cmdpath` could name the disk it was loaded from: it is empty in
    GRUB 2.12 under OVMF.
  - **Fix: [talos-builder#11](https://github.com/conallob/talos-builder/pull/11)**
    (merged) patches Talos so the EFI image embeds an early config that finds the
    BOOT filesystem by UUID (`search --fs-uuid`), keeping the old prefix as the
    fallback. Under OVMF it boots `grub.cfg` from the right disk with a blank
    first disk and with a first disk that has its own `BOOT` partition. **Not yet
    validated on a CM5**: `lab-ctrl-2` was not flashed with a build that
    contains it. The talos-builder release has to be rebuilt first.
  - **What `lab-ctrl-2` was actually flashed with.** The talos-builder image went
    onto both the eMMC and the NVMe. With the image on both disks, `(hd0,gpt3)`
    is valid whichever disk is `hd0`, so the old prefix boots; it says nothing
    about the new patch. It does show `dtparam=pciex1` working: `talosctl get
    disks --insecure` on `192.168.6.202` lists `nvme0n1` (128GB, `SK900-128GB`)
    beside `mmcblk0`. Identical images on two disks mean duplicate `EFI`, `BOOT`
    and `META` labels and UUIDs, so which disk Talos treats as the system disk
    still has to be checked (`talosctl get systemdisk --insecure`).
  - `lab-ctrl-3` is in maintenance mode at `192.168.6.203` with **no NVMe
    attached**, so its disk list shows only the eMMC. That is a baseline; the
    earlier `PCIe timeout` at the bootloader is untested until the NVMe is refitted.
* **Decision: the CM5 control planes run on the eMMC first, NVMe later.** Long
  term `/dev/nvme0n1` is each control plane's system disk and etcd store, but the
  NVMe path is not ready (the image's GRUB `hd0` assumption until a
  talos-builder#11 build is flashed; `lab-ctrl-3`'s NVMe not yet seen by its
  bootloader). So `lab-ctrl-2` and `lab-ctrl-3` join as etcd members with the
  eMMC as system disk. Tradeoff: etcd's fsync load on eMMC wears it, so this is a
  stopgap to be replaced by a one-node-at-a-time rebuild onto the NVMe
  (BOOTSTRAPPING.md, phase 2, untested). Constraints it creates: `lab-ctrl-3`
  stays without its NVMe until the #11 image is flashed, and `lab-ctrl-2`'s
  duplicated eMMC and NVMe images must be cleaned up before it joins.
  `lab-ctrl-2`'s system disk was confirmed as `mmcblk0` with
  `talosctl get systemdisk --insecure`, but with identical images on both disks
  that says nothing about where GRUB booted from.
* **The cluster has no control-plane VIP in use.** Reading the vault's
  `controlplane.yaml` and `lab-node-1`'s live config for the join, both have
  `cluster.controlPlane.endpoint` `https://192.168.6.101:6443`, i.e. `lab-node-1`
  itself, not the `192.168.6.250` that `CLAUDE.md` and
  `cfg/talos/20260919/patch-network-end0.yaml` describe. A VIP patch for the new
  control planes would have made `lab-ctrl-3` the only VIP holder for an address
  nothing uses, so it was dropped (`patch-controlplane-vip.yaml` removed); the
  join uses `-e 192.168.6.101`. Moving the endpoint to a VIP is a separate
  change. The vault base also lacks the cluster patches `lab-node-1` carries
  (Cilium, kubelet TLS bootstrap, Talos API access); the join adds them.
  `patch-controlplane-scheduling.yaml` is not needed for the join and fails on the
  vault base (`patch delete: ... lookup failed`): that base's `KubeNodeConfig`
  already has no taints and no `exclude-from-external-load-balancers` label,
  matching `lab-node-1`'s live document. It only ever validated against a freshly
  generated base, which does carry that label, so the first draft of the join
  command validated here and failed on the real base.
* **The v1.14.7 CM5 image exists now, so `tuppr` can in principle upgrade CM5
  nodes.** The first v1.14.7 build failed at the installer step: Talos' `tools`
  module needs `dis-vulncheck`, which reaches
  `github.com/ONSdigital/dp-mocking v0.11.0`, and that module's `.info` is a 404
  from the Go proxy, so `go mod download` fails on a cold cache. Patched in
  [talos-builder#10](https://github.com/conallob/talos-builder/pull/10) by
  bumping `dis-vulncheck` in `tools/go.mod`; drop the patch once the Talos
  release no longer has `ONSdigital` there. The rebuilt release carries
  `metal-arm64.raw.xz` (its `CONFIG.TXT` ends with `dtparam=pciex1`),
  `kernel-arm64`, `initramfs-metal-arm64.xz` and `boot.ipxe`, and
  `ghcr.io/conallob/installer:v1.14.7` exists. Not yet tried through `tuppr`.
  - `boot.ipxe` carries `sysctl.kernel.kexec_load_disabled=1`, so reboot-style
    upgrades must not rely on kexec (use `-m powercycle`).
* **Getting a flashed CM5 onto a newer image, and `talosctl` limits.** In
  `talosctl` 1.14.7, `--insecure` is accepted by `apply-config`, `get`, `dmesg`,
  `logs`, `memory`, `meta`, `service`, `support`, `version` and `wipe`, not by
  `upgrade`, `reboot` or `reset`. So a node in maintenance mode cannot be
  upgraded from `talosctl`; it has to be reflashed or joined to the cluster
  first. `talosctl upgrade` writes to the current system disk, not to
  `machine.install.disk`.
* **A CM5 cannot netboot through Tinkerbell's iPXE directly.** The Pi EEPROM's
  network stage fetches a Pi firmware tree over TFTP and cannot run an EFI or
  iPXE payload, which matches `NETBOOT init failed` in the 2026-11-27 captures.
  Tinkerbell only becomes useful if U-Boot, loaded from that tree, does its own
  DHCP and network boot, which has not been shown to work here (`lab-ctrl-2`'s
  earlier reset after U-Boot suggests it may not). An alternative is serving the
  Pi firmware tree and the Talos kernel over the console server's TFTP. Neither
  has been tried.

## 2026-11-28

* **Self-hosted runners for the other private repos
  ([homelab-apps#100](https://github.com/conallob/homelab-apps/pull/100)).** A
  personal account cannot own org-level runners, so each repo needs its own scale
  set, as its own app: `arc-runners-private-scripts` (`maxRunners` 3),
  `arc-runners-tailscale-configs` (2), `arc-runners-ha-meadow-close` (1),
  `arc-runners-professional-artifacts` (1) and `arc-runners-homebrew-private-tap`
  (1). They are copies of `apps/arc-runners` with the same 1Password credentials
  and the same `runnerScaleSetName: homelab-arm64`, so `runs-on` is identical in
  every repo. Only private repos, deliberately: the runners are privileged
  Docker-in-Docker pods on the lab LAN, and a fork PR to a public repo could run
  arbitrary code on them (public repos also do not draw on the Actions budget).
  `aws-terraform-playground` was left on GitHub-hosted runners: it builds amd64
  under QEMU, which needs `binfmt_misc` on an arm64 Talos node, and its
  `setup-graphviz` runs `apt-get install` on an image with no package lists. The
  workflow switches are open, not merged:
  [private_scripts#35](https://github.com/conallob/private_scripts/pull/35),
  [Tailscale-Configs#11](https://github.com/conallob/Tailscale-Configs/pull/11),
  [Home-Assistant-Meadow-Close#4](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/4)
  and [professional-artifacts#20](https://github.com/conallob/professional-artifacts/pull/20),
  each switching `runs-on` to `${{ vars.CI_RUNNER || 'homelab-arm64' }}`. The
  GitHub App has to be installed on each repo before its scale set can register.
  Not verified: that five scale sets sharing one name across five namespaces do
  not collide (this relies on ARC naming each listener from the set's name plus a
  hash of its namespace), and that `tailscale/gitops-acl-action` has an arm64
  build. `cloudprober/cloudprober:latest` does: the Home-Assistant-Meadow-Close
  check passed on the runner in 44 seconds, which also confirmed that a
  `docker run -v` bind mount from the workspace works through the dind sidecar.

* `lab-ctrl-3` was flashed over `rpiboot` with the `talos-builder` v1.14.6 CM5
  image and now boots into Talos maintenance mode at `192.168.6.203` (server
  `1.14.6`, `talosctl` client `1.14.7`). It is the first CM5 running Talos from
  this work.
  - **The NVMe is invisible to Talos, and that is a hardware-level fault, not an
    image problem.** `talosctl get disks --insecure` lists only the 62GB eMMC
    `mmcblk0` (plus the boot partitions and loop devices), yet a 128GB NVMe is
    installed. The Pi bootloader fails to find it before any OS runs: the NVMe
    stage prints `PCIe timeout: 0x0001e08f` and `Failed to open device: 'nvme'`
    (found by extracting frames from the 2026-11-27 JetKVM capture at 10 frames
    a second; the stage is on screen for under a second). `lab-ctrl-2`'s
    bootloader enumerates its drive fine (`NVME on 0`, `SK900-128GB`). So the
    PCIe link on this module-and-drive combination does not come up: suspects are
    seating of the module or the drive, the drive's power, or the slot. Not yet
    isolated; swapping the two boards' drives would separate drive from slot.
    `lab.taku.ie/nvme: 128gb` in `cfg/talos/nodes/lab-ctrl-3.yaml` describes the
    installed hardware and stays; it will not show up as a disk until this is
    fixed.
  - **Install disk.** Only the eMMC (`/dev/mmcblk0`) was visible that day, but
    the design (the comment in `cfg/talos/20260919/control-plane-bootstrap.yaml`)
    is the NVMe as a control plane's install disk and etcd store. An earlier
    version of this bullet said the flow was "flash the eMMC, boot maintenance
    mode, apply config, install to the NVMe". **That is wrong for a flashed
    disk** (corrected 2026-11-30): the raw image already has a META partition, so
    Talos counts the node as installed and skips the install step;
    `machine.install.disk` and `.image` are not used on first boot, and `STATE`
    and `EPHEMERAL` (so etcd) are created on the disk it booted from. The
    install-to-NVMe flow only applies to a netboot, where nothing carries META.
    See the 2026-11-30 entry for the options.
    `cfg/talos/patch-cm5-controlplane.yaml` is the draft install patch (NVMe,
    CM5 installer image).
  - **`tuppr` could not upgrade a CM5 to v1.14.7 that day (since resolved, see
    2026-11-30).** It reads each node's own
    `machine.install.image` and only swaps the tag. For CM5 that is a
    `talos-builder` installer, and neither `ghcr.io/conallob/installer` nor
    `ghcr.io/talos-rpi5/installer` has a `v1.14.7` tag (both have `v1.14.6`); the
    `conallob/talos-builder` v1.14.7 release exists with no assets. An upgrade
    would fail at the image pull. Also, `apps/tinkerbell`'s
    `intended-installer-image` annotation names the `talos-rpi5` namespace while
    the image that was flashed came from the `conallob` release, so they disagree
    about which installer is canonical.

## 2026-11-27

* **Real bug:** the three CM5 MACs were rotated by one, both in
  `docs/HARDWARE.md` and in the `Hardware` objects in
  [conallob/homelab-apps#95](https://github.com/conallob/homelab-apps/pull/95):
  `9c:76` was recorded as `lab-ctrl-1`, `a1:c7` as `lab-ctrl-2` and `a3:0a` as
  `lab-ctrl-3`. The true mapping is `9c:76` = `lab-ctrl-2`, `a1:c7` =
  `lab-ctrl-3`, and `a3:0a` = `lab-ctrl-1`. How it showed up, and how it was
  traced rather than guessed:
  - `smee` answered `9c:76` with `netboot-not-allowed` (it matched
    `lab-ctrl-1`'s `allowPXE: false` object), and `lab-ctrl-3` looked completely
    silent on the wire, because we were watching `a3:0a`, a MAC that is not
    connected at all.
  - A `tcpdump` on the Unifi gateway's `br5` showed the router offering
    `192.168.6.203` to `a1:c7` while the `Hardware` object said `.202`, which was
    the first sign the MACs and IPs disagreed.
  - Settled by JetKVM captures of each board's own bootloader screen, which
    prints the board's MAC and the DHCP offers it received: the board on
    `jetkvm-homelab-ctrl-2` is `9c:76` (leased `.202`) and the one on
    `jetkvm-homelab-ctrl-3` is `a1:c7` (leased `.203`).
  - `a3:0a` as `lab-ctrl-1` is **inferred by elimination** (the one CM5 MAC never
    seen on the wire, consistent with that board not being connected). Re-check it
    from the board's screen when it is.
  - Lesson: read a board's MAC from its own screen, not from a label or a lease.
  The corrected MACs do not fix the boot loops by themselves (next bullet).
* What the same captures showed about the two boot loops, **not yet fixed**:
  - Both boards fail in the Pi EEPROM bootloader's own network stage, before any
    iPXE or Talos code runs: they receive the router's offer and `smee`'s proxy
    offer (`SI_ADDR 192.168.7.67`), then print `NETBOOT init failed`. `smee` has
    logged no TFTP or iPXE request from any node. The EEPROM stage fetches a Pi
    firmware tree, not an EFI binary, so the `snp-arm64.efi` the arch-0 override
    in [#83](https://github.com/conallob/homelab-apps/pull/83) forces is probably
    the wrong payload for this stage. Not proven: the screen does not say why.
  - `lab-ctrl-3` is a **blank board**: its eMMC partition table is all zeros, so
    it cycles network, NVMe, every eMMC partition, restart. Its restart counter
    read 13771, then 13772 within one clip. Netboot or a direct flash is the
    only way to provision it. **It has a 128GB NVMe installed that its
    bootloader cannot see**: the NVMe stage prints `PCIe timeout: 0x0001e08f`
    and `Failed to open device: 'nvme'` twice, then moves on. That stage scrolls
    off the screen in under a second, so an earlier version of this entry
    wrongly said there was no NVMe attempt; it showed up only in a 10 frames a
    second extraction. Compare `lab-ctrl-2`, whose bootloader prints
    `NVME on 0` and the drive's model. The failure is at the PCIe link, below
    the OS, so it is not a Talos image problem (see the 2026-11-28 entry).
  - `lab-ctrl-2` is **not blank**: after about 35s of failed netboot it falls
    through to an `SK900-128GB` NVMe with an EFI partition (`config.txt`,
    `bcm2712-rpi-cm5-cm5io.dtb`), shows the U-Boot splash, then the screen goes
    black and the board resets. That looks like the unresolved CM5 U-Boot to
    kernel silent reset in
    [decisions/001-cm5-shelved-image-factory.md](decisions/001-cm5-shelved-image-factory.md).
    The loop is that reset; the netboot attempt only adds about 35s to each cycle.
  - Two discrepancies noticed but **not changed here**: the boards' actual
    `BOOT_ORDER` is `0xf162` (network, NVMe, eMMC, restart), not the `0xf12` in
    `CLAUDE.md` or the `0xf21` in `docs/BOOTSTRAPPING.md`; and the two boards run
    different EEPROM builds (`lab-ctrl-2` 2026/02/06, `lab-ctrl-3` 2026/05/26).
* `mcp-jetkvm`, the tool used for those captures, was broken against current
  JetKVM firmware: 0.5.9 removed `POST /webrtc/session`
  ([jetkvm/kvm#1569](https://github.com/jetkvm/kvm/pull/1569)) in favour of a
  signaling WebSocket, so every WebRTC tool (screenshots, video, virtual media)
  failed, while its unit tests kept passing against a mock of the removed
  endpoint. Root cause found by diffing the tool against the firmware source.
  Fixed in
  [conallob/mcp-jetkvm#33](https://github.com/conallob/mcp-jetkvm/pull/33),
  which also adds a test that checks the endpoints, message types and RPC
  methods against the firmware source, run weekly in CI so the next change fails
  a test instead of a device. Separately, the 1Password entries for
  `jetkvm-homelab-ctrl-2` and `-3` had their passwords swapped, which is why
  `mcp-jetkvm`'s login got HTTP 401 on both.


* **CI outage in homelab-apps, and a move to the in-cluster ARC runners.** Every
  check on [#95](https://github.com/conallob/homelab-apps/pull/95) (`yamllint`,
  `ifttt-lint`, `validate`) failed within about three seconds, with no runner
  assigned and no logs, and a re-run failed the same way. Root cause: the
  repo's GitHub-hosted Actions budget had run out (confirmed by the repo owner;
  the run page's own annotation, the only place GitHub states the reason, was not
  readable from the tooling used). Evidence it was not the diff: the same
  workflows ran 12s to over a minute and passed on earlier commits that day, the
  `validate` job's checks (`helm lint`, `helm template`) pass locally on the
  exact change, and `yamllint` ignores `apps/*/templates/`, the only directory
  touched. Lesson: a runner-less, log-less failure within seconds across every
  workflow is a billing or quota problem, not a check result.
  Fix: [#96](https://github.com/conallob/homelab-apps/pull/96) points the four
  workflows at the `homelab-arm64` runner scale set that `apps/arc-runners`
  already defined, via `runs-on: ${{ vars.CI_RUNNER || 'homelab-arm64' }}` so the
  repo variable `CI_RUNNER=ubuntu-latest` falls back to GitHub-hosted runners.
  Two things the move needed, both read from sources rather than guessed: the
  runner image (`ghcr.io/actions/actions-runner`) is minimal, with no compiler or
  shellcheck, so `ifttt-lint` and `cloudprober-config` install them per job; and
  in the chart's Docker-in-Docker mode only the `_work` volume is shared with the
  Docker sidecar, so `cloudprober-config`'s `docker run -v` from a `/tmp`
  directory would have mounted an empty one, and it now uses `$RUNNER_TEMP`.
  **Still open:** as of the merge no job had been picked up by those runners
  (the earliest sat queued for over four hours), so CI now queues instead of
  failing. Ruled out: the ARC secrets work, the runner and controller images have
  arm64 builds, the pinned runner is the newest stable release, the jobs request
  the right label, and no Kyverno or network policy blocks the pods. The stopping
  point is somewhere in the cluster (listener, runner creation or the runner pods)
  and has not been identified. Until it is, `CI_RUNNER=ubuntu-latest` does not
  help either while the GitHub-hosted budget is exhausted.
  **Resolved later the same day:** see the next two entries.

* **Root cause of the ARC runners never picking up a job: the GitHub App private
  key was one line.** Symptom: every workflow stayed queued, and the controller
  log repeated `failed to parse RSA private key from PEM: invalid key: Key must be
  a PEM encoded PKCS1 or PKCS8 key` every 30s, so the scale set was never created
  and no listener or runner pod ever existed. Root cause: the `arc/github-app`
  item's `private-key` was stored in a single-line 1Password field, which turned
  the PEM's newlines into spaces (`-----BEGIN RSA PRIVATE KEY----- MIIE...
  -----END RSA PRIVATE KEY-----`), and Go's PEM decoder needs a newline after the
  header. Found by checking the Secret's shape (`base64 -d | wc -l` printed `0`
  and the first line was `-----BEGIN RSA PRIVATE KEY----- MIIEpAIB`), not by
  guessing at the App's permissions. The App was also missing `Actions:
  Read-only`, a separate gap found on the way and added; it was not what blocked
  this.
  Fix took two attempts. [conallob/homelab-apps#97](https://github.com/conallob/homelab-apps/pull/97)
  added a `target.template` to the ExternalSecret that restores the newlines
  around the header and footer, and it was wrong: it piped the key into Sprig's
  `regexReplaceAll`, whose signature is `(regex, string, replacement)`, so the key
  landed in the replacement slot and the Secret became the literal text
  `\n-----END ${1}-----` (visible as `wc -l` printing `1` and the same PEM
  error). It had been checked with Go's `regexp` and a `helm template` render,
  and neither evaluates the template the way External Secrets does.
  [#98](https://github.com/conallob/homelab-apps/pull/98) nests the calls instead
  of piping, and was checked by rendering the chart with Helm and evaluating the
  result with Sprig, the engine External Secrets uses, against flattened and
  intact PKCS1 and PKCS8 keys. After it synced the key had two newlines (the body
  keeps its spaces, which Go's decoder ignores), the scale set was created, and
  the first job ran a few minutes later. Two lessons: test an External Secrets
  template with Sprig, not Go's `regexp`; and Helm evaluates `{{ }}` even inside
  YAML comments, so a chart-template ExternalSecret needs its expressions in Helm
  raw strings and no braces in its comments.

* **ARC: `maxRunners` 3 to 6, and the runner images pre-pulled
  ([homelab-apps#99](https://github.com/conallob/homelab-apps/pull/99)).**
  `minRunners` stays `0`, so there is no idle runner and a job's first pod would
  pull both the runner and the dind image on a Raspberry Pi. A DaemonSet in
  `apps/arc-runners` runs each image as a sleeping container on every arm64 node,
  instead of pulling it once in an init container, so the images stay in use and
  kubelet image garbage collection does not evict them under disk pressure. It
  reads the runner image and node selector from the scale set's own values, so a
  runner-image bump rolls the new image out to the nodes first. The dind image
  (`prePull.dindImage: docker:dind`) is what chart 0.15.1 is expected to inject, but it
  could not be confirmed, because ghcr is unreachable from the authoring environment;
  a mismatch only wastes a pull. An HPA or VPA on the runners was considered and
  rejected: the scale set's listener already scales on queued jobs, and an HPA
  would fight it and could kill a running job on scale-down. Observed, not acted
  on: the first three runners all landed on `lab-node-4`; a
  `topologySpreadConstraints` on the runner template would spread them.
* **mcp-jetkvm as an in-cluster MCP server.** The three JetKVMs
  (`jetkvm-homelab-ctrl-1`..`3`) are now reachable by MCP clients at
  https://mcp-jetkvm.lab.taku.ie/mcp: screenshots, video, virtual media and
  USB configuration without being on the same machine as the KVM. Three
  pieces:
  - [conallob/mcp-jetkvm#35](https://github.com/conallob/mcp-jetkvm/pull/35)
    publishes a multi-arch container image (alpine + ffmpeg) from its release
    workflow; before that the project had no image at all, only binaries.
  - [conallob/homelab-apps#90](https://github.com/conallob/homelab-apps/pull/90)
    adds `apps/mcp-jetkvm` (Deployment in `--http --auth bearer` mode,
    HTTPRoute on the `lab` Gateway, device passwords synced from 1Password).
  - Decision, with a tradeoff: auth is mcp-jetkvm's own bearer token, **not**
    the oauth2-proxy + Google sign-in used for cloudprober and Tinkerbell. That
    pattern needs a browser, and MCP clients can't complete one. The cost is a
    long-lived shared secret (generated once, stored in 1Password and synced
    by ESO) instead of per-user identity. The request timeout is disabled on
    the route because MCP responses stream and `record_video` runs up to 60s.
* **Real bug:** the `mcp-jetkvm` ExternalSecrets sat in `SecretSyncedError`
  ("could not get secret data from provider") through three wrong guesses at
  the 1Password reference; the External Secrets controller log had the actual
  reasons, one at a time:
  - The item was first referenced by the ID from its share link
    ([homelab-apps#90](https://github.com/conallob/homelab-apps/pull/90)); the
    1Password provider only finds items by **title**, so
    [#91](https://github.com/conallob/homelab-apps/pull/91) used the title.
    Titles with spaces and dots (`jetkvm-homelab-ctrl-1 - MCP`) work fine.
  - Then `expected one 1Password ItemField matching: 'credentials' ... got 0`:
    the field is matched by **label**, and these API Credential items label it
    `credential` (singular), which `apps/unifi-power-controller` already used;
    fixed in [#93](https://github.com/conallob/homelab-apps/pull/93). The
    generic status message hides this, so read the controller log
    (`kubectl -n external-secrets logs deploy/external-secrets`), not just
    `get externalsecret`.
* **Real bug:** the MCP `initialize` result reported `serverInfo.version`
  `0.1.0` for the v0.0.7 image, because `internal/jetkvm/server.go` hard-coded
  it while `--version` used the release's ldflags value. Found by reading the
  live `initialize` response; fixed in
  [conallob/mcp-jetkvm#36](https://github.com/conallob/mcp-jetkvm/pull/36).
* **CI cost:** homelab-apps' `helm-validate` ran one matrix job per chart
  (~25) on every PR push, and Actions bills each job as at least a minute, so a
  one-line change cost ~25 billed minutes for ~10 seconds of work; that was
  most of the free quota in the account's first month.
  [homelab-apps#92](https://github.com/conallob/homelab-apps/pull/92) validates
  only the charts a change touches (all of them if `lib/` or the validation
  itself changes) in a single job, and cancels superseded PR runs. The check
  name is now `validate`, not `validate (apps/<name>)`.

## 2026-11-24

* **Real bug:** `lab-node-5`, `lab-ctrl-2`, and `lab-ctrl-3` were all
  stuck in boot loops ("uboot cannot find a suitable boot target")
  when first trying to bring them up via Tinkerbell PXE. Two separate,
  unrelated root causes:
  - `lab-ctrl-2`/`lab-ctrl-3` (CM5): Tinkerbell's own `smee` DHCP/PXE
    handler has a hardcoded Raspberry Pi MAC-OUI allowlist
    (`smee/internal/dhcp/dhcp.go`'s `isRaspberryPI()`) that doesn't
    include the CM5's `88:a2:9e` prefix. CM5/Pi5 boards self-report
    DHCP option 93 (client arch) as `0` (x86 BIOS); `smee` normally
    corrects this via the same OUI check, forcing the real ARM64
    binary. Since our OUI wasn't recognized, these boards got served
    an x86 binary they can't execute. Fixed in
    [homelab-apps#83](https://github.com/conallob/homelab-apps/pull/83)
    by setting `deployment.envs.smee.ipxeOverrideArchMapping:
    "0=snp-arm64.efi"` in `apps/tinkerbell` — keyed on the self-reported
    arch value alone, so it doesn't need `smee`'s OUI list fixed
    upstream to work here.
  - `lab-node-5` (CM4): ports 5 and 6 swapped blades again (same kind
    of swap as the 2026-09 port-3/port-5 one below) — confirmed live in
    the Unifi controller, the board at port 5 self-reports hostname
    `lab-node-6`. Tinkerbell's `Hardware` object for `lab-node-5` had
    the stale MAC on file, so the live DHCP request never matched it
    and got no netboot response at all. Fixed in
    [homelab-apps#84](https://github.com/conallob/homelab-apps/pull/84)
    and this repo's `docs/HARDWARE.md`.


## 2026-11-23

* `lab-node-1`, `lab-ctrl-2`, and `lab-ctrl-3` each now have a
  [JetKVM](https://jetkvm.com/) device (`jetkvm-homelab-ctrl-1`/`-2`/`-3`
  respectively) for remote HDMI + USB HID access — see `docs/HARDWARE.md`'s
  new "IP KVM (JetKVM)" section for the mapping. This is independent
  of the planned UART console server (see `docs/SOFTWARE.md`); UART
  passthrough on these JetKVMs isn't working yet, HDMI and USB only.

## 2026-11-22

* Cloudprober now runs as a three-way mesh: the homelab cluster, Home
  Assistant at Woodlands (`192.168.1.3`) and Home Assistant at Meadow Close
  (`192.168.100.2`) each probe the other two over HTTP and gRPC, and the
  cluster and Woodlands run a shared gaming-cloud probe (Nintendo, Fortnite/Epic,
  Minecraft/Mojang; a taku.ie-only workload, so deliberately not at Meadow
  Close):
  [conallob/homelab-apps#81](https://github.com/conallob/homelab-apps/pull/81)
  (then [#82](https://github.com/conallob/homelab-apps/pull/82), the labels and
  fixes below on the cluster side),
  [conallob/Home-Assistant-Config#105](https://github.com/conallob/Home-Assistant-Config/pull/105)
  (then [#107](https://github.com/conallob/Home-Assistant-Config/pull/107) and
  [#108](https://github.com/conallob/Home-Assistant-Config/pull/108)) and
  [conallob/Home-Assistant-Meadow-Close#2](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/2)
  (then [#3](https://github.com/conallob/Home-Assistant-Meadow-Close/pull/3)).
  Worth knowing, none of it obvious from the docs:
  * Cloudprober's gRPC server is **off unless `grpc_port` is set**, so each
    Home Assistant config had to enable it.
  * The peer gRPC probe is `GENERIC` (`cloudprober.Cloudprober.ListProbes`),
    not `HEALTH_CHECK`: the server registers reflection but not
    `grpc.health.v1`. It also needs `insecure_transport: true`: the probe
    defaults to TLS and the peer's server is plaintext, which shows up as
    "first record does not look like a TLS handshake". Found by running two
    locally built instances against each other, not by `--configtest`, which
    accepts the broken version.
  * Both Home Assistants are outside `lanCIDR`, so the VIP's
    `CiliumNetworkPolicy` would have silently dropped their probes; they are
    the `peerCIDRs` list in the chart values. Those hosts can now reach the
    unauthenticated gRPC control API, the same trust as the lab subnet. The
    policy matches on source address, so any NAT or SNATing subnet router
    between the sites makes a peer arrive as the router and be dropped.
  * All three cloudprobers label their output the same way, `site` and
    `deployment` (`woodlands`/`homeassistant`, `meadow-close`/`homeassistant`,
    `homelab`/`kubernetes`), stamped by cloudprober at publication time on
    every metric of every surfacer, system metrics included; the target's site
    is `dst_site`. Cloudprober can only take these from the
    `CLOUDPROBER_ADDITIONAL_LABELS` environment variable, never from its config
    file, so the cluster sets it on the Deployment and the Home Assistant
    add-ons need it set in their own environment. The target label has to be
    `dst_site`, not `site`: a label set by a probe overrides the stamped one, so
    a target `site` silently drops the source site (reproduced locally: the
    series came out `site="<target's>"` with the source value nowhere). The
    peer probes as first merged used `site` for the target, which would have
    done exactly that once the source labels were added. Taku became Woodlands
    in the same change.
  * The peer probes are one Go-template stanza, `peer_probes.cfg`, that
    renders both the HTTP and gRPC probe. On the cluster and at Woodlands it
    is identical and takes a `$peers` list each site's config defines above its
    `include`; that works because cloudprober expands `include`s textually
    before rendering the template, so a variable defined in the including file
    is visible in the included one. Checked with `-dumpconfig`: the rendered
    config is byte-identical to the hand-written one. Meadow Close is a
    deliberate variant: the same two probes (same names, labels and settings)
    read their targets with `file_targets` from its own `peer_targets.textpb`
    (its two peers), via the same per-site `$dir` as the gaming probe. The
    series come out with identical labels either way, checked locally. It
    needs its own CI step (`--configtest` never reads a `file_targets` file),
    and it means the three configs no longer share one stanza file.
  * The gaming probe's two files are the same in homelab-apps and
    Home-Assistant-Config on purpose: a target failing at one site is that
    site's problem, at both it is the service. Success is "got an HTTP
    response" since several targets 4xx at `/`. It is a single `gaming` probe whose targets, with their `game`
    label and per-target `__cp_scheme__` (HTTP vs HTTPS), live in
    `gaming_targets.textpb`; the first cut was one probe per game, which split
    the series across `probe` labels.
  * The gaming probe reads its targets with `file_targets`, from
    `{{ $dir }}/gaming_targets.textpb`, where `$dir` is a template variable each
    site's config defines for where the directory is mounted
    (`/etc/cloudprober` on the cluster, `/homeassistant/cloudprober` in the
    Home Assistant add-on). The first version used `{{ configDir }}`, which
    works on the cluster but not in the add-on: `configDir` is the *main*
    config's directory, and there the main config is the add-on's generated
    `/data/cloudprober/cloudprober.cfg` with our `base.cfg` merely included
    from `/homeassistant/cloudprober/`, so the file was looked for in the wrong
    directory and the probe had no targets. CI missed it twice over:
    `--configtest` never reads a `file_targets` file, and the check I added for
    that put everything in one directory. CI now starts cloudprober for a few
    seconds with the directory mounted at `$dir` and checks it logs
    `Read N endpoints` for every `resource` (verified to fail on a corrupted
    file). In between I had switched to an `include`d endpoint fragment, which
    avoids the path entirely and is checked by `--configtest`; I went back to
    `file_targets` at review, accepting the path variable, because the
    alternative targets-from-one-file designs needed positive-only filters
    (cloudprober's `filter` is a regex match: `!site` is literal and RE2 has no
    lookahead, so "everything except me" can't be written as a filter).

## 2026-11-21

* `cfg/talos/patch-tuppr-api-access.yaml` is now
  `patch-talos-api-access.yaml`: it also allows the `cloudprober` namespace
  and the `os:reader` role, for `apps/cloudprober` in
  [conallob/homelab-apps#74](https://github.com/conallob/homelab-apps/pull/74),
  which health-checks every node's Talos API. Tuppr was its first user, but
  it now serves any workload that talks to the Talos API, so the old name was
  misleading. Older entries below still use the old name.

* `apps/cloudprober` in
  [conallob/homelab-apps#74](https://github.com/conallob/homelab-apps/pull/74)
  now health-checks every node's Talos API: cloudprober gRPC-probes
  `machine.MachineService.Version` on port 50000 of each node over mTLS every
  30s, behind `https://cloudprober.lab.taku.ie` (oauth2-proxy, same Homelab SSO
  Google client as Tinkerbell). Cloudprober's own `k8s` targets don't cover
  Nodes, so a native-sidecar script lists Nodes and renders the Talos client
  credentials from a `talos.dev` `ServiceAccount` Secret. Real bugs on the way
  to the first successful probe, each traced to its cause:
  * The `ServiceAccount` Secret's only key is `config`, not `talosconfig` (which
    I had guessed from memory): the sidecar crash-looped on
    `open /talos/talosconfig: no such file or directory`
    ([#76](https://github.com/conallob/homelab-apps/pull/76)).
  * `patch-talos-api-access.yaml` also had to allow the `os:reader` role, not
    just the namespace: `allowedRoles` was `os:admin` only. `talosctl patch mc`
    appends to those lists rather than replacing them, so `os:admin` and
    `tuppr` now appear twice in the live config (harmless, but untidy).
  * Cloudprober resolves `call_service_method` with `FindSymbol`, which needs
    the dotted `machine.MachineService.Version`, not `service/method`
    ([#77](https://github.com/conallob/homelab-apps/pull/77)).
  * A binary protoset in the diff broke `ifttt-lint --diff` ("git diff output is
    not UTF-8"); it is stored base64 now.
* Cloudprober's config moved from an embedded ConfigMap to plain files
  (`apps/cloudprober/config/`) that a new CI job validates with
  `cloudprober --configtest` and `shellcheck`, and it gets its own L4 VIP,
  `192.168.7.2`, for HTTP 9313 and gRPC 9314, as three stacked PRs
  ([conallob/homelab-apps#78](https://github.com/conallob/homelab-apps/pull/78),
  [#79](https://github.com/conallob/homelab-apps/pull/79),
  [#80](https://github.com/conallob/homelab-apps/pull/80), all merged).
  Tradeoffs: sharing lab-gateway's `192.168.7.1`
  isn't an option because Cilium sharing keys aren't supported with L2
  announcements, so it takes its own VIP; and that path bypasses oauth2-proxy
  and is unauthenticated. Cloudprober's gRPC port is its control API
  (`AddProbe`/`RunProbe`/...), so a `CiliumNetworkPolicy` limits it to the lab
  subnet (`192.168.6.0/23`). VIP allocation rule (lowest free address, unless a
  port mnemonic fits the last octet) is in `CLAUDE.md` and ADR 002.

## 2026-11-20

* Renamed the CM5 control-plane boards to match the established
  `lab-{{role}}-N` naming (`role` is `ctrl` or `node`, `N` is
  1-indexed) that `lab-node-<N>` already followed: `ctrl-plane-2`/
  `ctrl-plane-3` → `lab-ctrl-2`/`lab-ctrl-3` here (`cfg/talos/nodes/`
  file names, `docs/HARDWARE.md`), and `ctrl-2`/`ctrl-3` →
  `lab-ctrl-2`/`lab-ctrl-3` in [homelab-apps](https://github.com/conallob/homelab-apps)'s
  `apps/tinkerbell` and `apps/unifi-power-controller` (`Hardware`/
  `Machine` object names, PoE node-port mapping) before bringing these
  boards up via Tinkerbell for the first time — inconsistent names
  across the two naming schemes would have been confusing to untangle
  once nodes are actually live rather than just inventoried. `ctrl-1`
  stays unrenamed in spirit as `lab-ctrl-1` even though it isn't
  physically connected yet, for the same reason.


## 2026-11-18

* **Real bug:** Headlamp's Google sign-in started failing outright —
  "The cluster did not accept your sign-in" — with no code change to
  Headlamp itself. Root cause traced through `homelab-apps`' own git
  history rather than guessed: an earlier change there,
  [conallob/homelab-apps#27](https://github.com/conallob/homelab-apps/pull/27),
  moved Headlamp off its own dedicated `headlamp/google-oauth`
  1Password item onto the shared "Homelab SSO" client
  (`homelab-sso-google-oauth`, the same one Argo CD's Dex and
  Tinkerbell's `oauth2-proxy` use) — but `cfg/talos/patch-apiserver-oidc.yaml`
  in this repo was never updated to match. The API server kept trusting
  only the old dedicated client's ID as a valid JWT audience, so every
  Google ID token Headlamp presented (now carrying the shared client's
  `aud`) was rejected. Two independently-committed configs already
  referencing the shared client in plaintext (`bootstrap/argocd-cm-dex-google.yaml`'s
  `clientID`, `apps/tinkerbell/templates/oauth2-proxy.yaml`'s
  `--client-id`) gave the correct audience to swap in, rather than
  needing to read it out of 1Password. Fixed in
  [#17](https://github.com/conallob/homelab/pull/17); applied with
  `talosctl patch mc` to `lab-node-1` (the only control-plane node
  running right now) and confirmed sign-in working again. The CM5
  `ctrl-plane-1`..`3` boards will need the same patch applied once they
  actually join the cluster as control-plane nodes.


## 2026-11-15

* Started replacing the manual `rpiboot`/`update-pieeprom.sh` EEPROM flashing
  process above (see "EEPROM Boot Order") with an in-cluster operator:
  [conallob/raspberrypi-operator](https://github.com/conallob/raspberrypi-operator),
  deployed as `apps/raspberrypi-operator` in `homelab-apps`
  ([conallob/homelab-apps#35](https://github.com/conallob/homelab-apps/pull/35)).
  A leader-elected manager Deployment reconciles a `BootloaderPolicy` CRD
  into one `NodeBootloader` per matched node and rolls changes out one node
  at a time (cordon, stage, drain, reboot); a privileged agent DaemonSet on
  every arm64 node does the actual EEPROM/`BOOT_ORDER` write and reboot.
  First cut hand-ported upstream's kustomize/Kubebuilder `config/` into a
  Helm chart (no upstream chart exists); switched instead to plain
  Kustomize pointed straight at upstream's own `install.yaml` release asset
  (that `config/` already rendered, with the image pre-pinned by upstream's
  release process) — nothing left to hand-sync as upstream's `config/`
  evolves, just one patch adding Pod Security labels to the namespace it
  creates. That meant carving this one app out of
  `bootstrap/applicationset.yaml`'s generic per-directory (Helm) generator
  into its own, and turning on Argo CD's `kustomize.buildOptions:
  --enable-helm` repo-server-wide ahead of the next app that wants it (not
  needed by this one's overlay, which has no `helmCharts:` entry).
  Upstream marks the project **alpha, not yet run on real hardware**, so the
  overlay installs the operator, CRDs, and agent only — no `BootloaderPolicy`
  CR yet, so nothing touches a node's EEPROM until one is deliberately added,
  starting with one spare, recoverable node before widening to
  `lab-node-1`..`6`.
* Deployed [kubernetes-sigs/metrics-server](https://github.com/kubernetes-sigs/metrics-server)
  as `apps/metrics-server` in `homelab-apps`
  ([conallob/homelab-apps#40](https://github.com/conallob/homelab-apps/pull/40)),
  ahead of the first planned use of a `HorizontalPodAutoscaler` in this
  cluster. **Real bug, hit immediately on real hardware:** every node
  scrape failed —
  `x509: cannot validate certificate for 192.168.6.104 because it doesn't
  contain any IP SANs` — because Talos's kubelet never requests a real
  serving certificate by default; it self-signs one with no useful SANs
  (Talos ships a diagnostic for exactly this gap: a stuck, unapproved
  `kubernetes.io/kubelet-serving` CSR). Fixed the immediate break with
  `--kubelet-insecure-tls`
  ([#41](https://github.com/conallob/homelab-apps/pull/41)), then started
  on the real fix rather than stopping there: `patch-kubelet-server-tls-bootstrap.yaml`
  (this repo, below) enables the standard upstream kubelet
  server-TLS-bootstrap flow (`serverTLSBootstrap: true` via a `KubeletConfig`
  document, applied to every node — not control-plane-only like
  `patch-tuppr-api-access.yaml`), and
  [postfinance/kubelet-csr-approver](https://github.com/postfinance/kubelet-csr-approver)
  (`apps/kubelet-csr-approver`,
  [#42](https://github.com/conallob/homelab-apps/pull/42)) auto-approves
  the `kubelet-serving` CSRs this produces — Kubernetes doesn't approve
  those on its own, unlike the bootstrap client CSR. Once `kubectl get csr`
  shows real approvals, `--kubelet-insecure-tls` comes back out.

## 2026-11-13

* Finished wiring remote PoE power control into Tinkerbell as a real BMC
  (started 11-11, below):
  - `Hardware.spec.bmcRef` is a `corev1.TypedLocalObjectReference`,
    same-namespace only — so the `bmc.tinkerbell.org` `Machine` objects had
    to move into `apps/tinkerbell` (alongside `Hardware`) rather than live
    with `unifi-power-controller`'s own Deployment/Service in its own
    namespace
    ([conallob/homelab-apps#30](https://github.com/conallob/homelab-apps/pull/30),
    [#31](https://github.com/conallob/homelab-apps/pull/31)).
  - **Real bug, found only once deployed against the live cluster:** every
    genuine request from Rufio got a `401`, regardless of whether the HMAC
    secret was right. Cause, traced into Tinkerbell's own source
    (`rufio/internal/controller/client.go`): Rufio doesn't use bmclib's
    generic `rpc` provider defaults at all — it hardcodes its own header
    names (`X-Rufio-Signature-*`, not `X-BMCLIB-Signature-*`) and always
    signs the body plus the raw value of its own `X-Rufio-Timestamp`
    header, overriding anything a `Machine` spec sets. Fixed in
    `unifi-power-controller` itself
    ([conallob/unifi-power-controller#4](https://github.com/conallob/unifi-power-controller/pull/4)),
    then the image bumped in `homelab-apps`
    ([#32](https://github.com/conallob/homelab-apps/pull/32)). All six
    `Machine` objects now show `Contactable: true` with a live `powerState`
    read from the real switch.
  - **Second real bug, same pattern:** oauth2-proxy's
    `--authenticated-emails-file` is a literal, exact-match email list
    (confirmed by reading its own `validator.go`), not a regex file —
    Tinkerbell's SSO (11-11, below) had tried `^.*@taku\.ie$` as if it were
    one, so login kept failing with a generic `403 Forbidden` even after
    Google sign-in succeeded. Fixed by using the actual flag for
    domain-wide access, `--email-domain=taku.ie`
    ([#29](https://github.com/conallob/homelab-apps/pull/29)).
  - The `unifi-api-key` ExternalSecret's `property: credential` — flagged
    unverified when written, since `getPowerState` now succeeds against the
    real controller, confirmed correct
    ([#33](https://github.com/conallob/homelab-apps/pull/33)).

## 2026-11-12

* Headlamp switched from its own dedicated Google OAuth client to the
  shared "Homelab SSO" one Argo CD's Dex and Tinkerbell's oauth2-proxy
  already use
  ([conallob/homelab-apps#27](https://github.com/conallob/homelab-apps/pull/27)).
* `tuppr`'s Talos target bumped again, to v1.14.6 — the second real upgrade
  after the manual v1.14.5 test the day before — and this time wired to
  update itself: the version moved from a bare string in
  `apps/tuppr/values.yaml` to the full `ghcr.io/siderolabs/talos` image
  (repository + tag), which `.github/dependabot.yml`'s new `helm` ecosystem
  entry watches, opening a PR on every new Talos release (major bumps
  ignored). The `TalosUpgrade` reads `spec.talos.version` from
  `talos.image.tag`; the image itself is never pulled, just a version
  marker Dependabot can parse
  ([conallob/homelab-apps#28](https://github.com/conallob/homelab-apps/pull/28)).

## 2026-11-11

* Argo CD gained Google sign-in through its bundled Dex
  ([conallob/homelab-apps#22](https://github.com/conallob/homelab-apps/pull/22))
  — the client this and every later SSO addition below ends up sharing.
* Headlamp (the cluster's web UI) gained its own Google OIDC login, with
  admins and taku.ie-domain read-only RBAC
  ([#16](https://github.com/conallob/homelab-apps/pull/16)), then
  cert-manager/Argo CD/Tinkerbell plugins, pinned to their one published
  version each rather than "latest"
  ([#21](https://github.com/conallob/homelab-apps/pull/21)).
* Tinkerbell's web UI gained a real hostname and Google sign-in,
  `tinkerbell.lab.taku.ie`, fronted by `oauth2-proxy` (not Dex — that's
  Argo CD's own bundled OIDC provider), reusing the same Google client as
  Argo CD above — renamed in 1Password from `argocd-google-oauth` to
  `homelab-sso-google-oauth` once it stopped being Argo CD-specific
  ([#23](https://github.com/conallob/homelab-apps/pull/23),
  [#25](https://github.com/conallob/homelab-apps/pull/25),
  [#26](https://github.com/conallob/homelab-apps/pull/26) pins the
  `oauth2-proxy` image). A `CiliumNetworkPolicy` closes the bypass this
  would otherwise leave open: without it, the raw Cilium LB VIP
  (`192.168.7.67:7080`) still served the UI completely unauthenticated
  even with the hostname gated. (The email-allowlist bug in this setup
  wasn't caught until 11-13, above.)
* Remote power control for the PoE-backed lab nodes started here: a small
  stdlib-only Python script (`node-power`) hitting the Unifi Network API
  directly to power-cycle/on/off `lab-node-1`..`6` via the Shack Switch's
  PoE ports
  ([#24](https://github.com/conallob/homelab-apps/pull/24)) — later
  replaced and wired into Tinkerbell as a real BMC (11-13, above).
* [`tuppr`](https://github.com/home-operations/tuppr) added to manage Talos
  OS upgrades declaratively — a single cluster-wide `TalosUpgrade`, no
  `nodeSelector` (only `lab-node-1`..`4` carry `lab.taku.ie/*` labels, so
  selecting on them would skip `lab-node-5`/`6`), no installer image
  configured (`tuppr` derives it from each node's own
  `machine.install.image` and runtime schematic), and no canary Rollout (a
  leader-elected, node-rebooting controller gains nothing from one)
  ([conallob/homelab-apps#18](https://github.com/conallob/homelab-apps/pull/18)).
  Initially targeted `v1.14.0`, corrected in review to `v1.14.4` — the
  version the nodes actually ran — so the upgrade stayed a no-op until
  deliberately bumped.
  - Also in that PR: an Argo CD health check
    (`bootstrap/argocd-cm-talosupgrade-health.yaml`, a Lua script mapping
    `TalosUpgrade` phases to Argo CD health — `Completed`→Healthy,
    `Failed`→Degraded, `MaintenanceWindow`→Suspended, else Progressing,
    guarded by `observedGeneration` so a fresh spec bump isn't shown as the
    previous run's result — applied by hand like the other `argocd-cm`
    settings), and a post-upgrade hook that labels each node
    `lab.taku.ie/talos-version` from its reported `osImage` once the
    upgrade finishes, via a dedicated ServiceAccount scoped to
    get/list/patch on nodes only. That label deliberately isn't set in
    machine config, which would pin a stale value as soon as the node
    upgrades.
  - `tuppr`'s Talos API access patch moved to control-plane nodes only —
    Talos rejects `kubernetesTalosAPIAccess` on workers outright, so the
    "apply to every node" instruction in the first pass was wrong
    (same PR, [#18](https://github.com/conallob/homelab-apps/pull/18)).
  - Tested for real: `talosVersion` bumped directly to `v1.14.5` on `main`
    to exercise an actual upgrade (not a no-op) end to end before trusting
    `tuppr` with anything automated.
* Tailscale's operator chart corrected to `1.104.4`, the newest version
  actually published; `1.104.5` was a git tag with no chart behind it,
  which had been silently failing `helm dependency build` in Argo CD
  ([#20](https://github.com/conallob/homelab-apps/pull/20)).

## 2026-11-10

* Headlamp added as an app
  ([conallob/homelab-apps#14](https://github.com/conallob/homelab-apps/pull/14)),
  then corrected to chart version `0.46.0` once `0.30.0` turned out not to
  exist in the chart repo at all
  ([#15](https://github.com/conallob/homelab-apps/pull/15)).
* Tailscale operator added as an app
  ([#12](https://github.com/conallob/homelab-apps/pull/12)), chart bumped
  toward `1.104.5` ([#17](https://github.com/conallob/homelab-apps/pull/17))
  — the version that turned out unpublished and was rolled back the next
  day (above).
* Added `cfg/talos/patch-logging.yaml` so Talos's own service logs
  (machined, kubelet, containerd) reach GCP Cloud Logging: nodes send
  `json_lines` over TCP to `127.0.0.1:6170`, where the vector DaemonSet in
  [conallob/homelab-apps#11](https://github.com/conallob/homelab-apps/pull/11)
  listens on the host network (loopback only, so nothing is exposed
  off-node) and forwards them alongside container logs
  ([#8](https://github.com/conallob/homelab/pull/8)). Apply with
  `talosctl patch mc --nodes <ip> --patch @cfg/talos/patch-logging.yaml`
  once vector is running, since nothing listens on that port before then
  (Talos retries, so the order isn't critical).

## 2026-11-09

* Stood up External Secrets Operator (ESO) + a self-hosted 1Password Connect
  server in `homelab-apps`, backed by the `Homelab` vault on
  `taku-ie.1password.com` — see
  [conallob/homelab-apps#6](https://github.com/conallob/homelab-apps/pull/6)
  and [conallob/homelab-apps#7](https://github.com/conallob/homelab-apps/pull/7).
  cert-manager's `cloudflare-api-token` Secret now syncs from 1Password via
  an `ExternalSecret` instead of a hand-run `kubectl create secret`, as the
  first real consumer.
* Separately, audited the Cloudflare account for every CNAME pointing at
  `metis.asclepian.ie` (7 found, across `asclepian.ie`, `conall.net`, and
  `taku.ie`) ahead of migrating that VM's vhosts elsewhere, and deleted 3
  confirmed-dead CNAMEs turned up by the same sweep (`nagios2`/`nagios3`
  .asclepian.ie, `download.infocad.ie`).
* **The real debugging story:** the `onepassword-connect` Deployment sat in
  `ContainerCreating` for 21+ hours, always citing a missing Secret named
  `op-credentials` — the upstream chart's hardcoded default — never the
  `onepassword-connect` Secret our `values.yaml` was supposed to select via
  `connect.credentialsName`. Row of dead ends before the real cause:
  - First suspected the hand-created bootstrap Secret had the wrong name or
    field key (it didn't — confirmed correct both times).
  - Then suspected Argo CD sync staleness or an Argo Rollouts field-manager
    fight over the Deployment's pod spec (ruled out: `--show-managed-fields`
    showed only `argocd-controller` and `kube-controller-manager` touching
    the object; a `workloadRef` Rollout doesn't even carry its own
    `spec.template`, so it was never in the running).
  - **Actual cause, found only once `get.helm.sh` was allowed through this
    session's egress filter and a real `helm template` became possible**:
    `--set connect.credentialsName=x` had *zero* effect on the rendered
    manifest — proof the override path itself was wrong, not a sync issue.
    Dumping the fully-merged `.Values` via a throwaway debug template
    revealed why: the upstream `connect-helm-charts` "connect" subchart's
    *own* `values.yaml` namespaces its Connect-server config under a
    top-level `connect:` key (sibling to its `operator:` key, for the
    optional Kubernetes Operator). Since our dependency alias is *also*
    `connect`, the real override path from our parent chart is
    `connect.connect.credentialsName` — ours was one level too shallow and
    silently landed next to the real default instead of overriding it.
  - Lesson: when a Helm subchart override appears to do nothing, don't trust
    static reading of the subchart's templates alone — `helm template --set
    <path>=<sentinel>` against the *real* fetched chart is the fastest way
    to prove whether a values path is even reaching the template, before
    chasing GitOps-layer explanations (sync lag, controller conflicts) that
    turned out to be red herrings here.
  - Also discovered along the way: `1Password/connect-helm` (the chart repo
    URL used throughout 1Password's own docs search results) no longer
    exists — the project renamed to `1Password/connect-helm-charts`
    sometime before this session, with the chart now at `charts/connect`.
* Fixed in
  [conallob/homelab-apps#7](https://github.com/conallob/homelab-apps/pull/7);
  confirmed working end-to-end after merge:
  `kubectl get clustersecretstore onepassword -n external-secrets` → `Valid`
  / `Ready: True`, and
  `kubectl -n cert-manager get externalsecret cloudflare-api-token` →
  `SecretSynced` / `Ready: True`.
* Added `apps/node-exporter` (DaemonSet) and `apps/kube-state-metrics` to
  `homelab-apps` — see
  [conallob/homelab-apps#8](https://github.com/conallob/homelab-apps/pull/8).
  `node-exporter`'s image tag is pinned explicitly (`image.tag`), rather
  than left to default to `v<Chart.AppVersion>`, so the binary version
  doesn't silently drift on every chart bump.
* `node-exporter`'s DaemonSet sat at `DESIRED: 4, CURRENT: 0` for hours —
  never actually creating a single pod. Root cause: the cluster enforces
  Pod Security Admission `baseline` by default, which forbids
  `hostNetwork`/`hostPID`/hostPath volumes/hostPort, all of which
  `node_exporter` legitimately needs. Fixed by labeling the namespace
  `pod-security.kubernetes.io/enforce: privileged` explicitly — the
  standard Kubernetes mechanism for opting one namespace out of a
  cluster-wide default, rather than weakening it globally. See
  [conallob/homelab-apps#9](https://github.com/conallob/homelab-apps/pull/9).
  This pattern (PSA `baseline` silently blocking a legitimately
  privileged workload, with no pods — not even failing ones — to
  `kubectl describe`) is worth remembering for the next host-level
  exporter or agent added to this cluster.
* Rewrote Tinkerbell end to end — twice. First pass
  ([conallob/homelab#5](https://github.com/conallob/homelab/pull/5)) fixed
  three real bugs sitting in the previously-committed, never-actually-used
  `cfg/tinkerbell/{values,hardware}.yaml`: a `nodeSelector` pinned to a
  node name from a previous cluster generation, a MAC reassigned to a
  different node after the 2026-09 blade swap (`HARDWARE.md` had already
  documented the swap; the Tinkerbell config just never got updated to
  match), and a `Hardware` entry duplicating both the `metadata.name` and
  `mac` of another — copy-paste damage. Also migrated off the deprecated
  per-component `stack` chart to the current unified `tinkerbell` chart
  (v0.25.0), configured `proxy` DHCP mode (the Unifi router keeps owning
  real leases; Tinkerbell only supplies PXE boot options as a second
  responder), and pinned smee to `lab-node-1` via `nodeSelector` — its
  macvlan DHCP listener needs to be on the CM4s' L2 segment, since a
  Cilium-announced LoadBalancer Service can't deliver raw broadcast DHCP
  traffic into a pod the way it can unicast traffic to a VIP. Verified
  every one of these by actually cloning `tinkerbell/tinkerbell` and
  running `helm template` against the real chart, not by reading the
  values schema and guessing — caught the chart's default `kube-vip`
  `loadBalancerClass` (this cluster uses Cilium's LB-IPAM, no kube-vip
  installed) and the `artifactsFileServer` requirement for HookOS (unused
  here — every node chainloads straight to Talos via its own `Hardware`
  object) this way.
* Second pass: moved Tinkerbell again, this time from a manual
  `helm install` documented in this repo into `homelab-apps` as
  `apps/tinkerbell`, once it became clear nothing was actually running
  that install command — Argo CD had no idea Tinkerbell was supposed to
  exist. See
  [conallob/homelab-apps#10](https://github.com/conallob/homelab-apps/pull/10)
  and [conallob/homelab#6](https://github.com/conallob/homelab/pull/6) (the
  cleanup removing the now-duplicate `cfg/tinkerbell/` from this repo).
  Rendering the real chart again caught a second PSA `baseline` rejection,
  same shape as `node-exporter`'s: Tinkerbell's Deployment runs
  `hostPID: true` plus a `privileged: true` init container (for the same
  macvlan setup), needing the identical namespace-level `privileged`
  exemption.
* Also added `Hardware` objects for the 3 CM5 control-plane nodes
  (`ctrl-1`..`ctrl-3`, `192.168.6.200`–`.202`), but with `allowPXE: false`
  and no `netboot.ipxe.url` — CM5 is a different SoC (BCM2712 vs the CM4s'
  BCM2711) and CM5/Pi5 Talos support was shelved as too buggy elsewhere
  this session (unresolved GRUB→kernel hang); there's no validated image
  to point them at yet. While wiring these up, caught a real Helm
  templating bug of our own: `{{ .allowPXE | default true }}` silently
  turned every `false` back into `true`, because Sprig's `default` treats
  Go's bool zero-value as "empty" and substitutes over it. All three
  `ctrl-*` entries rendered `allowPXE: true` on the first pass despite
  `false` being set in the data. Fixed by setting the field explicitly on
  every entry instead of relying on a fallback — worth remembering
  whenever a Helm template takes a boolean value with a `default`.

## 2026-11-07

* All nodes back to `Ready` after the flannel → Cilium migration. Root cause:
  Cilium 1.20.3 was Helm-installed on 2026-10-21 with no values, so agents
  requested `SYS_MODULE` (dropped by Talos) and, once kube-proxy was removed,
  couldn't reach the API server via `10.96.0.1`. `lab-node-1`/`lab-node-2`
  only looked `Ready` because of a stale `10-flannel.conflist`.
* Fix: removed `KubeFlannelCNIConfig` and disabled `KubeProxyConfig` in the
  Talos config (`cilium-patch.yaml`), deleted the `kube-proxy`/flannel
  objects, installed Gateway API v1.6.3 CRDs, and upgraded Cilium with
  `cilium-values.yaml` (KubePrism, kube-proxy replacement, Talos caps).
* Removed the ghost control-plane node `talos-rk5-3nq` (not an etcd member).
* Lab VLAN widened to `192.168.6.0/23`; `192.168.7.0/24` is now the Cilium
  LoadBalancer VIP netblock, announced via L2 on `end0`. See
  `decisions/002-cilium-l2-vips.md`.

## 2026-09-19

* Root-caused the CM4 boot hang first seen on `lab-node-1`, `lab-node-3`, and
  `lab-node-5`: GRUB prints `Booting 'A - Talos v1.14.0'` then goes
  completely silent (no kernel output at all), followed eventually by a full
  firmware-stage reset — the same visible symptom the CM5 GRUB->kernel hang
  had, but a different, now-confirmed root cause for CM4.
* Cause: the Image Factory schematic in use
  (`9c17e26911d4ad2c1899ed4dc9f1e99753ce47cbd1d154898c8e3aae3b347e4f`) set
  `extraKernelArgs: console=ttyS0,115200` — `ttyS0` (the BCM mini-UART) is
  the wrong console device on these ComputeBlade CM4 boards. Firmware/U-Boot/
  GRUB output all worked fine (they use their own console routing,
  independent of the Linux `console=` kernel arg), so the GRUB menu
  rendering correctly proved the UART wire/baud rate were fine — it just
  didn't prove the *kernel's* console matched. Once the kernel took over
  UART ownership its output never reached the wire, looking exactly like a
  dead hang.
* Fix: switch to `console=ttyAMA0,115200` (the PL011 UART). New working
  schematic: `6b700850e84fbbaa67e3558d1d8599f336f36eb063b3a3763c97f7bc7b07a760`
  (`extraKernelArgs: [console=ttyAMA0,115200, console=tty1]`, otherwise
  identical — stock `rpi_generic` overlay, Talos v1.14.0). Confirmed working
  on two boards, both reaching maintenance mode and becoming network
  reachable.
* Note: the `bcmgenet ... Link is Down` message seen right after boot is a
  **red herring**, not a fault — normal ~4-11s autonegotiation delay before
  `Link is Up` appears.
* Useful debug technique found along the way: at the GRUB menu, press `e` to
  edit the boot entry's `linux` line and change kernel args live, then
  Ctrl+X to boot — a fully reversible one-boot-only test (GRUB reloads its
  saved config next boot) that let the fix be validated on a second board
  without reflashing anything.
* Constraint driving the next step: only `lab-node-1` (ComputeBlade **Dev**
  board) has rpiboot/nRPIBOOT jumper logic for easy reflashing.
  `lab-node-2` through `lab-node-6` are ComputeBlade **Basic** boards, making
  physical reflashing far more tedious. Planned workaround instead of
  reflashing all 6: build an 8-port UART console server (using the existing
  Waveshare USB-to-8CH TTL Adaptor), GRUB-edit each Basic board's console arg
  to reach maintenance mode, then push a machine config via
  `talosctl apply-config` containing
  `machine.install.extraKernelArgs: [console=ttyAMA0,115200]` — since
  `apply-config` against a maintenance-mode node runs Talos's *initial*
  install, this bakes the fix into that node's own GRUB config on disk from
  the first install, with no reflash and no repeated manual edits needed.
* Checked whether Talos v1.14.0 fixes anything CM5/Pi5-relevant while
  investigating: no — the only CM5/Pi5-adjacent activity is in unreleased
  `siderolabs/pkgs` commits (`BCM2712_MIP` kernel config, macb EEE/TX-stall),
  which the (now-shelved) custom kernel pipeline bypassed anyway via the
  Raspberry Pi vendor kernel.
* Considered whether this same `console=ttyAMA0` fix might also resolve the
  still-unresolved CM5 GRUB->kernel hang — checked, and no: the CM5-facing
  build already defaulted to `console=ttyAMA0,115200`
  (`talos-rpi-builder`'s Makefile `EXTRA_KERNEL_ARGS` default), so the CM5
  hang has a different, still-unknown root cause. CM5/Pi5 work remains
  shelved.

## 2026-09-12

* Shelved CM5/Pi5 support in `talos-rpi-builder` after an unresolved GRUB→kernel
  silent reboot loop persisted across multiple fixes — see
  [decisions/001-cm5-shelved-image-factory.md](decisions/001-cm5-shelved-image-factory.md)
* Pivoted CM4 provisioning to Talos's official Image Factory
  (factory.talos.dev) instead of the custom build pipeline
* Bumped `talos-rpi-builder` to Talos v1.14.0 (three merged PRs fixing real
  upstream breakage: `hack/modules-arm64.txt` regen, a new strict `depmod`
  check requiring `/boot/System.map`, and two Pi-irrelevant modules
  (`hibmc-drm.ko`, `panfrost.ko`) that became fatal under the stricter check)
* Flashed the resulting v1.14.0 image to a CM4 (eMMC and NVMe) and hit a UART
  boot failure — RPi boot ROM reported `start4.elf`/`config.txt` "not found"
  on the eMMC's EFI partition despite the files being verified present when
  mounted on macOS; root cause not yet confirmed, see BAREMETAL.md
* Designed (not yet applied) a fleet-wide EEPROM `boot.conf` for the planned
  7-node cluster: `BOOT_ORDER=0xf261`, with node role expressed by which
  device carries a bootable Talos partition rather than by boot order —
  workers boot Talos from eMMC/SD (NVMe left blank for Longhorn/CSI storage),
  control-plane boots Talos from NVMe (eMMC left blank)

## 2026-04-28

* Reflashed talos onto every CM5 and CM4
* CM5 nodes are booting fine, CM4 nodes however appear to be stuck in a reboot loop
* Followed https://docs.siderolabs.com/talos/v1.13/getting-started/getting-started
  to create a new talos kubnernetes cluster

## 2026-04-27

* Forked https://github.com/talos-rpi5/talos-builder to create a Talos v1.12.x
  install image for the RPi 5
* Eventually got https://github.com/conallob/talos-builder/ building a v1.12.7
  image, which required a few iterations after running into boot issues
* Discovered Talos v1.13.0 was released today, and has official support for the RPi 5
* Nope, maybe not. v1.13.0 doesn't boot on the CM5s, 
* Let Claude run the `talosctl` steps to bootstrap the cluster. It went crazy and
  I had to reflash every CM4 and CM5 by hand


## 2025-11-23

* 3x CM5 with 16GB RAM + 64GB eMMC Flashed with Talos v.11.3

## 2025-11-06

* Upgraded all 7 nodes to Talos v1.11.5

## 2025-10-07

* Cilium CNI installed
* ArgoCD installed per https://argo-cd.readthedocs.io/en/stable/#quick-start
* Longhorn CSI installed per https://longhorn.io/docs/1.10.0/deploy/install/install-with-kubectl/

## 2025-10-06

* ComputeBlade CM4s erased and re-imaged with Talos
* Kubernetes cluster bootstrapped

## 2024-09-03

* Realised that ConsolePi image installer is 32-bit Raspberry Pi OS, causes issues pulling docker images

* Reinstall console server with vanilla Raspberry Pi OS + [ser2net](https://github.com/cminyard/ser2net)

## 2024-09-02

* Decided to move to a container based PXE install solution, instead of splitting config across Unifi DHCP configuration & TFTP server

* Researched [matchbox](https://matchbox.psdn.io/), which looks interesting, but is quite clunky around the edges to install
