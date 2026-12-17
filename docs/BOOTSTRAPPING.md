+---
+tags:
+  - homelab
+  - learning
+---
# Bootstrapping

## Fix the Boot Order on each CM4 and CM5

The CM5 control planes use `BOOT_ORDER=0xf162` = PXE first, then NVMe, then eMMC, then loop (nibbles read right-to-left: `2`=network/PXE, `6`=NVMe, `1`=SD/eMMC, `f`=restart). They run Talos from NVMe and leave the eMMC blank. The CM4 workers boot from eMMC: `lab-node-1` read `boot-mode` `0x1` on 2026-12-17 (`STATE` and `BOOT` on the eMMC, `EPHEMERAL` and Longhorn on the NVMe). Its exact `BOOT_ORDER` has not been read; `0xf21` below is the documented intent. Read the live value with `boot-mode` (`/proc/device-tree/chosen/bootloader/boot-mode`: `01` SD/eMMC, `02` network, `06` NVMe).

### CM4

1. Physically move the CM4 from the basic to DEV blade
2. Fit the nRPIBOOT jumper, connect USB slave port, power on
3. `cd usbboot/` and set `BOOT_ORDER=0xf21` in `recovery/boot.conf`
4. Flash: `sudo ./rpiboot -d recovery/`
5. Move CM4 back to its original blade

### CM5

> **Note:** Pre-built `rpiboot` binaries do not support BCM2712 (CM5) — must build from source.
> See https://github.com/raspberrypi/usbboot#building

1. Fit the nRPIBOOT jumper, connect USB slave port, power on
2. `cd usbboot/` and set `BOOT_ORDER=0xf162` in `recovery5/boot.conf`
3. Flash: `sudo ./rpiboot -d recovery5/`

## Installing the CM4 Modules for Kubernetes

1. Follow https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building to get `rpiboot`
1. `wget https://factory.talos.dev/image/9c17e26911d4ad2c1899ed4dc9f1e99753ce47cbd1d154898c8e3aae3b347e4f/v1.10.4/metal-arm64.raw.xz`
1. 
```
sudo ./rpiboot -d mass-storage-gadget64
RPIBOOT: build-date 2025/07/02 pkg-version local efc5da60

Please fit the EMMC_DISABLE / nRPIBOOT jumper before connecting the power and USB cables to the target device.
If the device fails to connect then please see https://rpltd.co/rpiboot for debugging tips.

Loading: mass-storage-gadget64/bootfiles.bin
Using mass-storage-gadget64/bootfiles.bin
Waiting for BCM2835/6/7/2711/2712...

Sending bootcode.bin
Successful read 4 bytes
Waiting for BCM2835/6/7/2711/2712...

Second stage boot server
File read: mcb.bin
File read: memsys00.bin
File read: memsys01.bin
File read: memsys02.bin
File read: memsys03.bin
File read: memsys04.bin
File read: memsys05.bin
File read: memsys06.bin
File read: memsys07.bin
File read: memsys08.bin
File read: bootmain
Loading: mass-storage-gadget64/config.txt
File read: config.txt
Loading: mass-storage-gadget64/boot.img
File read: boot.img
Second stage boot server done
```
1. If necessary, use `parted` or `Disk Utility` to erase partitions
1.
```
sudo dd if=~/metal-arm64.raw bs=4M of=/dev/sda
311+1 records in
311+1 records out
1306525696 bytes (1.3 GB, 1.2 GiB) copied, 0.594591 s, 2.2 GB/s
```

## Add Nodes to Cluster

Following https://www.talos.dev/v1.11/introduction/prodnotes/

1. Transfer CM4 back to the basic board it came from
2. Boot up, then add
3. Generate Talos `secrets.yaml`, `controlplane.yaml` and `workers.yaml` using
```
CONTROL_PLANE_IP=("<control-plane-ip-1>" "<control-plane-ip-2>" "<control-plane-ip-3>")
WORKER_IP=("<worker-ip-1>" "<worker-ip-2>" "<worker-ip-3>")
export CLUSTER_NAME=<your_cluster_name>
export YOUR_ENDPOINT=<your_endpoint>
talosctl gen secrets -o secrets.yaml
talosctl gen config --with-secrets secrets.yaml $CLUSTER_NAME https://$YOUR_ENDPOINT:6443
talosctl get disks --insecure --nodes <node-ip-address>
# Configure Control Plane Nodes
for ip in "${CONTROL_PLANE_IP[@]}"; do
  echo "=== Applying configuration to node $ip ==="
  talosctl apply-config --insecure \
    --nodes $ip \
    --file controlplane.yaml
  echo "Configuration applied to $ip"
  echo ""
done
# Configure Workers
for ip in "${WORKER_IP[@]}"; do
  echo "=== Applying configuration to node $ip ==="
  talosctl apply-config --insecure \
    --nodes $ip \
    --file worker.yaml
  echo "Configuration applied to $ip"
  echo ""
done
talosctl config endpoint <control_plane_IP_1> <control_plane_IP_2> <control_plane_IP_3>
talosctl kubeconfig --nodes <control-plane-IP>
```

## Join the CM5 control planes (lab-ctrl-1, lab-ctrl-2, lab-ctrl-3)

These join the existing cluster (today `lab-node-1` is the only control plane) as extra etcd members. They need the cluster
secrets, so use the vault's `controlplane.yaml`, not a freshly generated one. Run from the repo root with
`TALOSCONFIG=cfg/talos/talosconfig`.

**Target:** `/dev/nvme0n1` is the system disk and etcd store. **For now:** the eMMC (`/dev/mmcblk0`) is the system disk, so
etcd runs on it. That is a deliberate stopgap: eMMC wears under etcd's fsync load, so treat it as temporary and watch
`etcd` latency. Moving to the NVMe later means rebuilding the node (phase 2).

**Why the order matters.** The v1.14.7 image's GRUB looks for its config on `hd0` only. With a blank or different NVMe
fitted, the NVMe can be `hd0` and the node stops at `grub>` (see [CHANGELOG](CHANGELOG.md) 2026-11-30). A build containing
[talos-builder#11](https://github.com/conallob/talos-builder/pull/11) fixes that. Until one is flashed:
This no longer applies: the v1.14.8 build has the fix, and all three control planes now run from their NVMe (`lab-ctrl-1` and
`lab-ctrl-3` on 2026-12-15, `lab-ctrl-2` on 2026-12-16). Keep the rule for any build older than v1.14.8 and for a blank NVMe.

### Phase 1: join on the eMMC

1. **Fetch the config** and check it against what is running, so the patches below are not applied twice:
```
bin/op-vault get talos/20260920/controlplane.yaml cfg/talos/controlplane.yaml
talosctl -n <lab-node-1-ip> get machineconfig -o yaml | less
grep -n -A4 -E 'UnattendedInstallConfig|^  install:' cfg/talos/controlplane.yaml
```
   A base with `UnattendedInstallConfig` rejects `machine.install`: use `cfg/talos/patch-cm5-controlplane-unattended.yaml`
   in place of `patch-cm5-controlplane.yaml`.
2. **Check the node booted from the eMMC and has one Talos image on it:**
```
talosctl get systemdisk --insecure -n <node-ip>
talosctl get disks --insecure -n <node-ip>
```
3. **Build and validate the node's config.** The vault's `controlplane.yaml` is a bare generated base, so it lacks the cluster
   patches that `lab-node-1` carries (Cilium, kubelet TLS bootstrap, Talos API access, apiserver OIDC): add them. Use
   `patch-cm5-controlplane.yaml` instead of the `-unattended` one for a base with `machine.install`:
```
talosctl machineconfig patch cfg/talos/controlplane.yaml \
  --patch @cfg/talos/patch-cm5-controlplane-unattended.yaml \
  --patch @cfg/talos/cilium-patch.yaml \
  --patch @cfg/talos/patch-kubelet-server-tls-bootstrap.yaml \
  --patch @cfg/talos/patch-talos-api-access.yaml \
  --patch @cfg/talos/patch-apiserver-oidc.yaml \
  --patch @cfg/talos/nodes/lab-ctrl-3.yaml \
  -o /tmp/lab-ctrl-3.yaml
talosctl validate --config /tmp/lab-ctrl-3.yaml --mode metal
```
   There is no scheduling patch either: the vault base's `KubeNodeConfig` has only the control-plane label and no taints, as on
   `lab-node-1`, so it is already schedulable, and `patch-controlplane-scheduling.yaml` fails on it (it deletes a label that
   isn't there). Use that patch only on a freshly generated base.
   There is no VIP patch: the cluster endpoint is `https://192.168.6.101:6443` (`lab-node-1`), not `192.168.6.250`.
   `patch-apiserver-oidc.yaml` goes in as well: it is what lets the API server accept Headlamp's Google sign-ins, and
   `lab-node-1` has it. An earlier version of this doc said it was not applied there; that came from grepping the live config
   for `oidc`, which never matches (the config is a `KubeAuthenticationConfig` document with a Google `jwt` issuer). A control
   plane without it answers Headlamp with 401 whenever a request reaches that node's apiserver.
4. **Apply to one node, and wait for it to be a healthy etcd member before the next** (joining two at once can lose quorum):
```
talosctl apply-config --insecure -n 192.168.6.203 -f /tmp/lab-ctrl-3.yaml
talosctl -e 192.168.6.101 -n 192.168.6.203 etcd members
kubectl get nodes
```
   If a node joins with a generated name (`talos-xxxxx`) instead of `lab-ctrl-N`, the vault base's `auto: stable` hostname was
   not overridden, and the etcd member has the wrong name. Undo it with a graceful reset that keeps the image, remove the
   stale Node, and apply the corrected config:
```
talosctl -e 192.168.6.101 -n <node-ip> reset --graceful --reboot --system-labels-to-wipe STATE --system-labels-to-wipe EPHEMERAL
kubectl delete node <generated-name>
```
   Do not omit `--system-labels-to-wipe`: the default wipes the whole disk, image included.
   Do `lab-ctrl-3` first (`192.168.6.203`); `lab-ctrl-2` (`192.168.6.202`, `nodes/lab-ctrl-2.yaml`) once its eMMC is
   reflashed and its NVMe wiped.

### lab-ctrl-1: joins with the NVMe as its system disk

`lab-ctrl-1` is flashed with the NVMe as its system disk, so it skips phase 2. The steps are the same as phase 1 with three
differences: the install patch is `cfg/talos/patch-cm5-controlplane-nvme-unattended.yaml` (selector `/dev/nvme0n1`), the node
file is `cfg/talos/nodes/lab-ctrl-1.yaml`, and step 2 must report `nvme0n1` as the system disk. Do not add
`patch-ephemeral-nvme.yaml` (already on the NVMe) or `patch-longhorn-nvme.yaml` (that is for the 1 TB NVMe workers).

**If it joined on the eMMC** (check `talosctl get systemdisk` and `get volumestatus`: `STATE` and `EPHEMERAL` must be on
`nvme0n1`), the image is on both disks and Talos picked the eMMC. Redo it over the API, with no reflash, provided the NVMe
holds an identical image (`discoveredvolumes` shows its `BOOT` as `xfs`):

```
talosctl -e <other-cp-ip> -n <node-ip> reset --graceful --wipe-mode system-disk --reboot
kubectl delete node <name>
```

`--wipe-mode system-disk` blanks the whole eMMC, image included (not `--system-labels-to-wipe`, which keeps it). The
stale Node object is deleted because it would come back cordoned. When `systemdisk --insecure` reports `nvme0n1`, apply the
same config again. Do not wipe the NVMe instead: on a build without the UUID patch a blank NVMe numbered `hd0` stops the
node at `grub>`.

**etcd member count.** With `lab-node-1`, `lab-ctrl-2` and `lab-ctrl-3` already in, `lab-ctrl-1` makes four members. An even
count tolerates no more failures than the odd count below it (three of four must be up, so one loss is still the limit) and
needs a larger quorum, so four is only worth keeping while `lab-node-1` is on its way out of the control plane.

### Phase 2: move a node from the eMMC to the NVMe

Worked out on `lab-ctrl-1` (it joined on the eMMC with the image on both disks, and was moved over the API with no reflash of
the eMMC). One node at a time, with the other etcd members healthy and `kubectl get nodes` all `Ready`:

1. **Put the image on the NVMe first, on your Mac** (in a known-good enclosure, drive flat and screwed down), and fit it. Do
   not fit a blank NVMe: on a build without the UUID patch it can be numbered `hd0` and stop the node at `grub>`. Boot the
   node (it still boots from the eMMC image) and check the firmware really booted the NVMe, since the eMMC is about to be
   wiped: `talosctl -e <other-cp-ip> -n <node-ip> read /proc/device-tree/chosen/bootloader/boot-mode | xxd` should end in `06`
   (NVMe; `01` is SD/eMMC, `02` network). Do not infer it from `META` or the GRUB menu: with the same image on both disks
   Talos can keep using the eMMC's `META` and GRUB can read the eMMC's `grub.cfg` (a two-version menu) even though the
   firmware booted the NVMe, as on `lab-ctrl-2`. Also check `get discoveredvolumes | grep -E 'nvme|BOOT'` shows the NVMe's
   `BOOT` as `xfs`.
2. `talosctl -e <other-cp-ip> -n <node-ip> reset --graceful --wipe-mode system-disk --reboot`. The node leaves etcd, wipes the
   eMMC completely, and reboots onto the NVMe.
3. `kubectl delete node <name>`, then check `talosctl get systemdisk --insecure -n <node-ip>` reports `nvme0n1`.
4. Apply the node's config with the NVMe install patch (`patch-cm5-controlplane-nvme-unattended.yaml`). Check `STATE` and
   `EPHEMERAL` are on `nvme0n1` (`talosctl get volumestatus`) before starting the next node.

Done for all three control planes: `lab-ctrl-1` and `lab-ctrl-3` on 2026-12-15, `lab-ctrl-2` on 2026-12-16 (see [CHANGELOG](CHANGELOG.md)).

## Kubernetes API VIP

The cluster endpoint was `https://192.168.6.101:6443` (`lab-node-1`) and is now `https://192.168.6.6:6443`; the reasoning is in
[decisions/004](decisions/004-kubernetes-api-vip.md). **Applied on 2026-12-03** to the three CM5 control planes and the three
workers; `lab-node-1` still has the old endpoint (it is being retired). What follows is the order that was used.

1. **DNS first.** In Cloudflare, add DNS-only records so `k8s.lab.taku.ie` is an A record to `192.168.6.6` (`api.lab.taku.ie` was
   made an alias of it). They must be explicit: `*.lab.taku.ie` points at the Gateway (`192.168.7.1`), so without them the names
   resolve there.
2. **Phase A: the VIP and the certificate names** (`cfg/talos/patch-apiserver-vip.yaml`; control planes only, a worker refuses
   it). One control plane at a time, CM5s first. Confirm each node's interface is `end0` first
   (`talosctl -e <ip> -n <ip> get links | grep end0`). Dry-run, apply, and wait for the apiserver to be `1/1`:
```
talosctl -e <ip> -n <ip> patch mc --patch @cfg/talos/patch-apiserver-vip.yaml --dry-run
talosctl -e <ip> -n <ip> patch mc --patch @cfg/talos/patch-apiserver-vip.yaml
kubectl -n kube-system get pods -o wide | grep kube-apiserver
```
   The apiserver loaded the new certificate **without** being restarted (on `lab-ctrl-1` the new names were present with the pod
   still 102 minutes old). Some apiserver pods were recreated a few minutes after a patch for a reason that was not found, so
   do not read an old pod age straight after applying as "not applied": check the certificate instead.
3. **Check it before changing the endpoint.** The VIP answers, the certificate has the new names, and exactly one node holds it.
   macOS `openssl` is LibreSSL and has no `-ext`, so use `-text`:
```
curl -sk https://192.168.6.6:6443/livez; echo
openssl s_client -connect 192.168.6.6:6443 -servername k8s.lab.taku.ie </dev/null 2>/dev/null | openssl x509 -noout -text | grep -A1 'Alternative Name'
for n in 192.168.6.201 192.168.6.202 192.168.6.203; do echo "== $n"; talosctl -e $n -n $n get addresses | grep 192.168.6.6; done
```
   Also sign in to Headlamp and Argo CD: they are what broke the last time a control plane's API config changed.
4. **Phase B: the endpoint** (`cfg/talos/patch-cluster-endpoint.yaml`), control planes one at a time, then workers (valid on both).
   On a control plane this **does** recreate the kube-apiserver, kube-controller-manager and kube-scheduler pods (their kubeconfigs
   come from the endpoint), so wait for them to be `1/1` between nodes; on a worker nothing restarted. `Apply was skipped: no
   changes detected` means that node already has the new endpoint. Check every node:
```
for n in <all node ips>; do echo "== $n"; talosctl -e $n -n $n get machineconfig -o yaml | grep -A3 'kind: KubeClusterConfig' | grep endpoint | head -1; done
```
5. **The vault copies and your kubeconfig. Done 2026-12-15.** The vault's `controlplane.yaml` carries both patches (the VIP and
   SANs, and the endpoint) and its `worker.yaml` carries the endpoint and the CM4 install image
   (`patch-cm4-install-image.yaml`), so new and reinstalled nodes join through the VIP. Because of that, do **not** also apply
   `patch-apiserver-vip.yaml` in a join build (a second application can duplicate the SAN list). The `talosconfig` lists the
   three control-plane IPs as endpoints. The previous versions are in the vault as `talos/20260920/<file>.pre-20261215`. To change
   a vault copy again: back it up under a dated title with `bin/op-vault add`, patch it with `talosctl machineconfig patch`,
   `talosctl validate --mode metal` it, diff it with comments stripped before uploading, `bin/op-vault update` it, then fetch it
   back and `cmp` it. Refresh your kubeconfig with `talosctl kubeconfig --force` and check
   `kubectl --server=https://k8s.lab.taku.ie:6443 get nodes` (that also proves the DNS name and the SAN). Keep the talosconfig
   endpoints as node IPs, never the VIP.

## Retire lab-node-1 from the control plane

`lab-node-1` (the CM4) leaves the control plane and is reinstalled as a worker, leaving `lab-ctrl-1..3` as the control planes.
**Done 2026-12-11** (see the changelog for what went wrong on the way). Do the gates first; the reset is the point of no return for its etcd membership.

**Gates (all must hold):**
1. The vault's `worker.yaml` carries the endpoint `https://192.168.6.6:6443` (see Kubernetes API VIP, step 5). If it still has
   `192.168.6.101`, the reinstalled node would try to join through itself.
2. `kubectl get nodes` all `Ready`, `etcd members` shows four members with none a learner, and the three CM5s are healthy
   (this leaves three, so none may be down while `lab-node-1` leaves).
3. No `TalosUpgrade` run in progress (`kubectl get talosupgrade cluster`): `tuppr` selects nodes by role.
4. Note the system disk first (`talosctl -e <cp-ip> -n 192.168.6.101 get systemdisk`; `get volumestatus | grep -E
   'EPHEMERAL|STATE|META'`). A reset that keeps the image (below) works for either disk.

**Cost to expect:** smee and Tinkerbell were pinned to `lab-node-1` by `nodeSelector` (`apps/tinkerbell`) and have since moved to
`lab-ctrl-2` (same Shack Switch L2 segment) ahead of this retirement, so the drain no longer takes PXE down; `kube-vip`
(Tinkerbell's) and the per-node DaemonSets still restart.

1. **Cordon, then drain** (a pinned pod stays `Pending` until the node returns):
```
kubectl cordon lab-node-1
kubectl drain lab-node-1 --ignore-daemonsets --delete-emptydir-data --timeout=5m
```
2. **If it is the etcd leader, hand it over first** (`talosctl -e <cp-ip> -n 192.168.6.101 etcd status` shows the leader):
```
talosctl -e 192.168.6.201 -n 192.168.6.101 etcd forfeit-leadership
```
3. **Reset it, keeping the image,** so it returns to maintenance mode with no reflash (drains, leaves etcd, wipes `STATE` and
   `EPHEMERAL`); do not use the default whole-disk wipe, which also removes the image:
```
talosctl -e 192.168.6.201 -n 192.168.6.101 reset --graceful --reboot \
  --system-labels-to-wipe STATE --system-labels-to-wipe EPHEMERAL
kubectl delete node lab-node-1
talosctl -e 192.168.6.201 -n 192.168.6.201 etcd members
```
   `etcd members` must now list exactly `lab-ctrl-1..3`. Delete the Node object: it would otherwise come back cordoned.
4. **Build the worker config.** A worker takes the endpoint patch, the kubelet TLS bootstrap, the CM4 install-image patch (so `tuppr` can upgrade it), the capped EPHEMERAL-on-NVMe patch (`lab-node-1`
   gets a 1 TB NVMe and joins `lab-node-2` and `lab-node-3` as a Longhorn node; add `patch-longhorn-nvme.yaml` afterwards, below) and its node file (labels and the
   explicit hostname), **not** `cilium-patch.yaml`, `patch-talos-api-access.yaml` or `patch-apiserver-*`, which are control-plane
   only (`KubeProxyConfig` is refused on a worker):
```
talosctl machineconfig patch cfg/talos/worker.yaml \
  --patch @cfg/talos/patch-cluster-endpoint.yaml \
  --patch @cfg/talos/patch-kubelet-server-tls-bootstrap.yaml \
  --patch @cfg/talos/patch-cm4-install-image.yaml \
  --patch @cfg/talos/patch-ephemeral-nvme-capped.yaml \
  --patch @cfg/talos/nodes/lab-node-1.yaml \
  -o /tmp/lab-node-1.yaml
talosctl validate --config /tmp/lab-node-1.yaml --mode metal
grep -A3 'kind: HostnameConfig' /tmp/lab-node-1.yaml
```
   The vault `worker.yaml` carries the endpoint and the CM4 install image since 2026-12-15, so `patch-cluster-endpoint.yaml` and
   `patch-cm4-install-image.yaml` are no-ops on it; they stay in the recipe so it still builds correctly from an older copy. Check the `HostnameConfig` says
   `lab-node-1` before applying.
5. **Apply, then check:**
```
talosctl apply-config --insecure -n 192.168.6.101 -f /tmp/lab-node-1.yaml
kubectl get nodes
talosctl -e 192.168.6.201 -n 192.168.6.101 get machineconfig -o yaml | grep -E 'type: |endpoint:'
```
   It must register as a worker (no `control-plane` role), `Ready`, with `type: worker` and the VIP endpoint. Then check smee
   and Tinkerbell reschedule, no pods are left in `Error`, and sign in to Headlamp and Argo CD.
   Once `EPHEMERAL` is `ready` on `nvme0n1` (at most 100GiB), add Longhorn's volume live, with no reboot (it takes the rest of the
   disk; `patch-ephemeral-nvme.yaml` has no `maxSize`, so on a Longhorn node EPHEMERAL would take all of it first):
```
talosctl -e 192.168.6.201 -n 192.168.6.101 patch mc --patch @cfg/talos/patch-longhorn-nvme.yaml
talosctl -e 192.168.6.201 -n 192.168.6.101 get volumestatus | grep -E 'EPHEMERAL|longhorn'
```
6. **Afterwards:** drop `192.168.6.101` from your talosconfig endpoints, and update the docs that still describe `lab-node-1` as
   a control plane (`CLAUDE.md` and `docs/HARDWARE.md` were updated on 2026-12-11; the talosconfig is yours).

## Install CNI

Install Cilium via Helm per https://docs.siderolabs.com/kubernetes-guides/cni/deploying-cilium, without `kube-proxy` and with `gateway-api`.
The Talos machine config must already set `cluster.network.cni.name: none` and disable kube-proxy (see `cfg/talos/cilium-patch.yaml`).

> [!warning]
> Never install the chart without `cilium-values.yaml`. The chart defaults request `SYS_MODULE`, which Talos drops, and try to reach the API server via the `10.96.0.1` ClusterIP, which doesn't route without kube-proxy. Every agent crashloops and all nodes go `NotReady`.

1. Install the Gateway API v1.6.3 standard CRDs (must exist before Cilium starts)
```
BASE=https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard
for crd in gatewayclasses gateways httproutes referencegrants grpcroutes backendtlspolicies tlsroutes; do
  kubectl apply --server-side -f $BASE/gateway.networking.k8s.io_${crd}.yaml
done
```

2. Install Cilium with the Talos values: KubePrism (`localhost:7445`) as the API endpoint, kube-proxy replacement, Talos-safe capabilities, Gateway API and L2 announcements on `end0`
```
helm repo add cilium https://helm.cilium.io/ && helm repo update cilium
helm upgrade --install cilium cilium/cilium --version 1.20.3 -n kube-system \
  -f cfg/talos/cilium-values.yaml
```

3. Create the LoadBalancer VIP pool (`192.168.7.0/24`) and L2 announcement policy. See `docs/decisions/002-cilium-l2-vips.md`
```
kubectl apply -f cfg/talos/cilium-lb.yaml
kubectl get ciliumloadbalancerippools   # IPS AVAILABLE should be 254
```

<details>
  <summary>Previously</summary>

## Install Tinkerbell

Install tinkerbell per https://docs.computeblade.com/blade/advanced-guides/pxe-booting

TODO(conallob): Document tinkerbell steps
```
kubectl get pods -n tinkerbell -o wide
NAME                      READY   STATUS    RESTARTS   AGE   IP             NODE            NOMINATED NODE   READINESS GATES
hookos-569c8c9df4-4vmpn   2/2     Running   0          25m   10.244.0.239   talos-t13-h3c   <none>           <none>
...
# Get the pod CIDRs to set as trusted proxies
TRUSTED_PROXIES="0.0.0.0/0"

# Set the LoadBalancer IP for Tinkerbell services
LB_IP=192.168.6.127

# Set the artifacts file server URL for HookOS
ARTIFACTS_FILE_SERVER=http://10.244.0.239:7173

# Specify the Tinkerbell Helm chart version, here we use the latest release.
TINKERBELL_CHART_VERSION=v0.20.1
```
```
helm install tinkerbell oci://ghcr.io/tinkerbell/charts/tinkerbell \
  --version $TINKERBELL_CHART_VERSION \
  --create-namespace \
  --namespace tinkerbell \
  --wait \
  --set "trustedProxies={${TRUSTED_PROXIES}}" \
  --set "publicIP=$LB_IP" \
--set "artifactsFileServer=$ARTIFACTS_FILE_SERVER"
```

</details>

