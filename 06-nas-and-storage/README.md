# NAS and Storage

**Status:** In Progress

All lab storage lives in the Proxmox host (`hv-oxide`) on ZFS. A lightweight container, `vault-cobalt`, serves files to the household over SMB. A layout diagram is in [08-diagrams-and-screenshots](../08-diagrams-and-screenshots/README.md#nas-and-storage-layout).

## ZFS pools

| Pool | Drives | Layout | Holds |
|---|---|---|---|
| `NAS` | 2 x 2 TB HDD (two different brands) | Mirror | NAS files |
| `Backup` | 2 x 1 TB HDD | Mirror | Weekly guest backups |
| `VMs` | 1 x 500 GB SATA SSD | Single disk | VM and container system disks |

The Proxmox OS itself is on a separate 250 GB NVMe SSD.

**Why mirrors:** with two drives, a mirror is the simplest layout that survives a drive failure. Using two different drive brands in the NAS mirror lowers the chance of both drives failing from the same bad batch.

**Health:** all three pools are scrubbed automatically every month. A scrub reads every block and checks it against its checksum. The latest scrubs finished with zero errors on every pool.

## NAS container (`vault-cobalt`)

| Setting | Value |
|---|---|
| Type | Unprivileged LXC container |
| Resources | 1 core, 512 MB RAM, 8 GB system disk |
| Network | Network 2 (trusted) |
| Data | The `NAS` pool's dataset, attached into the container as a mount point |
| File sharing | Samba (SMB) |

**Why a container, not a VM or TrueNAS:** a container uses a fraction of the memory, which matters on a 16 GB host. ZFS runs on the Proxmox host itself, so the container only needs to serve files.

## Shares and permissions

| Share | Who can use it | Folder permissions |
|---|---|---|
| Shared | Admin account only (one Samba group) | Group read and write. Set-group-ID, so new files keep the share's group |
| Private | Second user and admin (a second group) | Group read and write, no access for anyone else |

Access is controlled twice: Samba only lets the share's group connect, and the folder's Linux permissions block everyone else. The private folder sits inside the shared folder on disk, so I checked that the shared share can't be used to browse into it. The private folder is closed to anyone outside its group, so it can't.

## Backups

| Setting | Value |
|---|---|
| Schedule | Weekly, Sunday at 1:00 AM |
| Scope | All VMs and containers |
| Mode | Snapshot, so guests keep running during the backup |
| Compression | zstd |
| Destination | The `Backup` pool |

## Planned

- A shared area both users can use
- Remote NAS access for other household members through a NAS-only Tailscale router (`relay-moss`)

## Notes

- Usernames, group names, IP addresses, and drive serial numbers are left out on purpose.
