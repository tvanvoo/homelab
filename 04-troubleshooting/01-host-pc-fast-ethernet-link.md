# Main desktop link negotiating at 100 Mbps

**Status:** Completed

## Summary

A wired PC on the lab switch was linking at Fast Ethernet (100 Mbps) instead of gigabit. Unplugging and re-plugging the patch cable restored gigabit.

## Symptoms

- In the UniFi topology view, my main desktop (`ws-velvet` in the screenshots) on switch port 3 showed a Fast Ethernet (FE) link.
- Every other wired device on the switch, including the Proxmox host, showed gigabit (GbE).

![Port 3 before the fix](../08-diagrams-and-screenshots/unifi-port3-before-fast-ethernet.jpg)

## Tests

- Compared the link speed of port 3 against the other wired ports in UniFi. Only port 3 was limited to 100 Mbps, so the problem was specific to that connection and not to the switch or the network as a whole.
- Noted what was unique about that connection: it used a flat Cat7 patch cable, unlike the other links. That made the cable or its connection the main suspect.
- Reseated the cable by unplugging it and plugging it back in.

## Root cause

Not fully confirmed. Gigabit Ethernet needs all four wire pairs, and a connection with a poor contact can still link, but only at 100 Mbps, which uses two pairs. Because the link came back at gigabit after reseating the same cable, the most likely cause is a poorly seated connector or a bad autonegotiation, not a permanently faulty cable. The flat Cat7 cable is still worth watching.

## Fix

Unplugged the patch cable and plugged it back in. The link renegotiated at gigabit.

## Verification

After reseating the cable, UniFi shows port 3 at gigabit (GbE), matching the other wired devices.

![Port 3 after the fix](../08-diagrams-and-screenshots/unifi-wired-topology.jpg)

## Lessons learned

- A link that negotiates below the expected speed is a common sign of a physical-layer problem, so check the cable and connectors first.
- Reseating a cable is a quick first test before replacing anything.
- If the slow link comes back, replace the cable (a flat Cat6 is on hand) to tell a bad cable from a one-time glitch.
- After installing or moving any cable, check the negotiated speed. A link can be up and still be slower than it should be.
