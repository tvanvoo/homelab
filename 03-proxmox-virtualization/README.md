# Proxmox and Virtualization

**Status:** In Progress

One Proxmox VE host runs the lab: a NAS container, a Wazuh SIEM, and test containers. The host is headless, so I manage it from my Fedora laptop through the web interface and SSH. Hardware specs are in [01-hardware](../01-hardware/).

## Storage layout

| Drive | Used for |
|---|---|
| 250 GB NVMe SSD | Proxmox OS |
| 500 GB SATA SSD | VM and container disks |
| 2 x 2 TB HDD (mirrored pair) | NAS container data |
| 2 x 1 TB HDD (mirrored pair) | Backups |

## Virtual machines and containers

| ID | Name | Type | Resources | Network | Purpose |
|---|---|---|---|---|---|
| 100 | `vault-cobalt` | LXC container | 1 core, 512 MB RAM | Network 2 | NAS with separate private areas per user and a shared area |
| 102 | `siem-quartz` | VM | 2 vCPU, 4 GB RAM, 50 GB disk | Network 1 | Wazuh SIEM (manager, indexer, and dashboard all-in-one) on Ubuntu Server 24.04 LTS |
| 103 | `probe-birch` | LXC container | 1 core, 512 MB RAM, 4 GB disk | Network 5 | First Wazuh agent, on Debian |
| 107 | `relay-flint` | LXC container | 1 core, 512 MB RAM, 4 GB disk | Network 1 | Tailscale subnet router for remote admin access |

A temporary test container (ID 101) was used to validate VLAN tagging and firewall rules, then stopped.

**Design choices**
- **NAS as a container:** an LXC container uses far less memory than a full VM, which matters on a 16 GB host.
- **Ubuntu Server 24.04 LTS for Wazuh:** it is the OS Wazuh documents as supported.
- **All-in-one Wazuh:** a single VM runs every Wazuh component, which is enough for a home lab.

## Networking

The Proxmox host sits on Network 5, on a switch port assigned to that network in UniFi. The port is not a trunk. The bridge is VLAN-aware, and each guest gets its own VLAN tag in Proxmox that matches its role: the Wazuh VM on Network 1, the NAS container on Network 2, and lab guests on Network 5. See [02-networking](../02-networking/) for the network design and firewall rules.

A UniFi local DNS record gives the web interface a friendly name.

## Backups

Backups to the mirrored 1 TB pair are deployed and working.

## Remote access

`relay-flint` (container 107) is a Tailscale subnet router. It is unprivileged and gets the `/dev/net/tun` device passed through so it can create its tunnel. It gives my laptop access to the lab from anywhere. UniFi Teleport is the backup. Full write-up: [Remote access with Tailscale](../02-networking/tailscale-remote-access.md).

## Maintenance

- **Grew the Wazuh VM's root filesystem** from about 24 GB to about 48 GB usable. The VM's virtual disk was larger than its logical volume, so I extended the LVM logical volume with `lvextend` and then grew the filesystem with `resize2fs`.

## Planned

- Virtual pfSense firewall with an isolated internal network for attack and target VMs
- Intentionally vulnerable target machines on Network 5 for security practice
- Windows Server VM for Active Directory and DNS practice
- Monitoring with Grafana and Prometheus

## Notes

- IP addresses and domain names are left out on purpose.
