# Networking

**Status:** In Progress

The lab network is built on a UniFi gateway, switch, and access point, with the network split into five VLANs so that lab experiments cannot reach the systems that matter. Hardware details are in [01-hardware](../01-hardware/).

## Design goals

- **Segmentation:** keep the lab, trusted devices, guests, IoT devices, and management systems on separate networks.
- **Least privilege:** traffic between networks is blocked by default and allowed only where something needs it.
- **Stable addressing:** infrastructure that other systems depend on gets a fixed address through a DHCP reservation.

## Networks

| Network | Purpose | What lives here |
|---|---|---|
| Network 1 | Management and security tooling | Wazuh manager VM (`siem-quartz`) |
| Network 2 | Trusted devices and data | NAS container (`vault-cobalt`) |
| Network 3 | Guests, internet access only | Guest devices |
| Network 4 | Smart-home and other low-trust devices | IoT devices |
| Network 5 | Lab experiments and testing | Proxmox host, lab VMs and containers |

## How Proxmox connects

The Proxmox host sits on Network 5. Its switch port is assigned to that network in UniFi and is not set up as a trunk. Instead, the Proxmox bridge is VLAN-aware, and I set a VLAN tag on each guest's network interface inside Proxmox. The Wazuh VM is tagged for Network 1, the NAS container for Network 2, and lab guests stay on Network 5. One physical host can then serve several networks, and the firewall keeps them apart. More in [03-proxmox-virtualization](../03-proxmox-virtualization/).

## Firewall policy

Rules are managed in the UniFi gateway using its zone-based firewall.

| From | To | Policy |
|---|---|---|
| Network 5 (lab) | Network 1 | Blocked by default |
| Lab agents (Network 5) | Wazuh manager (Network 1) | **Allowed**, TCP 1514 and 1515 only |
| Network 3 (guest) | Other internal networks | Blocked with UniFi's network isolation setting. Internet access only |
| Network 4 (IoT) | Other internal networks | Blocked with the same network isolation setting |

The lab network is the least trusted place I run experiments, so it is not allowed to reach Network 1 broadly. The one exception is the traffic Wazuh agents need:

- **TCP 1515:** agent enrollment (registering with the manager)
- **TCP 1514:** agent-to-manager event traffic

Everything else from Network 5 to the Wazuh manager stays blocked. See [05-wazuh-security-monitoring](../05-wazuh-security-monitoring/) for how the agent uses this path.

## Addressing and naming

- The Wazuh manager has a DHCP reservation in UniFi so its address never changes. Agents depend on it, so a changing address would break them.
- A UniFi local DNS record gives the Proxmox web interface a friendly name, so I don't have to remember an IP address and port.

## Remote access

My apartment's gateway sits behind a building router I can't configure (a double NAT), so a traditional VPN that needs an open port won't work. I use two options that only make outbound connections.

- **Tailscale (main):** a subnet router container on the management network gives my laptop access to all internal networks from anywhere, with no ports opened, default-deny access rules, and split DNS for lab hostnames. Full write-up: [Remote access with Tailscale](tailscale-remote-access.md).
- **UniFi Teleport (backup):** admin access from my phone.

Access for two other people in my household is planned through a second Tailscale container on the trusted network that reaches only the NAS.

**Why not plain WireGuard:** one side of the tunnel has to be reachable from the internet on an open UDP port. Here that would mean port forwarding on the building's router, which I can't do. Tailscale makes outbound connections and uses NAT traversal, falling back to relays, so it works behind the building's router.

## Testing

- Used a temporary container to confirm VLAN tagging and firewall behavior before relying on them. It has since been stopped.
- Built a Debian container as the first Wazuh agent on Network 5. It registered with the manager through the allowed ports and shows as Active in the Wazuh dashboard.

## Diagram

See [08-diagrams-and-screenshots](../08-diagrams-and-screenshots/) for the physical topology. A VLAN and firewall diagram is planned.

## Notes

- IP addresses, subnets, VLAN IDs, and domain names are left out on purpose.
