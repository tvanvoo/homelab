# Hardware

**Status:** In Progress

Physical hardware behind my home lab: one Proxmox virtualization host, a segmented UniFi network, and mirrored storage for a NAS and for backups.

## Proxmox host

| Component | Details | Used for |
|---|---|---|
| CPU | Intel Core i5-7600K (4 cores / 4 threads) | Runs all VMs and containers |
| RAM | 16 GB | Shared between the Wazuh VM, the NAS container, and lab containers |
| Boot drive | 250 GB NVMe SSD | Proxmox OS |
| VM storage | 500 GB SATA SSD | VM and container disks |
| NAS storage | 2 x 2 TB HDD, mirrored | Data for the NAS container |
| Backup storage | 2 x 1 TB HDD, mirrored | Lab backups |

The host runs headless. I manage it over SSH and the Proxmox web interface from my Fedora laptop.

## Network equipment

UniFi gateway, switching, and wireless handle routing, VLANs, and firewall rules across five networks. See [02-networking](../02-networking/) for the design.

| Device | Model | Used for |
|---|---|---|
| Gateway / firewall | Cloud gateway | Routing, inter-VLAN firewall rules |
| Switch | USW Lite 8 PoE | Connects the Proxmox host |
| Access point(s) | U7 Lite | Wireless networks |

## Workstations

| Device | Used for |
|---|---|
| Laptop (Fedora 44) | Main learning and admin machine: SSH into Proxmox, documentation, Git |
| Main desktop (`ws-velvet` in the screenshots) | Ryzen 7 7700X, RTX 5080, 32 GB RAM. Wired to the switch at gigabit. Day-to-day computer |

## Diagram

![UniFi topology](../08-diagrams-and-screenshots/unifi-topology.png)

UniFi topology view: the gateway and switch feed the access point, my main desktop, a household member's PC, and the Proxmox host. The lab VMs and containers show up as clients of the Proxmox host. More diagrams are listed in [08-diagrams-and-screenshots](../08-diagrams-and-screenshots/).

## Notes

- Hardware is listed as installed and in use unless marked Planned.
- Internal IP addresses and identifying details are left out on purpose.
