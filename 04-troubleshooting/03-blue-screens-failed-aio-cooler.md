# 03 - Blue screens and hard freezes caused by a failed AIO cooler

| | |
|---|---|
| **System** | A friend's custom-built Windows gaming PC |
| **Category** | Hardware troubleshooting, cooling |
| **Result** | Resolved by replacing the failed AIO liquid cooler with an air cooler |

## Summary

A friend's PC was blue-screening and freezing completely. I reproduced the problem while logging hardware sensors, which showed high temperatures before the crash. A physical inspection found nothing out of place, so I checked the cooling directly and found the AIO liquid cooler wasn't working. Swapping in an air cooler fixed the problem.

## Symptoms

- Blue screen crashes (BSOD)
- Hard freezes that needed a forced restart

## Investigation

**1. Reproduce the problem.** Before changing anything, I ran the PC to see the problem for myself and confirm what was happening.

**2. Rule out software first.** I installed pending updates and updated the drivers, since those are quick, low-risk fixes and a common cause of blue screens.

**3. Log the hardware while it runs.** I ran HWiNFO to log temperatures and other sensor readings. Temperatures were high, and the PC crashed once a game started. Having the log running meant I had data from the moment it crashed, not just a guess.

**4. Inspect the hardware.** The high temperatures pointed to cooling, so I shut the PC down, unplugged it, and opened it up to check for anything loose, disconnected, or out of place. Everything looked correct.

**5. Check the cooler itself.** With the inside looking right, I powered the PC back on and checked the AIO. It wasn't working.

## Root cause

The AIO liquid cooler had failed, so the CPU wasn't being cooled. When a game put load on the CPU, it overheated, which caused the blue screens and freezes.

## Fix

I replaced the AIO with an air CPU cooler.

## Verification

After the swap, the PC worked normally.

## What I learned

- **Log while reproducing.** Running HWiNFO during the crash pointed to temperatures right away, instead of chasing software causes.
- **Looking fine isn't the same as working.** The cooler was installed correctly and nothing looked wrong inside. It only showed up as the problem once I checked whether it was actually working.
- **Easy checks first, then hardware.** Updates and drivers were quick to rule out, and the sensor data told me when it was time to open the case.
