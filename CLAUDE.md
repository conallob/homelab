---
tags:
  - homelab
  - learning
---
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Bare-metal Kubernetes homelab running **Talos Linux** on Raspberry Pi Compute Modules. Seven nodes, all ARM64: 3 control planes (`lab-ctrl-1..3`, CM5) + 4 workers (`lab-node-1..4`, CM4).

See `cfg/talos/CLAUDE.md` for detailed Talos operational commands and architecture.

## Directory Structure

```
cfg/
  talos/          # Live Talos machine configs + talosctl client config + Cilium config (see cfg/talos/CLAUDE.md)
    nodes/        # Per-node patches: lab.taku.ie/ hardware-flavour labels (see docs/HARDWARE.md)
    20260919/     # Vestigial previous-generation configs and patches
  dnsmasq.conf    # Vestigial: DHCP/TFTP config for the retired direct-PXE path (the console server no longer runs it)
  compute-blade.ipxe  # Vestigial: iPXE boot menu for that path; fetches Talos from factory.talos.dev
docs/
  HARDWARE.md     # Node inventory: MAC addresses, IPs, physical hardware specs
  SOFTWARE.md     # Console server (ser2net for node UARTs; the old dnsmasq setup is kept for history)
  BAREMETAL.md    # Provisioning history: what worked, what failed, and why
  BOOTSTRAPPING.md # Step-by-step cluster bootstrap procedure
  decisions/      # ADR-style records for key architectural choices
```

## Key Tools

- `talosctl` — manage Talos nodes; set `TALOSCONFIG=cfg/talos/talosconfig`
  - Control-plane nodes are schedulable (`cfg/talos/patch-controlplane-scheduling.yaml`), so the lab can scale down to just the control plane
  - `controlplane.yaml`, `worker.yaml` and `talosconfig` hold cluster secrets: they are gitignored and stored in the 1Password vault `Homelab` as `talos/<generation>/<file>`
- `bin/op-vault` — add, update and fetch gitignored sensitive files in the `Homelab` vault, e.g. `bin/op-vault get talos/20260920/talosconfig cfg/talos/talosconfig`
- `kubectl` — Kubernetes cluster management
- `bin/upgrade-talos-worker.sh <version> <node> <ip>` — upgrade one worker (`lab-node-1..4`) by hand with its own factory schematic, Longhorn-aware: dry run with `-n`; for version bumps `tuppr` does not handle (see its header and `docs/CHANGELOG.md` 2026-12-26)
- `helm` — deploys Cilium CNI
- `rpiboot` — flash eMMC on CM4 via USB (see `docs/BOOTSTRAPPING.md`)

## Tinkerbell

Tinkerbell is Argo CD-managed, not a manual `helm install` from this repo —
see `apps/tinkerbell` in [homelab-apps](https://github.com/conallob/homelab-apps)
for its chart, values, `Hardware` objects, and the reasoning behind each
(`proxy` DHCP mode alongside the Unifi router, smee pinned to `lab-ctrl-3`
for its macvlan listener, the `192.168.7.67` Cilium LB VIP). Node inventory
(MACs, Unifi-reserved IPs) still lives here in `docs/HARDWARE.md`; update
both if a reservation or a board swaps blades.

## Cilium

Cilium is the CNI, installed via Helm with kube-proxy replacement (Talos runs with `cluster.network.cni.name: none` and kube-proxy disabled). It reaches the API server via KubePrism on `localhost:7445`. LoadBalancer Services get VIPs from `192.168.7.0/24` via L2 announcements on `end0` (see `docs/decisions/002-cilium-l2-vips.md`).

```bash
# Upgrade Cilium (values drop SYS_MODULE, which Talos forbids)
helm upgrade cilium cilium/cilium --version 1.20.3 -n kube-system \
  -f cfg/talos/cilium-values.yaml

# VIP pool + L2 announcement policy
kubectl apply -f cfg/talos/cilium-lb.yaml
```

## Network Layout

| Purpose | IP / Range |
|---------|-----------|
| Lab subnet | `192.168.6.0/23` (domain: `lab.taku.ie`) |
| DHCP range | `192.168.6.100–192.168.6.230` |
| Talos-managed VIPs (L2, assigned by hand) | `192.168.6.2–192.168.6.99` |
| Kubernetes API VIP | `192.168.6.6` (`api.lab.taku.ie`, `k8s.lab.taku.ie`), the cluster endpoint on every node (`lab-node-1` was the old endpoint, `192.168.6.101`, until it was retired from the control plane on 2026-12-11); see `docs/decisions/004-kubernetes-api-vip.md` |
| Console server (`ser2net` only; no DHCP/TFTP) | `192.168.6.254` |
| lab-gateway (`*.lab.taku.ie`) | `192.168.7.1` |
| Cloudprober LoadBalancer (HTTP 9313, gRPC 9314) | `192.168.7.2` |
| Tinkerbell LoadBalancer | `192.168.7.67` |
| Cilium LoadBalancer VIPs (L2) | `192.168.7.1–192.168.7.254` |

Talos VIPs (`Layer2VIPConfig`, e.g. the Kubernetes API) are not allocated
automatically like Cilium's: pick an unused address in `192.168.6.2–192.168.6.99`,
which is outside DHCP and outside Cilium's pool, and add it to the table above.
Use such a VIP for the Kubernetes API only, never as a `talosctl` endpoint: it
depends on etcd. Node addresses are conventionally `.101` onwards for workers and
`.201` onwards for control planes (Unifi reservations).

VIP allocation: each Service gets its own VIP, the lowest free address in
`192.168.7.0/24`, unless the last octet can carry the protocol's well-known port
as a mnemonic (`.67` for Tinkerbell's PXE/TFTP). Keep this table current when
one is allocated. Cilium sharing keys can't put two Services on one VIP here:
they aren't supported together with L2 announcements.

VLAN 5 is used for the lab network on the Unifi switch.

## Provisioning Flow

Tinkerbell is the provisioning path (see `docs/decisions/000-provisioning.md` for rationale and its 2026-12-16 update):

1. **Tinkerbell (current):** smee in-cluster, in `proxy` DHCP mode alongside the Unifi router, handles DHCP/iPXE for new nodes, referencing the `Hardware` objects in [homelab-apps](https://github.com/conallob/homelab-apps)'s `apps/tinkerbell`. It runs on the node labelled `lab.taku.ie/tinkerbell-smee: "true"` (`lab-ctrl-3`). PXE-booting a real CM4 or CM5 through it has not been verified yet, and CM5 netboot still fails in the EEPROM stage (`NETBOOT init failed`, see `docs/CHANGELOG.md` 2026-11-28).
2. **Direct PXE (retired 2026-12-16):** dnsmasq on the console server → `cfg/compute-blade.ipxe` → Talos kernel from `factory.talos.dev` → `talosctl apply-config`. The console server is being reinstalled to serve `ser2net` only (the UARTs of each node), so nothing serves this path. `cfg/dnsmasq.conf` and `cfg/compute-blade.ipxe` are kept for history.

## EEPROM Boot Order

The CM5 control planes use `BOOT_ORDER=0xf162` — network/PXE first (`2`), then NVMe (`6`), then SD/eMMC (`1`), then restart (`f`) — and boot from their NVMe (`boot-mode` reads `0x6`; the eMMC is deliberately blank). Source: `docs/CHANGELOG.md` 2026-11-28 and the 2026-12-16 lab-ctrl-2 check. The CM4 workers boot from eMMC (`boot-mode` `0x1` on `lab-node-1`, 2026-12-17); their exact `BOOT_ORDER` has not been read.

Key codes: `1` = SD/eMMC, `2` = network/PXE, `4` = USB, `6` = NVMe PCIe, `f` = restart. Note: `1` covers both SD card and eMMC (firmware tries eMMC when no SD card is present). `6` is NVMe, **not** eMMC.

Boot config files: `~/Documents/GitHub/usbboot/recovery/boot.conf` (CM4) and `~/Documents/GitHub/usbboot/recovery5/boot.conf` (CM5). After editing, regenerate the `.bin` with `./update-pieeprom.sh` before flashing.

## Modifying iPXE / dnsmasq

Retired with the direct-PXE path (see "Provisioning Flow"); the files are kept for history and nothing deploys them. If the path is
ever revived: `cfg/compute-blade.ipxe` takes its `TALOS_VERSION` variable at the top, and `cfg/dnsmasq.conf` runs inside a podman
container (see `docs/SOFTWARE.md`). Changes to smee itself are made in `apps/tinkerbell` in homelab-apps.

## Keeping docs current

Update `docs/CHANGELOG.md` as part of the work, not as an afterthought the
user has to ask for separately — add a dated entry (newest at the top,
`## YYYY-MM-DD`, the date the change actually merged/happened) whenever you:

- Ship a notable change here or in [homelab-apps](https://github.com/conallob/homelab-apps)
  that isn't purely cosmetic.
- Hit a real bug, not just something caught in review — what broke, the
  actual root cause (not just the symptom), and the fix. These are worth
  more than the feature list: see existing entries for the level of detail
  (e.g. the `onepassword-connect` Helm-subchart-nesting entry, or the Rufio
  HMAC-header-scheme one) — trace the real cause, don't guess at one.
- Make an architectural or naming decision with a tradeoff (e.g. splitting
  a resource across two apps/namespaces because of a same-namespace
  constraint) — note *why*, not just *what*.

Link PRs with `[owner/repo#N](url)` the first time a repo is mentioned in an
entry, then bare `[#N](url)` for the same repo afterwards. If a change spans
`homelab-apps` and this repo (or another, like a standalone tool pulled in
as a dependency), the entry belongs here regardless of which repo most of
the diff landed in — this is the one place the whole lab's history is
legible in one scroll.

Also update `docs/HARDWARE.md`, `docs/decisions/`, or this file itself when
the change actually affects what they describe (a port mapping, a network
range, a provisioning path) — the changelog entry doesn't substitute for
keeping the living docs accurate.
