# 05 - No POST after a CPU upgrade, fixed with a BIOS update

| | |
|---|---|
| **System** | A friend's custom-built AM4 PC |
| **Category** | Hardware troubleshooting, firmware, compatibility |
| **Result** | Resolved by updating the BIOS using a spare older CPU, then installing the new CPU |

## Summary

A friend upgraded his CPU from a Ryzen 7 2700X to a Ryzen 7 5800X3D, and the PC wouldn't POST. I ruled out the cables and RAM, then installed a spare Ryzen 7 2700 of mine. The PC booted with it, which showed the board was fine and pointed to the new CPU. The motherboard's BIOS was older than support for the 5800X3D. I updated the BIOS with the spare CPU installed, put the new CPU back in, and the PC booted normally.

## Symptoms

- No POST after the CPU swap: the PC powered on but never got to the BIOS screen.

## Investigation

**1. Check the basics first.** I checked the hardware and every cable: CPU seated properly, power connectors, and anything that could have been knocked loose during the swap. Everything was correct.

**2. Rule out the RAM with known-good parts.** RAM is a common cause of no POST, so I swapped in known-good RAM. It still wouldn't POST, so the RAM wasn't the problem.

**3. Test with a known-good CPU.** I installed my spare Ryzen 7 2700, a CPU from the same generation as the original. The PC posted. That proved the motherboard, RAM, power supply, and cables all worked, and narrowed the problem to the new CPU.

**4. Check CPU support.** A newer CPU in an older motherboard often needs a BIOS update before the board can recognize it. I checked the board's BIOS version against when support for the 5800X3D was added. The installed BIOS was older, so it couldn't run the new chip.

## Root cause

The motherboard's BIOS predated support for the Ryzen 7 5800X3D, so the board couldn't start with it installed.

## Fix

1. With my spare Ryzen 7 2700 installed, updated the BIOS to a version that supports the 5800X3D.
2. Removed the spare CPU and installed the 5800X3D.

## Verification

The PC posted and booted normally with the new CPU.

## What I learned

- **Check the CPU support list before upgrading.** The motherboard maker lists which BIOS version each CPU needs. Updating the BIOS before the old CPU comes out avoids the problem entirely.
- **Known-good parts prove where a fault is.** Each swap ruled out one part. The spare CPU booting was the test that pointed straight at the cause.
- **Keep spare parts around.** Without an older CPU to boot the board, a BIOS update can be much harder on boards that need a working CPU to flash.
