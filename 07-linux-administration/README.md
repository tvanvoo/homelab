# Linux Administration

**Status:** In Progress

Linux runs everything in this lab: Fedora on my admin laptop, Debian on the Proxmox host and its containers, and Ubuntu Server for Wazuh. This section shows the everyday admin tasks I've done, with real commands and what each one told me. Addresses and hostnames are replaced with placeholders.

- [Fedora workstation build](fedora-workstation-build.md): building my admin laptop, rebuilding it for disk encryption, and the troubleshooting along the way.

## Systems

| System | Distribution | Package manager |
|---|---|---|
| Admin laptop | Fedora 44 | `dnf` (dnf5) |
| Proxmox host and its containers | Debian | `apt` |
| Wazuh server | Ubuntu Server 24.04 LTS | `apt` |

## Package management

| Task | Command |
|---|---|
| Add a third-party repository on Fedora | `sudo dnf config-manager addrepo --from-repofile=<url>` |
| Install a package | `sudo dnf install <pkg>` or `apt install <pkg>` |
| Full update on Debian | `apt update && apt full-upgrade -y` |
| Preview a removal without doing it | `apt-get -s purge <pkg>` |
| Remove a package and its config | `apt-get purge -y <pkg>` |

**dnf5:** current Fedora rejects the older `dnf config-manager --add-repo` syntax that many guides still show. The new form is `addrepo --from-repofile=`.

**Preview before removing:** before removing services from a container, I ran the removal with `-s` (simulate) first to confirm exactly which packages would go, and that nothing networking-related was included.

## Automatic updates

On Debian containers, `unattended-upgrades` installs security updates on its own. I confirmed every piece was in place instead of assuming:

```
systemctl is-enabled unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl list-timers apt-daily.timer apt-daily-upgrade.timer
unattended-upgrade --dry-run --debug 2>&1 | grep -i 'allowed origins'
```

The config needs both settings at `"1"`, both timers need a next run time, and the allowed origins need to include `Debian-Security`.

## Services

| Task | Command |
|---|---|
| Enable and start a service now | `systemctl enable --now <service>` |
| Check if a service is running | `systemctl is-active <service>` |
| List running services | `systemctl list-units --type=service --state=running` |
| Read a service's logs | `journalctl -u <service>` |

## Finding what's listening

`ss -tulpn` lists every program accepting connections, the address it listens on, and its process. I use it before and after hardening a system:

- A service on `0.0.0.0` or `*` is reachable from the network.
- A service on `127.0.0.1` or `::1` is reachable only from the machine itself.

**Example:** on my Tailscale router container, `ss` showed the SSH server listening on every address, even though I never use it. After I removed it, `ss` still showed the mail service's port open. Removing a package hadn't stopped its process, which was still running in memory. I confirmed the process with `ps -p <pid> -o pid,cmd`, stopped it, and checked `ss` again. Only Tailscale and the DHCP client were left.

## Network troubleshooting

| Question | Command |
|---|---|
| Which interface and gateway am I using? | `ip route show default` |
| Which route will traffic to this address take? | `ip route get <address>` |
| What address does this interface have? | `ip -4 addr show <interface>` |
| Does this name resolve, and to what? | `getent hosts <name>` |
| Is this web service answering? | `curl -sk -o /dev/null -w '%{http_code}\n' https://<address>` |
| Is this port open? | `timeout 3 bash -c '</dev/tcp/<address>/<port>' && echo open \|\| echo blocked` |

**Example:** while testing remote access, I checked `ip route show default` first and saw the laptop was still on my home network, not the phone hotspot I meant to test from. Checking the gateway before trusting a test kept me from recording a false result.

## Proxmox from the command line

| Task | Command |
|---|---|
| List containers and VMs | `pct list`, `qm list` |
| Show a container's settings | `pct config <id>` |
| Run a command inside a container | `pct exec <id> -- <command>` |
| Open a shell in a container | `pct enter <id>` |
| Pass a device into a container | `pct set <id> -dev0 /dev/net/tun` |
| Start a container on boot | `pct set <id> -onboot 1` |
| Show storage | `pvesm status` |

Running `pct exec` from the host lets me check or fix a container without needing SSH inside it, so my Tailscale router container doesn't need an SSH server at all.

## Storage

| Task | Command |
|---|---|
| Pool health, layout, and last scrub | `zpool status` |
| Disk usage inside a container | `df -h` |
| List backups and their sizes | `pvesm list <storage>` |

## Permissions

Reading `ls -ld` output to check who can reach a folder:

```
drwxrws---  root  <group>  /path/to/private-folder
```

- `rwx` for the owner, `rws` for the group, and `---` for everyone else: only the group's members get in.
- The `s` in the group position is the set-group-ID bit. New files inherit the folder's group, so shared folders stay shared.
- `getent group <group>` lists who is in a group.

I used these to confirm that a private share nested inside a shared folder can't be browsed into by other users.

## Editing config safely

- Back up or read a file before changing it.
- Change one line with `sed -i 's/old/new/' <file>` or `sed -i '<line>s/.*/new/' <file>`, then check with `sed -n '<start>,<end>p' <file>`.
- Validate before reloading, for example `mango -p` for the window manager config.

## Planned

- A troubleshooting report for each Linux problem worth writing up
- Scripting practice in Bash and automation with Ansible
