---
tags:
  - homelab
  - kubernetes
  - talos
  - learning
---
# A Talos-managed VIP for the Kubernetes API

## Context

The cluster endpoint is `https://192.168.6.101:6443`, which is `lab-node-1` itself, in the vault's `controlplane.yaml` and
`worker.yaml`, in every kubeconfig and in the talosconfig. `lab-node-1` is being retired from the control plane and reinstalled
as a worker, which would break every client of that address, and a worker config pointing at itself could not rejoin.

## Decision

A Talos `Layer2VIPConfig` on every control plane, `192.168.6.6` on `end0`, in the block `192.168.6.2–192.168.6.99` reserved for
Talos-managed VIPs (DHCP starts at `.100`). The apiserver certificate carries `192.168.6.6`, `api.lab.taku.ie` and
`k8s.lab.taku.ie` (`KubeAPIServerConfig.certExtraSANs`). The cluster endpoint becomes `https://192.168.6.6:6443`, the IP and not
a name, so the cluster does not need DNS to find its own API server; the names are for people and kubeconfigs.

* **Not in Cilium's `192.168.7.0/24`:** Cilium allocates the lowest free address there, so a Talos VIP could be handed to a
  Service, and the API endpoint would depend on Cilium being healthy. Talos elects its VIP through etcd and announces it
  itself.
* **DNS:** `*.lab.taku.ie` is a DNS-only Cloudflare wildcard pointing at the Gateway (`192.168.7.1`), so `api` and `k8s` need
  explicit A records to `192.168.6.6`, or they resolve to the Gateway.

## Alternatives considered

* Point the endpoint at one CM5 control plane: the same single point of failure, moved.
* `kube-vip` or a Cilium LoadBalancer for the API: both need the cluster to be working to serve the API.
* DNS round-robin across the control planes: no failover, and the certificate needs every node name.

## Consequences

* **Failover, not load balancing.** An L2 VIP lives on one control plane at a time, so every client that uses it reaches that
  node's apiserver. In-cluster clients still spread through KubePrism, which does not use the VIP. This does not fix the apiserver
  skew seen on 2026-11-30; it removes the single endpoint.
* The VIP depends on etcd quorum, so it is for the Kubernetes API only, never a `talosctl` endpoint.
* Rolled out on 2026-12-03 (see [BOOTSTRAPPING](../BOOTSTRAPPING.md), Kubernetes API VIP). The certificate names took effect
  without an apiserver restart; changing the endpoint did recreate the control-plane pods on each control plane, which is why both
  phases go one control plane at a time.
* `lab-node-1` left the control plane and was reinstalled as a worker on 2026-12-11, joining through the VIP, so the old
  `192.168.6.101` endpoint is gone from the cluster. The vault's `controlplane.yaml` and `worker.yaml` carry the VIP endpoint since 2026-12-15.
