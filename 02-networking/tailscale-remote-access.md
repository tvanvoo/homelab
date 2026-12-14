# Remote Access with Tailscale

**Status:** In Progress. Admin access is complete and tested. Access for other people is planned.

## Goal

Reach the whole lab from anywhere, without opening any ports, while keeping the network segmentation intact. Later, give two other people access to the NAS only.

## The constraint: double NAT

My apartment's internet comes through a router that belongs to the building. My own gateway sits behind it, and I can't configure the building's router. A traditional VPN like plain WireGuard needs an open port reachable from the internet, which would mean port forwarding on that outer router. That isn't possible here.

Tailscale avoids the problem. Every device makes outbound connections only, and Tailscale uses NAT traversal to connect them directly, falling back to relay servers when it can't. No port forwarding is needed on either router. The tunnels themselves are WireGuard.

## Design

```mermaid
flowchart TB
    laptop["Admin laptop, away from home<br/>(Tailscale client)"]
    coord["Tailscale coordination server<br/>(keys and policy only, no traffic)"]
    bldg["Building router<br/>(outer NAT, I have no access)"]
    gw["UniFi gateway: gw-cedar<br/>(inner NAT, firewall between networks)"]
    relay["relay-flint<br/>Tailscale subnet router on Network 1"]

    laptop -. "sign-in and device approval" .-> coord
    relay -. "outbound connection only" .-> coord
    laptop == "encrypted WireGuard tunnel<br/>NAT traversal, no open ports" ==> bldg
    bldg ==> gw
    gw ==> relay
    relay -- "routes traffic, still subject to UniFi firewall rules" --> nets

    subgraph nets["Networks shared with my laptop"]
        direction LR
        n1["Network 1: management<br/>siem-quartz (Wazuh)"]
        n2["Network 2: trusted<br/>vault-cobalt (NAS)"]
        n4["Network 4: IoT"]
        n5["Network 5: lab<br/>hv-oxide (Proxmox)"]
    end

    nets ~~~ n3["Network 3: guest<br/>not shared"]
    style n3 stroke-dasharray: 5 5
```

- **Subnet router:** one small container, `relay-flint`, runs Tailscale and shares the internal networks with the tailnet. Lab machines don't need Tailscale installed. The laptop reaches them by their normal addresses.
- **Placement:** `relay-flint` sits on the management network, which is already allowed to reach the other networks. The guest network is deliberately not shared.
- **Separate path for other people (planned):** a second container, `relay-moss`, on the trusted network, sharing only the NAS's own address. Their traffic would never touch the management network.

## Build

| Step | What I did |
|---|---|
| Account | Signed in with an account that has two-step verification. Turned on **device approval**, so every new device has to be approved by me before it can connect |
| Access policy | Replaced Tailscale's default allow-all policy with default deny. Only my account can reach anything. Created two tags, `route-a` and `route-b`, that only I can assign |
| Laptop | Installed Tailscale from the official Fedora repository and joined with `--accept-routes`, so it uses routes that other nodes share |
| Container | Created an unprivileged Debian 13 container (1 core, 512 MB RAM, 4 GB disk) on the management network, matching how the existing management VM is attached |
| Tunnel device | Passed `/dev/net/tun` into the container, which an unprivileged container doesn't get by default |
| Inside the container | Applied all updates, installed automatic security updates, installed Tailscale, and turned on IPv4 and IPv6 forwarding |
| Sign-in | Joined the tailnet with the `route-a` tag, advertising the four internal subnets. As a tagged device it belongs to its role, not to my account, and its key doesn't expire |
| Approval | Approved the device and its routes in the admin console. Routes are off until approved |
| Fixed address | Reserved the container's address in UniFi so it never changes |
| Hardening | Checked what was listening with `ss -tulpn`. Removed the SSH server, which listened on every address and wasn't needed because I manage the container from the Proxmox host. Removed the unused mail service and stopped its leftover process. Only Tailscale and the DHCP client are listening now |
| Automatic updates | Confirmed Debian's unattended upgrades run daily and include the Debian-Security origin. Turned on Tailscale's own auto-update, since its packages come from a separate repository |
| Split DNS | Sent lookups for the lab's internal domain to the UniFi gateway through the tunnel, so lab hostnames work away from home. All other DNS stays normal |

## Testing

**At home:** confirmed the laptop's routing table sends the four subnets through the Tailscale interface. The laptop was on the trusted network, which can't normally reach the lab network, yet it reached the Proxmox web UI through `relay-flint`. That shows traffic was taking the tunnel and the router's own permissions, not the laptop's.

**Away from home (phone hotspot over mobile data):** confirmed the laptop was off the home network by its default gateway, then tested each service.

| Test | Result |
|---|---|
| Tailscale ping to `relay-flint` | Direct connection, about 120 ms, no relay needed despite the double NAT |
| Lab hostname lookup | Resolved through split DNS |
| Proxmox web UI | HTTP 200 |
| Wazuh dashboard | HTTP 302 (redirect to login) |
| NAS file sharing, TCP 445 | Open |

**In real use:** used it from another location away from home the same day, and it worked as tested.

## Security

- **No open ports.** Nothing is exposed to the internet.
- **Default deny.** Only my account can reach anything in the tailnet.
- **Device approval.** A stolen login alone can't add a device.
- **One-way access.** Devices on the home networks can't reach back into the tailnet. They don't have a route to it, the UniFi rules between networks are unchanged, and the policy doesn't let the router start connections.
- **Small attack surface on the router.** It is unprivileged, has no SSH server or other listening services besides Tailscale, and installs Debian security updates and Tailscale updates automatically.
- **Backup way in.** UniFi Teleport still works from my phone if this path is ever down.

## Problems and lessons

- **dnf5 syntax.** Older install guides use `dnf config-manager --add-repo`, which current Fedora rejects. The dnf5 form is `dnf config-manager addrepo --from-repofile=...`.
- **Routes didn't appear at first.** The laptop only had routes to the router itself. The subnets were advertised but not approved yet. Approving them in the admin console fixed it.
- **Linux needs `--accept-routes`.** Unlike other platforms, Linux ignores shared subnets unless told to use them.
- **Testing on the right network.** My first "away" test accidentally ran while still on home Wi-Fi. Checking the default gateway first caught it. I now confirm the network before trusting a remote-access test.
- **Removing a package doesn't always stop its process.** After removing the mail service, its main process was still running in memory and holding its port. Checking listening ports again after the change caught it, and I stopped the process.
- **Pasting into a terminal.** Copied text can carry hidden characters that break commands. Single-line commands and the terminal's sanitize option avoided it.

## Planned

- Build `relay-moss` on the trusted network, sharing only the NAS
- Add policy rules giving two other people the NAS file-sharing port only, then test that they can't reach anything else

## Notes

- IP addresses, subnets, and domain names are left out on purpose.
