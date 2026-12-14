# Diagrams and Screenshots

**Status:** In Progress

Diagrams and screenshots that show how the lab is built. Each image has a short caption explaining what it demonstrates.

## Names in the screenshots

Device and network names in the screenshots and throughout these docs are anonymized.

| Name | What it is |
|---|---|
| `ISP` | Internet provider (outer router belongs to the building) |
| `gw-cedar` | UniFi Cloud gateway |
| `sw-ember` | USW Lite 8 PoE switch |
| `ap-01` | U7 Lite access point |
| `hv-oxide` | The Proxmox host |
| `vault-cobalt` | The NAS container |
| `siem-quartz` | The Wazuh server VM |
| `relay-flint` | The Tailscale subnet router container |
| `relay-moss` | The planned Tailscale router for NAS-only access |
| `probe-birch` | The test Wazuh agent container |
| `ws-velvet` | My main desktop |
| `ws-saffron` | A household member's PC (not part of the lab) |
| `wifi-a` | Main wireless network |
| `wifi-b` | IoT wireless network |
| `media-onyx`, `phone-lilac`, `laptop-pearl`, `phone-coral` | Household wireless devices (not part of the lab) |
| `sensor-mica` | Smart thermostat on the IoT wireless network |

## UniFi topology

![UniFi topology](unifi-topology.png)

The full UniFi topology view, labeled by network. A color-coded badge under each device shows which network (VLAN) it is on, and the legend in the top-left matches the colors to the networks. The internet connection comes in through the gateway to a single switch. Wired to the switch are my main desktop, a household member's PC, the Proxmox host, and the access point.

The NAS container, the Wazuh server, and the Tailscale router also appear as wired clients, but they aren't separate machines. They are guests on the Proxmox host that share its single switch port, each tagged onto its own network in Proxmox, so UniFi sees each one as its own device.

On the wireless side, household devices connect to the main wireless network, and the thermostat connects to a separate IoT wireless network, which is isolated from the other networks.

## Per-network views

UniFi can filter the topology to one network at a time. Each view is titled with its network and uses the same color as the badges in the full view. The gateway, switch, and access point appear in every view because they carry traffic for all networks. The guest network is left out because nothing on it is part of the lab.

### Network 1: management

![Network 1 topology](unifi-network1-management.png)

The management network holds the access point, my main desktop, the Wazuh server, and the Tailscale router. The Wazuh server and Tailscale router are guests on the Proxmox host, tagged onto this network in Proxmox.

### Network 2: trusted

![Network 2 topology](unifi-network2-trusted.png)

The trusted network holds the NAS container and everyday household devices: a household member's PC on a wire, plus phones, a laptop, and a streaming device on the main wireless network (`wifi-a`). It can't reach the lab network, which keeps household devices and the NAS away from lab experiments.

### Network 4: IoT

![Network 4 topology](unifi-network4-iot.png)

The IoT network has a single device, a smart thermostat on its own wireless network (`wifi-b`) on 2.4 GHz. UniFi's network isolation keeps it from reaching any other network.

### Network 5: lab

![Network 5 topology](unifi-network5-lab.png)

The lab network holds the Proxmox host itself. Its guests are tagged onto other networks, so the host is the only device here while the test agent container is stopped. Lab experiments go on this network because it is blocked from reaching the management network, except for the Wazuh agent ports.

## Port 3 before the cable fix

![Port 3 negotiating Fast Ethernet](unifi-port3-before-fast-ethernet.jpg)

My main desktop on switch port 3 negotiated Fast Ethernet (100 Mbps) while the other wired devices ran at gigabit. Reseating the patch cable fixed it. Full write-up: [Main desktop link negotiating at 100 Mbps](../04-troubleshooting/01-host-pc-fast-ethernet-link.md).

## Port 3 after the cable fix

![Port 3 at gigabit](unifi-wired-topology.jpg)

The same view after reseating the cable. Every wired device, including port 3, negotiates gigabit.

## Other diagrams

- [Remote access with Tailscale](../02-networking/tailscale-remote-access.md#design): how my laptop reaches the lab from anywhere through the subnet router.

## Network diagrams

Drawn in Mermaid, which GitHub renders directly from the text in this file. Colors match the network badges in the screenshots.

### Networks and firewall policy

```mermaid
flowchart TB
    isp["Internet"] --> bldg["Building router<br/>(outer NAT, no access)"]
    bldg --> gw["gw-cedar: UniFi gateway<br/>routes between networks and enforces<br/>the zone-based firewall"]

    n1["Network 1: management<br/>ws-velvet, ap-01<br/>siem-quartz (Wazuh)<br/>relay-flint (Tailscale router)<br/>can reach the other networks"]
    n2["Network 2: trusted<br/>vault-cobalt (NAS)<br/>household devices on wifi-a<br/>blocked from Network 5"]
    n3["Network 3: guest<br/>visitor devices<br/>internet only, isolated"]
    n4["Network 4: IoT<br/>sensor-mica on wifi-b<br/>isolated"]
    n5["Network 5: lab<br/>hv-oxide (Proxmox host)<br/>probe-birch (test agent)<br/>blocked from Network 1, except<br/>Wazuh agents on TCP 1514/1515"]

    gw --> n1
    gw --> n2
    gw --> n3
    gw --> n4
    gw --> n5

    classDef mgmt fill:#3a2e14,stroke:#e6aa3c,color:#f2f2f2
    classDef trusted fill:#16301f,stroke:#50be78,color:#f2f2f2
    classDef guest fill:#24272c,stroke:#8c96a5,color:#f2f2f2
    classDef iot fill:#2a1f3a,stroke:#af7deb,color:#f2f2f2
    classDef lab fill:#3a1c1a,stroke:#eb695f,color:#f2f2f2
    class n1 mgmt
    class n2 trusted
    class n3 guest
    class n4 iot
    class n5 lab
```

The gateway routes between five networks and enforces the firewall between them. Each box lists what lives on that network and the main rule that applies to it. The lab network is the least trusted, so it can't reach the management network except for the two ports Wazuh agents need. Details: [02-networking](../02-networking/).

### Proxmox bridge and VLAN tagging

```mermaid
flowchart TB
    sw["sw-ember switch port<br/>native: Network 5<br/>tagged traffic for other networks passes through"]
    sw --- nic["hv-oxide physical NIC"]
    nic --- br["vmbr0<br/>VLAN-aware Linux bridge"]
    br --- host["Proxmox host itself<br/>untagged, Network 5"]

    br -- "tag: Network 1" --- siem["siem-quartz<br/>VM 102"]
    br -- "tag: Network 1" --- relay["relay-flint<br/>CT 107"]
    br -- "tag: Network 2" --- nas["vault-cobalt<br/>CT 100"]
    br -- "Network 5" --- probe["probe-birch<br/>CT 103"]

    classDef mgmt fill:#3a2e14,stroke:#e6aa3c,color:#f2f2f2
    classDef trusted fill:#16301f,stroke:#50be78,color:#f2f2f2
    classDef lab fill:#3a1c1a,stroke:#eb695f,color:#f2f2f2
    class siem,relay mgmt
    class nas trusted
    class host,probe lab
```

One physical network cable carries several networks. The Proxmox host itself sits on Network 5, the switch port's native network. Each VM and container gets a VLAN tag on its virtual network card, and the VLAN-aware bridge sends its traffic onto the matching network. Details: [03-proxmox-virtualization](../03-proxmox-virtualization/).

### Wazuh data flow

```mermaid
flowchart LR
    subgraph n5["Network 5: lab"]
        probe["probe-birch<br/>Wazuh agent"]
    end
    subgraph gwbox["gw-cedar firewall"]
        rule["Network 5 to Network 1: blocked<br/>except to siem-quartz on<br/>TCP 1515 and TCP 1514"]
    end
    subgraph n1["Network 1: management"]
        subgraph siem["siem-quartz (all-in-one)"]
            mgr["Wazuh manager<br/>analyzes events, applies rules"]
            idx["Wazuh indexer<br/>stores alerts"]
            dash["Wazuh dashboard<br/>HTTPS"]
        end
    end
    admin["Admin browser<br/>ws-velvet, or my laptop<br/>through relay-flint"]

    probe -- "1. enrollment, TCP 1515" --> rule
    probe -- "2. events, TCP 1514" --> rule
    rule --> mgr
    mgr --> idx --> dash
    admin -- "HTTPS" --> dash

    classDef mgmt fill:#3a2e14,stroke:#e6aa3c,color:#f2f2f2
    classDef lab fill:#3a1c1a,stroke:#eb695f,color:#f2f2f2
    class mgr,idx,dash mgmt
    class probe lab
```

An agent on the lab network first enrolls with the manager on TCP 1515, then sends events on TCP 1514. The firewall allows only those two ports from the lab to the Wazuh server. The manager applies its rules, the indexer stores the alerts, and I review them in the dashboard. Details: [05-wazuh-security-monitoring](../05-wazuh-security-monitoring/).

### NAS and storage layout

```mermaid
flowchart TB
    nvme["250 GB NVMe SSD<br/>Proxmox OS"]
    ssd["500 GB SATA SSD<br/>VM and container disks"]
    hdd2["2 x 2 TB HDD<br/>mirrored pair"]
    hdd1["2 x 1 TB HDD<br/>mirrored pair"]

    ssd --> guests["Guest disks<br/>siem-quartz, relay-flint,<br/>probe-birch, vault-cobalt"]
    hdd2 -- "NAS data" --> nas["vault-cobalt<br/>NAS container, Network 2"]
    guests -- "scheduled backups" --> hdd1

    nas --> a["Admin area<br/>(me)"]
    nas --> b["Private area<br/>(second user)"]
    nas --> c["Shared area<br/>(photos)"]

    clients["Devices on Network 2<br/>Windows, macOS, Linux"] -- "SMB, TCP 445" --> nas
    remote["My laptop away from home<br/>through relay-flint"] -- "SMB, TCP 445" --> nas
    planned["Planned: two other people<br/>through relay-moss, NAS only"] -. "SMB, TCP 445" .-> nas

    classDef trusted fill:#16301f,stroke:#50be78,color:#f2f2f2
    classDef drive fill:#1f2a38,stroke:#5a8fd6,color:#f2f2f2
    classDef plan fill:#24272c,stroke:#8c96a5,color:#d0d4da,stroke-dasharray: 5 5
    class nas trusted
    class nvme,ssd,hdd2,hdd1 drive
    class planned plan
```

Each drive in the Proxmox host has one job. The NAS container serves its mirrored data pair over SMB, with separate areas per user and a shared photo area. Guest backups go to a second mirrored pair, so a single failed drive in either pair loses nothing.

### Physical hardware

```mermaid
flowchart LR
    isp["ISP"] --> bldg["Building router<br/>(outer NAT)"]
    bldg --> gw["gw-cedar<br/>UniFi Cloud gateway"]
    gw --> sw["sw-ember<br/>USW Lite 8 PoE switch"]

    sw --> ap["ap-01<br/>U7 Lite access point"]
    sw -- "port 3, gigabit" --> velvet["ws-velvet<br/>main desktop<br/>Ryzen 7 7700X, RTX 5080, 32 GB"]
    sw -- "port 6, gigabit" --> saffron["ws-saffron<br/>household PC, not part of the lab"]
    sw -- "port 8, gigabit" --> oxide

    subgraph oxide["hv-oxide: Proxmox host (headless)"]
        direction TB
        cpu["Intel Core i5-7600K, 4 cores<br/>16 GB RAM<br/>GTX 1060 6 GB"]
        disks["250 GB NVMe, 500 GB SATA SSD<br/>2 x 2 TB HDD mirror<br/>2 x 1 TB HDD mirror"]
    end

    ap -. "Wi-Fi" .-> laptop["Admin laptop<br/>Fedora"]
    ap -. "Wi-Fi" .-> wifi["Household and IoT<br/>wireless devices"]
```

Everything hangs off one gateway and one 8-port switch. The Proxmox host is headless and managed from my laptop. Hardware details: [01-hardware](../01-hardware/).

