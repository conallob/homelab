---
tags:
  - homelab
  - learning
---
# Homelab Hardware

## Talos Image Schematics

| **Node Type** | **Overlay** | **Schematic ID** | **Notes** |
|---------------|-------------|------------------|-----------|
| Raspberry Pi 5 | `rpi_5` | `74e4edb7eb35db8cc5815ca6e2183eded5fd855e904d973e6de64f503e1c02df` | `console=ttyAMA0,115200` |
| CM4 | `rpi_generic` | `4d3af2e8595753f0e4df3ee2c49a61f47188781fb21df7d02da09d79631f11f1` | `console=ttyAMA0,115200` + `console=tty1`, plus the `iscsi-tools` and `util-linux-tools` system extensions Longhorn needs — supersedes `6b700850e8...` below, whose `longhorn-manager` pods crashloop with `iscsiadm: No such file or directory` (see [CHANGELOG](CHANGELOG.md) 2026-12-01) |
| ~~CM4 (superseded)~~ | `rpi_generic` | ~~`6b700850e84fbbaa67e3558d1d8599f336f36eb063b3a3763c97f7bc7b07a760`~~ | `console=ttyAMA0,115200` + `console=tty1`, no system extensions — supersedes `9c17e269...` below, which hangs silently after GRUB (see [CHANGELOG](CHANGELOG.md) 2026-09-19) |
| ~~CM4 (superseded)~~ | `rpi_generic` | ~~`9c17e26911d4ad2c1899ed4dc9f1e99753ce47cbd1d154898c8e3aae3b347e4f`~~ | `console=ttyS0,115200` — **do not use**, hangs after "Booting Talos" on ComputeBlade CM4s (wrong UART device) |

## Current Configuration

* 1x [Unifi USW Pro Max 24](https://techspecs.ui.com/unifi/switching/usw-pro-max-24-poe)

* 6x [Raspberry Pi Compute Module 4 - CM4008032](https://www.raspberrypi.com/products/compute-module-4/?variant=raspberry-pi-cm4008032)

* 1x [ComputeBlade Dev](https://docs.computeblade.com/blade/)

* 5x [ComputeBlade Basic](https://docs.computeblade.com/blade/)
  
* 3x [ComputeBlade Smart Fan Units](https://docs.computeblade.com/fan-unit/)

* 1x [Raspberry Pi 4 Model B 8GB](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/) with a [Waveshare PoE Hat E](https://www.waveshare.com/wiki/PoE_HAT_(E))

* 6x [Pimoroni USB-UART Cables](https://shop.pimoroni.com/products/usb-to-uart-serial-console-cable?variant=288389664)

* 1x [Waveshare USB-to-8CH TTL Adaptor](https://www.waveshare.com/usb-to-8ch-tt.htm)

## Previous Configuration

* 4x [Raspberry Pi Compute Module 4 - CM4008032](https://www.raspberrypi.com/products/compute-module-4/?variant=raspberry-pi-cm4008032)

* 4x [Waveshare CM4-IO-BASE-B](https://www.waveshare.com/wiki/CM4-IO-BASE-B)

* 1x [Raspberry Pi 4 Model B 8GB](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/)

* 4x [Pimoroni USB-UART Cables](https://shop.pimoroni.com/products/usb-to-uart-serial-console-cable?variant=288389664)

* 1x [Waveshare USB-to-8CH TTL Adaptor](https://www.waveshare.com/usb-to-8ch-tt.htm)

* 5x [100/1000 PoE to USB-C PoE Adapters](https://www.aliexpress.com/item/1005005653835652.html?spm=a2g0o.order_list.order_list_main.5.56ec18029lfC09)

## Deployment Details

| **Node**   | **Switch Port** | **MAC Address**     | **Board**     | **Compute Module** |
|------------|-----------------|---------------------|-------------------------------|-------------------|
| lab-node-1 | Port 1          | `d8:3a:dd:9f:54:db`	| Compute Blade v1 MK4 - Dev   | CM4008032         |
| lab-node-2 | Port 2          | `d8:3a:dd:9f:51:5e`  | Compute Blade v1 MK4 - Basic | CM4008032         |
| lab-node-3 | Port 3          | `d8:3a:dd:9f:51:bd`	| Compute Blade v1 MK4 - Basic | CM4008032         |
| lab-node-4 | Port 4          | `d8:3a:dd:9f:50:fc`	| Compute Blade v1 MK4 - Basic | CM4008032         |
| lab-node-5 | Port 5          | `d8:3a:dd:9f:50:45`  | Compute Blade v1 MK4 - Basic | CM4008032         |
| lab-node-6 | Port 6          | `d8:3a:dd:9f:54:0e`  | Compute Blade v1 MK4 - Basic | CM4008032         |

The MAC belongs to the CM4 module, not the blade. During the 2026-09 mass reflash, the CM4s from port 3 and port 5 swapped blades: `51:bd` now runs as `lab-node-3` (192.168.6.103). Ports 5 and 6 swapped again since (confirmed live in the Unifi controller: the board at port 5 self-reports hostname `lab-node-6`): `50:45` now runs as `lab-node-5` (192.168.6.105), `54:0e` as `lab-node-6` (192.168.6.106).

This is the "Shack Switch" (MAC `0c:ea:14:64:fb:8f`) — the **Switch Port** column above is also the PoE port each node's remote power control uses: `lab-node-<N>` → port `<N>`, via [conallob/unifi-power-controller](https://github.com/conallob/unifi-power-controller), deployed as `apps/unifi-power-controller` in [homelab-apps](https://github.com/conallob/homelab-apps) and registered as each node's Tinkerbell BMC (see [CHANGELOG](CHANGELOG.md) 2026-11-13). Keep this table and that project's `nodes:` config in sync if a port mapping ever changes.
| lab-ctrl-1 | Workshop Switch (port not recorded) | `88:a2:9e:51:a3:0a`  | Compute Blade - Dev          | CM5016064         |
| lab-ctrl-2 | Shack Switch port 7 | `88:a2:9e:51:9c:76`  | Compute Blade - Dev          | CM5016064         |
| lab-ctrl-3 | Workshop Switch port 18 | `88:a2:9e:51:a1:c7`  | Compute Blade - Dev          | CM5016064         |
| ctrl-plane-temp |            |                      | Raspberry Pi 5 Model B 8GB   | RPi5 (temporary)  |

`lab-ctrl-2` is on the same "Shack Switch" as the CM4 `lab-node-<N>`s above, port 7. `lab-ctrl-3` is on a different physical switch -- the "Workshop Switch" -- but both are on the same VLAN 5 lab network (192.168.6.0/23), so no IP/config changes follow from either; these are purely physical-inventory notes. Both now have PoE/remote-power control via [conallob/unifi-power-controller](https://github.com/conallob/unifi-power-controller) (Shack Switch port 7 for `lab-ctrl-2`, Workshop Switch port 18 for `lab-ctrl-3`); `lab-ctrl-1` doesn't yet, no switch port mapped for it until it's physically connected.

The CM5 MACs above were corrected on 2026-11-27: they had been rotated by one (`9c:76` listed as `lab-ctrl-1`, `a1:c7` as `lab-ctrl-2`, `a3:0a` as `lab-ctrl-3`). A CM5's bootloader screen prints its own MAC, so the JetKVM captures settled it: the board on `jetkvm-homelab-ctrl-2` is `88:a2:9e:51:9c:76` (serial `345303e0`, leased `192.168.6.202`) and the one on `jetkvm-homelab-ctrl-3` is `88:a2:9e:51:a1:c7` (serial `8e2a50d3`, leased `192.168.6.203`). `88:a2:9e:51:a3:0a` is `lab-ctrl-1`: first inferred by elimination (the one CM5 MAC never seen on the wire), then confirmed on 2026-12-03 when the board booted into Talos maintenance mode at `192.168.6.201` and `talosctl get links --insecure` reported `end0` as `88:a2:9e:51:a3:0a`. `lab-ctrl-1` was moved to a new Compute Blade dev board on 2026-12-15 and kept `88:a2:9e:51:a3:0a` and `192.168.6.201`, so no reservation or `Hardware` change followed. If a board is ever swapped, re-read its MAC from that screen rather than from a label or a DHCP lease. Keep this table, the Unifi reservations and `apps/tinkerbell`'s `Hardware` objects in [homelab-apps](https://github.com/conallob/homelab-apps) in sync.

All nodes are named `lab-{{role}}-N`, where `{{role}}` is `ctrl` or `node` and N is the 1-indexed number -- `ctrl-plane-1/2/3` and `ctrl-1/2/3` were the pre-rename names for `lab-ctrl-1/2/3` (see [CHANGELOG](CHANGELOG.md)).

## Node Labels

Each node carries hardware-flavour labels under the `lab.taku.ie/` prefix, set by its patch in `cfg/talos/nodes/<node>.yaml` and applied with `talosctl -n <ip> patch mc --patch @cfg/talos/nodes/<node>.yaml` (no reboot needed). Select by flavour, e.g. `kubectl get nodes -l lab.taku.ie/nvme!=none`.

| **Node**   | `soc` | `ram` | `emmc` | `nvme` | `baseboard`          | `baseboard-manufacturer` | `uart-console` | `kvm-hostname`            | `tinkerbell-smee` |
|------------|-------|-------|--------|--------|----------------------|--------------------------|----------------|---------------------------|--------------------|
| lab-node-1 | `cm4` | `8gb` | `32gb` | `1tb`  | `computeblade-dev`   | `uptime-labs`            | `false`        | `none`                    | `false`            |
| lab-node-2 | `cm4` | `8gb` | `32gb` | `1tb`  | `computeblade-basic` | `uptime-labs`            | `false`        | `none`                    | `false`            |
| lab-node-3 | `cm4` | `8gb` | `32gb` | `1tb`  | `computeblade-basic` | `uptime-labs`            | `false`        | `none`                    | `false`            |
| lab-node-4 | `cm4` | `8gb` | `32gb` | `none` | `computeblade-basic` | `uptime-labs`            | `false`        | `none`                    | `false`            |
| lab-ctrl-1 | `cm5` | `16gb` | `64gb` | `128gb`| `computeblade-dev`   | `uptime-labs`            | `false`        | `jetkvm-homelab-ctrl-1`   | `false`            |
| lab-ctrl-2 | `cm5` | `16gb` | `64gb` | `128gb`| `computeblade-dev`   | `uptime-labs`            | `false`        | `jetkvm-homelab-ctrl-2`   | `false`            |
| lab-ctrl-3 | `cm5` | `16gb` | `64gb` | `128gb`| `computeblade-dev`   | `uptime-labs`            | `false`        | `jetkvm-homelab-ctrl-3`   | `true`             |

Values are measured from each node (`talosctl get disks`, `memorymodules`), except `uart-console`, `kvm-hostname` and
`tinkerbell-smee`, which track out-of-band connectivity and workload placement rather than hardware: `uart-console` is
`false` everywhere until the planned 8-port UART console server (see [SOFTWARE.md](SOFTWARE.md) "Console Server") is
actually built, `kvm-hostname` is `none` unless a JetKVM device is attached (see "IP KVM (JetKVM)" below) -- select with
`kubectl get nodes -l lab.taku.ie/kvm-hostname!=none` -- and `tinkerbell-smee` is `true` on exactly one node, the one
`apps/tinkerbell` in [homelab-apps](https://github.com/conallob/homelab-apps) pins smee's DHCP/PXE responder to via
`nodeSelector: {lab.taku.ie/tinkerbell-smee: "true"}` (it needs a macvlan listener on the CM4 lab nodes' own L2
segment, VLAN 5, whose CM4s sit on the Shack Switch). It moved from `lab-ctrl-2` to `lab-ctrl-3` on 2026-12-16; `lab-ctrl-3` is on the
Workshop Switch, which carries VLAN 5 like the Shack Switch. Moving smee means flipping this label on the old and
new node, not editing the chart.

`lab-ctrl-1` and `lab-ctrl-3` run from their NVMe (`lab-ctrl-3` since 2026-12-15, on a new 128 GB `SK900-128GB`). `lab-ctrl-2`
currently has **no NVMe fitted** and runs from its eMMC, though its file still says `nvme: 128gb`: its drive was pulled (the image
on both disks was a trap). Fitting a
drive means following Phase 2 in [BOOTSTRAPPING](BOOTSTRAPPING.md), not dropping a blank drive in.

The eMMCs on `lab-ctrl-1` and `lab-ctrl-3` are **deliberately left blank** (checked 2026-12-15: `get discoveredvolumes` shows only
the bare 62 GB disk and `boot0`/`boot1`, no partitions). Nothing needs them, and the options were weighed and rejected:
a Longhorn disk would wear the eMMC with replica rebuilds and would put replicas on the control planes, which brings back the
instance-manager PDB that the drains of both nodes avoided; a scratch `UserVolumeConfig` has no consumer that benefits (the ARC
runners run `dind` on per-pod `emptyDir`, there is no persistent build cache, concurrent `dockerd`s cannot share a data-root, and
CI would then compete with etcd on those boards). `EPHEMERAL` on the NVMe already carries `emptyDir`, logs and the image cache. If a
real consumer appears, a `UserVolumeConfig` selecting `disk.transport == "mmc"` (see `cfg/talos/patch-longhorn-nvme.yaml` for the
pattern) is the starting point, after checking the disk is still blank.

`lab.taku.ie/talos-version` (e.g. `v1.14.4`) tracks the Talos version each node runs. Unlike the labels above it is **not** in `cfg/talos/nodes/<node>.yaml`: machine config would pin a stale value. Instead a post-upgrade hook on the `TalosUpgrade` in [homelab-apps](https://github.com/conallob/homelab-apps)'s `apps/tuppr` sets it from each node's reported `osImage` at the end of every upgrade run. Check it with `kubectl get nodes -L lab.taku.ie/talos-version`.

## IP KVM (JetKVM)

[JetKVM](https://jetkvm.com/) devices give HDMI video + USB HID (keyboard/mouse) IP KVM access, independent of the planned UART console server below (see "Console Server" in [SOFTWARE.md](SOFTWARE.md)) — useful for a node whose console is hung before Talos's own kernel console arg takes over, or whose bootloader needs interactive input (e.g. GRUB edits), not just a scrollback of kernel/service logs.

| **Node**   | **JetKVM device**         | **HDMI** | **USB** | **UART** |
|------------|----------------------------|----------|---------|----------|
| lab-ctrl-1 | `jetkvm-homelab-ctrl-1`    | ✅       | ✅      | ❌ not yet |
| lab-ctrl-2 | `jetkvm-homelab-ctrl-2`    | ✅       | ✅      | ❌ not yet |
| lab-ctrl-3 | `jetkvm-homelab-ctrl-3`    | ✅       | ✅      | ❌ not yet |

The JetKVM device names don't follow the `lab-<role>-N` node-naming convention above — they were numbered independently of which node they ended up attached to. `jetkvm-homelab-ctrl-1` originally ran on `lab-node-1`; it has since moved to `lab-ctrl-1`. JetKVM also supports UART passthrough, but that isn't wired up/working on any of these three yet — HDMI and USB only for now.

All three are also exposed as one MCP server, [mcp-jetkvm](https://github.com/conallob/mcp-jetkvm), at https://mcp-jetkvm.lab.taku.ie/mcp (`apps/mcp-jetkvm` in [homelab-apps](https://github.com/conallob/homelab-apps)); its device IDs are `homelab-ctrl-1`..`3`. Keep that app's `devices:` in step with this table.

Each node's `lab.taku.ie/kvm-hostname` label (see "Node Labels" above) mirrors this table's **JetKVM device** column, `none` for every node not listed here -- keep both in step if a JetKVM is ever moved or added.

## Previous Deployment Details

| **Node**   | **Switch Port** | **MAC Address**     | **Board**     | **Compute Module** |
|------------|-----------------|----------------------|---------------|--------------------|
| lab-node-1 | Port 1          | `d8:3a:dd:9f:50:45`	| CM4-IO-BASE-B | CM4008032         |
| lab-node-2 | Port 2          | `d8:3a:dd:9f:51:bd`	| CM4-IO-BASE-B | CM4008032         |
| lab-node-3 | Port 3          | `d8:3a:dd:9f:54:0e`	| CM4-IO-BASE-B | CM4008032         |
| lab-node-4 | Port 4          | `d8:3a:dd:9f:54:db`	| CM4-IO-BASE-B | CM4008032         |
