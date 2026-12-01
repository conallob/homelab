---
tags:
  - homelab
  - learning
  - kubernetes
  - talos
  - raspberrypi
---
# Longhorn as the Cluster's CSI

## Context

Nothing in the cluster provided persistent storage: every app needing
state (so far, none did) would have had to use `hostPath` or an
`emptyDir`. Only `lab-node-2` and `lab-node-3` have a real 1TB NVMe (`talosctl
get disks`); `lab-node-1` has a much smaller 128GB NVMe, `lab-node-4` has
none, and `lab-node-5`/`lab-node-6`/the `lab-ctrl-<N>` CM5 boards' NVMe
status isn't established yet. Whatever CSI is chosen has to live with
storage on only two of the (eventually) nine-ish nodes.

## Options

1. **Longhorn** — distributed block storage, replicates volumes across
   nodes, runs fine on ARM64, backed by a disk/partition per node rather
   than needing a SAN. The project most homelab Talos setups reach for.
2. **OpenEBS (Mayastor or LocalPV)** — Mayastor needs NVMe-oF and hugepages,
   more than this hardware/network needs; LocalPV is just a hostPath
   wrapper, no replication.
3. **Rook/Ceph** — much heavier (OSDs, mons, mgr) for a 2-storage-node
   cluster this size; built for a larger node count.

## Decision

Longhorn (option 1), added as `apps/longhorn` in
[homelab-apps](https://github.com/conallob/homelab-apps).

* **Storage nodes are selected by hardware label, not hostname.**
  `lab-node-2` and `lab-node-3` already carry `lab.taku.ie/nvme: 1tb` in
  their `cfg/talos/nodes/<node>.yaml` files; those same two files now also
  carry `node.longhorn.io/create-default-disk: "true"` (Longhorn's own
  required marker label). `apps/longhorn`'s
  `defaultSettings.createDefaultDiskLabeledNodes: true` then picks up
  exactly those nodes — nothing in `homelab-apps` lists a node by name, and
  a future node that's labeled `lab.taku.ie/nvme: 1tb` only needs the same
  marker label added alongside it here, not a chart change.
* **Each node's NVMe is shared between `EPHEMERAL` and Longhorn**, not
  dedicated outright: `cfg/talos/patch-ephemeral-nvme.yaml` already claims
  the NVMe for `EPHEMERAL` (`minSize: 20GiB`, no max) on nodes that boot
  from eMMC. `cfg/talos/patch-longhorn-nvme.yaml` adds a second `UserVolumeConfig`
  (`minSize: 100GiB`, no max) on the same disk, letting Talos's volume
  provisioner take whatever's left after `EPHEMERAL` instead of guessing a
  split. Talos auto-mounts it at `/var/mnt/longhorn` and auto-exposes that
  path to the kubelet and to pods' `hostPath` mounts (confirmed directly in
  `siderolabs/talos` source — `kubelet.go` already rbinds the whole
  `/var/mnt` tree), so no `machine.kubelet.extraMounts` patch is needed on
  top of this, unlike older Talos+Longhorn guides that predate that
  auto-exposure.
* **Default `StorageClass` replica count is 2, not Longhorn's usual 3** —
  only two nodes currently qualify for storage, so 3 replicas could never
  be satisfied and every volume would sit `Degraded` forever.
* Longhorn's manager/driver DaemonSets still run cluster-wide (no
  `nodeSelector` restricting them) — any node may need to attach a volume
  for a pod scheduled there, even one that stores no replicas itself. Only
  disk creation is restricted, via the label above.

## Consequences

* Applying `cfg/talos/patch-longhorn-nvme.yaml` to `lab-node-2`/`lab-node-3`
  only carves a *new* partition out of whatever's free on the NVMe after
  `EPHEMERAL` — it never touches or resizes the existing `EPHEMERAL`
  partition, so it's safe to apply even without first checking how much
  free space remains; it simply fails to provision (no data loss) if there's
  less than `minSize` free. Confirm it provisioned with
  `talosctl -n <ip> get volumestatus longhorn`.
* `lab-node-1`, `lab-node-4`, and any node without `lab.taku.ie/nvme: 1tb`
  run Longhorn's manager/driver pods but store no replicas — their eMMC
  is never used for volume data.
* Adding a third real storage node later (`lab-node-5`/`6`'s NVMe status is
  still unconfirmed, or any CM5 board with a suitable NVMe) is just: label
  it `lab.taku.ie/nvme: 1tb` (if true), add
  `node.longhorn.io/create-default-disk: "true"` next to it, and apply the
  same `UserVolumeConfig` patch. At that point the default `StorageClass`
  replica count should go back up to 3.
* No backup target (S3/NFS) is configured yet — Longhorn's own volume
  snapshots/backups are a separate follow-up, not covered here.
