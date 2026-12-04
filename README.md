# SONiC-VPP Prebuilt Community Images (Debian Trixie)

Free, ready-to-use **SONiC-VPP** images built with **FD.io VPP**, **DPDK**, **Linux Control Plane (LCP)**, and **WireGuard** support.

## 📦 Available Downloads (Releases)
* `sonic-vpp.img.gz` (1.1 GB) — Compressed VM disk image for KVM / QEMU / Proxmox.
* `sonic-vpp.bin` (1.1 GB) — ONIE installer image for bare-metal switches/servers.
* `.sha256` checksum files for integrity verification.

## ⚡ Quick Start
Verify integrity and decompress:
```bash
sha256sum -c sonic-vpp.img.gz.sha256
gunzip sonic-vpp.img.gz
```
