# 06 - No signs of life caused by loose power connectors

| | |
|---|---|
| **System** | A friend's custom-built PC |
| **Category** | Hardware troubleshooting, power and cabling |
| **Result** | Resolved by fully seating the motherboard and CPU power connectors |

## Summary

A friend's PC showed no signs of life. I checked the hardware and cables, and found two power connections that weren't right: the 24-pin motherboard power cable wasn't pushed in all the way, and the CPU power connector only had 4 of its 8 pins plugged in. I cleaned up the wiring, seated both connectors fully, and the PC started normally.

## Symptoms

- No signs of life when powered on.

## Investigation

**1. Start with the physical connections.** A PC that shows no signs of life at all usually has a power problem, so cables and connections were the first and easiest thing to check. I went through the hardware and reseated anything that looked off.

**2. Check that each connector is fully seated, not just plugged in.** Two power connections were wrong:

- **24-pin motherboard power:** plugged in but not pushed in all the way, so the clip hadn't locked.
- **8-pin CPU power:** this connector comes as two 4-pin halves (4+4), and only one half was plugged in, so only 4 of the 8 pins were connected.

## Root cause

The motherboard and CPU weren't getting proper power: the 24-pin connector was only partly seated, and the CPU power connector was missing half its pins.

## Fix

1. Cleaned up the cable routing so nothing was pulling on the connectors.
2. Fully seated the 24-pin connector until the clip locked.
3. Connected both halves of the 8-pin CPU power connector.

## Verification

The PC powered on and worked normally.

## What I learned

- **"Plugged in" and "fully seated" aren't the same.** A connector can look connected while it's only partly in. Check that the clip has locked.
- **Know the split connectors.** CPU power (4+4) and GPU power (6+2) cables come in pieces, and it's easy to connect only part of one.
- **Clean cable routing prevents problems.** Cables pulling at an angle can work connectors loose, and tidy routing makes problems easier to spot.
