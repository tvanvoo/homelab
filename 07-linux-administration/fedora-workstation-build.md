# Fedora Workstation Build

**Status:** Completed

My admin laptop runs Fedora 44 with a hand-built desktop: the mango tiling window manager, the noctalia shell, kitty, and fish. I built it from a minimal install, rebuilt it to add disk encryption, and fixed the problems that came up along the way. It's the machine I manage the whole lab from.

## The setup

| Piece | What I use |
|---|---|
| Base install | Fedora 44 Everything ISO (minimal), so nothing is installed that I didn't choose |
| Disk | Full-disk encryption (LUKS) |
| Window manager | mango, a Wayland tiling window manager |
| Shell and bar | noctalia (launcher, panels, wallpaper picker) |
| Login screen | SDDM with a custom dark green theme |
| Terminal and shell | kitty and fish |
| Look | Bibata cursor theme, Noto Sans Mono font, fastfetch |
| Desktop apps | Discord and Spotify as Flatpaks |
| Admin tools | Git, the GitHub CLI, Tailscale, SSH |

**Hardware upgrade:** the laptop shipped with 4 GB of RAM. I added a 16 GB module for 20 GB total, enough to run the desktop, a browser, and admin tools at once.

## Why I rebuilt it

The first install worked, but I hadn't turned on disk encryption during setup. This laptop travels, and without encryption anyone who got hold of it could read everything on the disk. Encryption on Fedora is easiest to set at install time, so I wiped the laptop and reinstalled with full-disk encryption.

I kept a backup of my configuration files (dotfiles) in Git on my home NAS, so the rebuild only had to restore them, not recreate them.

## How I rebuilt it

1. Installed Fedora 44 from the minimal ISO with full-disk encryption on.
2. Tried the community install script I had used the first time. It failed repeatedly on the fresh install, so I stopped using it.
3. Installed mango and noctalia myself from the package repositories, then ran a full system update.
4. Installed the cursor theme by hand into `~/.local/share/icons` and the font from the Fedora repositories.
5. Restored my dotfiles from the Git backup on the NAS into `~/.config`.
6. Worked through the problems below until the config loaded with no errors or warnings.

## Problems and fixes

### mango config used old setting names

**Symptom:** after restoring my dotfiles, mango reported errors. My backup came from an older mango release, and the installed version (0.19.12) had renamed several settings.

**Fix:** ran the migration script mango ships to convert old setting names to new ones, then checked the result with `mango -p`, which parses the config and reports problems without restarting anything.

### Paths pointing at someone else's home folder

**Symptom:** reloading the config showed an error box. Parts of the config came from the original author's setup and still pointed at a home folder that doesn't exist on my machine.

**Fix:** searched the config files and the GTK file manager bookmarks for the old path and replaced it with mine. The reload then ran clean.

### Duplicate scroll-wheel bindings

**Symptom:** `mango -p` warned about two conflicting scroll-wheel bindings.

**Fix:** found the two lines in `bind.conf` and commented out the duplicates. The config then loaded with no warnings.

### Keybinds that launched nothing

**Symptom:** some app shortcuts did nothing, because the original config expected apps to be installed differently.

**Fix:** pointed the Discord shortcut at its Flatpak (`flatpak run ...`) and set my own browser shortcut.

### Monitor rules for a desktop, not a laptop

**Symptom:** the layout rules referred to desktop monitor names, and the laptop's own screen wasn't configured.

**Fix:** found the laptop panel's name (`eDP-1`, 1920x1080 at 60 Hz) and added a monitor rule and per-workspace layout rules for it.

### A helper script that broke the config

**Symptom:** pressing one keybind made `mango -p` report two unknown settings. The bind ran a "recording mode" script from the original setup. The script edited the config with `sed` but wrote back the old setting names, which the newer mango rejects. Running it once undid the migration on two lines.

**Diagnosis:** read the script before running it again, then checked the exact lines it touched with `grep -n`.

**Fix:** disabled the keybind first so it couldn't fire again, then corrected the two lines with `sed`, deleted the script's leftover state file, and confirmed `mango -p` came back clean.

**Lesson:** read a script before running it, especially one that edits config files. And stop the thing that's causing damage before repairing what it broke.

### Shell differences

- **Bash syntax in fish:** fish rejects bash-style `name=value` assignments and `$(...)`, so I rewrote a folder-setup loop in fish syntax using `set` and `string`.
- **Wildcards in fish:** fish expands `*.md` itself and stops if nothing matches, so `grep --include=*.md` failed until I quoted it: `--include='*.md'`.
- **Pasting into the terminal:** copied text sometimes carried hidden characters, which showed up as `^[[200~` and broke the command. Retyping it, or using kitty's sanitize-on-paste, fixed it.
- **A stuck terminal:** `less` got suspended in the background. `fg` brings it back, and `q` quits.

### SSH from kitty to servers

**Symptom:** on the Proxmox host, `clear` failed with `'xterm-kitty': unknown terminal type`, and an interactive container shell froze.

**Fix:** connected with `kitten ssh` instead of plain `ssh`, which copies kitty's terminal definition to the server.

## Result

`mango -p` reports no errors or warnings, every keybind does what it's meant to, and I keep a keybind cheat sheet generated from the live config with a one-line command:

```
grep -E '^(bind|mousebind|axisbind)=' ~/.config/mango/bind.conf | sed 's/^[a-z]*=//' | column -s, -t
```

The laptop is encrypted, fully updated, and set up as my admin workstation for the lab, including remote access over Tailscale.
