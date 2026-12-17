---
tags:
  - homelab
  - learning
---
# Provisioning

## Options

* tinkerbell.org
* mass.io
* iPXE and netboot.xyz

## Decision

## MAAS

Decided to just use maas.io, even though it's not containerized or Kubernetes future facing. Can always be replaced with Tinkerbell in the future

## Discounted

### tinkerbell.org

Looks interesting, but attempts to run a VM configuration to bootstrap provded to be challenging

## iPXE netboot.xyz

Looks interesting, but fell into the rabbit hole of whether the RPi 4 and in particular the CM4 can PXE vs UEFI boot, whether it can detect a PXE server, etc

## Update 2026-12-16: Tinkerbell, and the console server is `ser2net` only

The cluster runs Tinkerbell (`apps/tinkerbell` in homelab-apps). Its smee answers PXE in `proxy` DHCP mode alongside the Unifi router, from the node
labelled `lab.taku.ie/tinkerbell-smee: "true"` (`lab-ctrl-3`), so the console server no longer needs to run dnsmasq for DHCP/TFTP.
It is being reinstalled to serve `ser2net` only. `cfg/dnsmasq.conf` and `cfg/compute-blade.ipxe` are kept for history.

Tradeoff: provisioning a node from scratch now needs the cluster (or at least one node running smee). The escape hatch for a dead cluster is
the one the lab already used: `rpiboot` from a laptop, and `ser2net` or a JetKVM to watch it. Not yet verified: a CM4 or CM5 actually PXE-booting
through smee on `lab-ctrl-3`.
