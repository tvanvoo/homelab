# Hardware Standard Operating Procedures

These are the step-by-step procedures I follow for common hardware work in my lab. I wrote them the way a data center would: confirm the right device, check that nothing else depends on it, make the change, verify it, and document it.

## SOP 1: Before touching any hardware

1. **Know exactly what I'm changing and why.** Write it down before starting, the way a ticket would.
2. **Confirm the right device.** Check its label, name, or serial number against what I wrote down.
3. **Check what depends on it.** Know which services, VMs, or users go down while it's off, and plan for that.
4. **Make sure backups are current** before any change that could lose data.
5. **Shut down cleanly,** then switch off and unplug the power supply. Press the power button once to drain leftover power.
6. **Protect against static.** Use an anti-static wrist strap, or touch bare metal on the case first, and work on a non-carpeted surface.
7. **Have the right tools and replacement parts** ready before opening anything.

## SOP 2: Replacing a failed drive in a mirrored pair

1. **Confirm which drive failed** with SMART data or the storage system's status. Record its serial number.
2. **Confirm the other drive in the mirror is healthy.** Pulling the wrong drive, or a second failing one, loses data.
3. **Check the backup is current** before starting.
4. **Match the drive by serial number** before removing it. Bay order and labels can be wrong, so the serial number is the source of truth.
5. **Remove the failed drive** and install a replacement of equal or larger size.
6. **Add the new drive to the mirror** and start the rebuild.
7. **Monitor the rebuild until it finishes.** The data has no redundancy until then.
8. **Verify:** both drives show healthy, and SMART shows no errors on the new drive.
9. **Document** the failed drive's serial number, the replacement's serial number, the date, and the result.

## SOP 3: Replacing or adding RAM

1. **Check compatibility:** the motherboard's supported memory list, type, speed, and maximum capacity.
2. **Follow SOP 1** to power down safely.
3. **Install in the slots the manual says to use.** Slot order matters for dual-channel performance.
4. **Press each stick in until both clips lock.**
5. **Power on and confirm the full amount of RAM shows up** in the BIOS and the operating system.
6. **Test with Memtest** at default speeds before enabling any memory profile.
7. **Enable the memory profile if used, and test again** with a stress test.
8. **Document** what changed and the test results.

## SOP 4: Replacing a network cable

1. **Identify both ends** of the cable by its label and the switch port.
2. **Note the port's current state:** link speed and any errors.
3. **Test the suspect cable** with a cable tester if one is available.
4. **Replace the cable** and route it cleanly, without sharp bends or strain on the connectors.
5. **Label both ends** with the same ID.
6. **Verify the link:** the expected speed (for example, 1 Gbps, not 100 Mbps) and no errors on the port.
7. **Document** the port, cable ID, and result.

## SOP 5: After any hardware work

1. **Close up and reconnect** everything, then check every connector is fully seated.
2. **Power on and confirm the system boots** and the changed part works.
3. **Check temperatures and logs** for new warnings.
4. **Confirm dependent services are back up.**
5. **Update the documentation:** what changed, when, why, and the result.
