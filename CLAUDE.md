# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Arch Linux dotfiles repository using dwm window manager. Custom forks of suckless tools (dwm, st, dvtm, dmenu, dwmblocks) and truetm live in their own repos, cloned into `~/code/<name>`. dwm and dwmblocks are installed per user into `~/.local` (see `setup/user-repos`), the others system-wide (see `setup/repos`).

## Commands

### Set up a machine
`archinstall/add-user <name>` creates a user, clones this repo into `~/newdotfiles` and runs `init` as that user; the guided Arch install runs it for the first user inside the chroot. After that, logging in offers the last phase.
```bash
./init               # system (until it has finished once on this machine) + user
                     # log out and back in: the next shell offers `init user-login`
./init system        # rerun one phase: system | user | user-login
./init user 30-node  # rerun only the named scripts of a phase
./init apps margin   # optional apps; `./init apps` lists them
./init system github-runner  # rerun one unit's part of a phase
```
A machine's roles are the names in `/etc/newdotfiles/roles`, one per line (`workstation`, `server`). After changing that file, `./init system` and `./init user` set up what the new roles ask for.
`user-login` (gh login with the token in gnome-keyring, ssh key upload) needs the keyring that PAM creates at login, so it runs after the relogin: `setup/user/90-pending-login` leaves a marker when it is not done yet, and `config/zsh/pending-setup.zsh` offers it at the tty login and in every terminal until `setup/user-login/10-github` removes the marker. A failing script does not stop the rest of its phase; failures are listed at the end. Every script can be rerun, so after a fix the phase is run again.

### Recompile suckless tools after changes
```bash
cd ~/code/dwm && make install         # per user, into ~/.local (also dwmblocks)
cd ~/code/st && make && sudo make install
```

### Packages
```bash
pis <pkg...>             # pacman install and add to `setup/packages` (`parus` for AUR → `setup/paru-packages`)
pkg-sync                 # list missing and extra packages (installed explicitly, not in the files); silent when in sync
pkg-sync install         # install the missing ones
pkg-sync remove [pkg...] # remove the extra ones; one another package needs is marked as a dependency
switch-kernel            # pick a kernel; installs it, sets GRUB's default and offers a reboot; the old one goes once the new one has booted
```
`pacman -S` / `paru -S` without recording is for trying things out; `pkg-sync` cleans that drift up later.


## Architecture

Everything a machine or a user needs is set up by `./init` from this repo: a new thing is reproducible when a phase script, a unit or an app installs it. Each script starts with a comment saying what it does and why; this file covers where things go.

### Directory Structure

- **`init`** - Entry point: `init [system | user | user-login | apps [name...]]`. Without a phase it runs `system` unless `/var/lib/newdotfiles/system-done` exists (written by `run-all` when the whole system phase succeeds), then `user`
- **`setup/`** - Everything that sets a machine or a user up. The phase names and paths in this file (`system/10-packages`, `lib/clone`, `packages`) are relative to it
  - **`run-all`** - Runs the scripts in a phase folder in name order (numbered prefixes set the order), then that phase of each of the machine's units, or only the named scripts or units. Exports `lib/zshenv` and `config/zsh/exports.zsh` first, so XDG paths and tool homes match the login shell before the first relogin. Scripts run with `setup/` as the working directory and reach the rest of the repo through `$DOTFILES`. Scripts that depend on an earlier one check for what they need and fail with a pointer to it
  - **`system/`** - Once per machine: packages, AUR packages, sources, `/etc` files, services
  - **`user/`** - Once per user before the relogin: links into the home, shell, node, ssh key, the per-user forks, the marker for `user-login`
  - **`user-login/`** - Once per user after the relogin: what needs the login keyring (gh login, key upload)
  - **`roles/`** - One file per role, naming the units a machine with that role gets (`workstation`: machines to work at; `server`: machines that host services). A machine can have several roles, and a unit named by several of them is set up once. What every machine gets is in the phase folders and package files
  - **`units/`** - One folder per unit, a self-contained piece of setup. Each part is optional: `packages` and `paru-packages`, and the executables `system`, `user` and `user-login`, run in the phase of that name. `lib/roles` prints the machine's roles, `lib/units` the units they name, `lib/wanted-packages repo|aur` the packages of the base files and those units (plus kernel and hardware packages for `repo`)
  - **`apps/`** - Optional per-user apps, one script per app, run by `./init apps <name>`
  - **`packages`**, **`paru-packages`** - Repo and AUR packages every machine gets
  - **`kept-packages`** - Packages installed by other means that stay; `pkg-sync` skips them
  - **`pip-packages`** - Packages for the pip venv, installed by `bin/setup-extras`
  - **`repos`** - Repos cloned into `~/code/<name>` (fetched over https, pushed over ssh) and installed system-wide by `system/50-sources`
  - **`user-repos`** - dwm and dwmblocks, cloned into each user's `~/code/<name>` and installed into `~/.local` by `user/50-sources`. A user with their own forks lists them in `~/.config/newdotfiles/repos` (untracked, same format); the repo in `user-repos` then becomes the remote `base`
  - **`lib/`** - Helpers for the scripts; the ones needed outside the repo (`update-grub`, `reboot-needed`) are copied into `/usr/local/bin` by the `system/` script that uses them
  - **`files/`** - What the system phase installs outside the home, one folder per destination, each installed by a `system/` script (rerun it after an edit). Files are copied, not linked: a link into the home would not load at boot, before `/home` is mounted
    - **`dkms/`** - Drivers built with DKMS, registered by a `system/` script on machines with the chip
    - **`systemd/`** - System units, copied into `/etc/systemd/system` by `system/70-services`
    - **`nginx/`** - nginx sites and `http.conf`, copied into `/etc/nginx/sites-enabled` by `system/60-nginx`
    - **`pacman-hooks/`** - pacman hooks, each installed by the `system/` script of its feature
    - **`containers/`**, **`mkinitcpio/`**, **`modprobe/`** - Into `/etc/containers`, `/etc/mkinitcpio.conf.d` and `/etc/modprobe.d`
- **`archinstall/`** - Fresh Arch Linux installation from the live USB. `install-encrypted` creates the first user through `add-user` (from a copy of the repo on the stick, since the chroot cannot see it); in the chroot `systemctl` only enables units and the udev reload is skipped; every `wheel` member has passwordless sudo
- **`config/`** - Application configs; `user/10-link-config` symlinks each app directory to `~/.config/`. User systemd units are in `config/systemd/user`
- **`claude/`** - Claude Code config. `user/10-link-claude` symlinks each entry individually into `~/.config/claude/`, which also holds untracked state
- **`bin/`** - User scripts, symlinked to `~/bin/`
- **`githooks/`** - Git hooks of this repo and the clones in `~/code` (`core.hooksPath`)
- **`autorandr/`** - Monitor profiles with postswitch hooks and the hotplug rule

### Status bar

dwmblocks' blocks are in `~/code/dwmblocks/blocks.h`; each runs a script from `bin/` (or `/usr/local/bin`) and many refresh on a signal (`pkill -RTMIN+<n> dwmblocks`), sent by whatever changes their state. A new block takes a signal not used in `blocks.h`.
