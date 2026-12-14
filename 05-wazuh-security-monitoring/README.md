# Wazuh Security Monitoring

**Status:** In Progress

I run Wazuh, an open-source SIEM and endpoint security platform, to learn hands-on how security monitoring works: collecting events from machines, turning them into alerts, and investigating them. So far I have the server running and one agent reporting in.

## Architecture

- **Wazuh server:** a VM on Network 1 that runs the manager, indexer, and dashboard together (an all-in-one deployment).
- **Agent:** a lightweight container on Network 5 that sends its events to the server.
- **Firewall:** Network 5 is blocked from Network 1 by default. The only exception is the agent traffic, TCP 1514 (events) and TCP 1515 (enrollment). See [02-networking](../02-networking/).

Keeping the lab and the monitoring server on separate networks means a compromised lab machine can report to the SIEM but can't reach anything else on the management network.

## Deployment

| Component | Details |
|---|---|
| Server | VM `siem-quartz`, 2 vCPU, 4 GB RAM, 50 GB disk |
| OS | Ubuntu Server 24.04 LTS, the OS Wazuh documents as supported |
| Install type | All-in-one: manager, indexer, and dashboard on one VM |
| Addressing | DHCP reservation in UniFi, so agents always find the same address |
| First agent | `probe-birch`, a Debian container with 1 core, 512 MB RAM, and 4 GB disk |

More on the VM and container setup in [03-proxmox-virtualization](../03-proxmox-virtualization/).

I also grew the server's root filesystem from about 24 GB to about 48 GB usable, because the Wazuh indexer needs room for its data.

## First agent

I built a container on the lab network, installed the Wazuh agent, and registered it with the server. It now shows as **Active** in the Wazuh dashboard, which confirms the whole path works: the container, the firewall exception, enrollment, and event delivery.

## Problems and fixes

- **Missing package:** the agent install needed the `lsb-release` package, which wasn't in the container. I installed it and re-ran the install.
- **Unreplaced placeholder:** the agent's config file, `/var/ossec/etc/ossec.conf`, still had the literal text `MANAGER_IP` where the server address belongs, so the agent couldn't find the manager. I replaced it with the server's address and restarted the agent.

## Planned

What I want to learn next, roughly in this order:

- Generate test events and see them become alerts
- Learn how rules and alerts work
- File integrity monitoring (FIM)
- Vulnerability detection
- Authentication monitoring (logins and failed logins)
- Build custom dashboards
- Add more endpoints as agents

## Diagram

A data flow diagram (agents to server, with the firewall exception) is planned for [08-diagrams-and-screenshots](../08-diagrams-and-screenshots/).

## Notes

- IP addresses and domain names are left out on purpose.
