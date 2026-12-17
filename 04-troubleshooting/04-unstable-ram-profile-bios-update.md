# 04 - Unstable RAM speed profile fixed by a BIOS update

| | |
|---|---|
| **System** | A friend's custom-built PC |
| **Category** | Hardware troubleshooting, memory, firmware |
| **Result** | Resolved by updating the BIOS; RAM now runs stable with its speed profile enabled |

## Summary

A friend's PC was unstable with the RAM's speed profile turned on. I first proved the RAM itself was healthy by testing it at default settings. With bad RAM ruled out, I updated the BIOS, turned the profile back on, and confirmed stability with stress tests and then real use in games.

## Symptoms

- The system was unstable with the RAM speed profile enabled.

## Investigation

**1. Separate a bad part from a bad setting.** Instability with a RAM profile on can mean the RAM is faulty, or that the profile isn't running reliably on that system. Those need different fixes, so I had to find out which it was before changing anything.

**2. Test the RAM at default settings.** I turned the profile off and ran Memtest. It came back clean, so the RAM itself was healthy. That pointed to the profile not running reliably on this system, not to a hardware fault.

**3. Look at the firmware.** With the RAM ruled out, the next likely cause was the BIOS. Memory stability with speed profiles depends on the motherboard's firmware, so an older BIOS version was a reasonable suspect.

## Root cause

The BIOS version on the motherboard didn't run the RAM's speed profile stably. After the update, the same RAM ran stable with the same profile, which points to the old BIOS as the cause.

## Fix

1. Updated the motherboard BIOS to the newer version.
2. Turned the RAM speed profile back on.

## Verification

1. Ran memory stress tests with the profile enabled. They passed.
2. Played games to test under real-world load. The system stayed stable.

## What I learned

- **Prove the hardware before blaming it.** Testing the RAM at default settings first meant I didn't replace good RAM that would have shown the same problem.
- **Firmware matters for stability.** Hardware that's fine on its own can still be unstable if the BIOS doesn't handle its settings well.
- **Verify in two stages.** A stress test checks the hardware hard and fast, and real use confirms it holds up the way the person actually uses it.
