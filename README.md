# SONiC-VPP Community Images (Debian 13 Trixie)

Prebuilt SONiC images using the FD.io VPP software data plane, for labs and testing on x86_64.
Unofficial community build, provided without warranty.

## Downloads (Releases page)

- `sonic-vpp.img.gz` : compressed VM disk image (KVM / QEMU)
- `sonic-vpp.bin` : ONIE installer
- `*.sha256` : integrity checksums

## Build Information

| Item | Value |
|---|---|
| SONiC version | SONiC.master.0-6fdbaa78c |
| Branch / commit | master / 6fdbaa78c |
| Build date | 2026-11-26 18:00:11 UTC |
| OS | Debian 13.8 (Trixie) |
| Kernel | 6.12.94+deb13-sonic-amd64 |
| VPP | v2606-0.25+b1sonic1 |
| ASIC | vpp |
| Tested platform | x86_64-kvm_x86_64-r0 |
| HwSKU (test VM) | Force10-S6000 |
| libswsscommon | 1.0.0 |
| sonic_utilities | 1.2 |
| Secure Boot image | No |

## VPP CLI Features

DPDK, Linux Control Plane (LCP), WireGuard, IPsec/IKEv2, L2 bridging, BVI,
NAT44/NAT64, BFD, VRRP, SRv6, MPLS, sFlow.
A command being available does not mean it has been tested.

## Docker Containers

database, orchagent, syncd-vpp, gbsyncd-vpp, fpm-frr, teamd, lldp, nat,
dhcp-relay, router-advertiser, macsec, mux, snmp, sflow, sonic-gnmi,
sonic-mgmt-framework, sonic-otel, sonic-bmp, sonic-p4rt, dash-ha, hft,
eventd, sysmgr, platform-monitor and sidecar/watchdog services.

## Quick Start (KVM / QEMU)

    sha256sum -c sonic-vpp.img.gz.sha256
    gunzip sonic-vpp.img.gz
    qemu-img info sonic-vpp.img

Suggested: 4 vCPUs, 8 GB RAM. Use the disk format reported above (usually qcow2).

    qemu-system-x86_64 -enable-kvm -cpu host -smp 4 -m 8192 \
      -drive file=sonic-vpp.img,format=qcow2,if=virtio \
      -nic user,model=virtio-net-pci -nographic

Default login: `admin` / `YourPaSsWoRd`. Change it immediately with `passwd`.

## Run with libvirt (virt-install)

    gunzip sonic-vpp.img.gz
    sudo cp sonic-vpp.img /var/lib/libvirt/images/

    sudo virt-install \
      --name sonic-vpp \
      --memory 6192 \
      --vcpus 4 \
      --cpu host-passthrough \
      --import \
      --disk path=/var/lib/libvirt/images/sonic-vpp.img,format=qcow2,bus=virtio \
      --network network=default,model=virtio \
      --network network=default,model=virtio \
      --network network=default,model=virtio \
      --osinfo detect=on,require=off \
      --graphics none \
      --console pty,target_type=serial \
      --noautoconsole

Open the console (exit with `Ctrl+]`):

    sudo virsh console sonic-vpp

## ONIE Installation

    onie-nos-install http://<your-server>/sonic-vpp.bin

Bare-metal installation is not validated. It can erase the target disk.

## Verification

    show version
    docker ps
    docker exec -it syncd vppctl show version
    docker exec -it syncd vppctl show interface address

## Author

**Essaghiry Khalid** - Network Engineer
GitHub: [@Khalid-essaghiry](https://github.com/Khalid-essaghiry)
