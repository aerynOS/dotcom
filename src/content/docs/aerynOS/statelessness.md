---
title: Statelessness
lastUpdated: 2026-12-07T12:00:00Z
description: What statelessness means in aerynOS, where the idea comes from, and why we build the OS this way
sidebar:
  order: 4
license: "CC-BY-SA-4.0"
copyright: "Copyright © 2025 aerynOS Developers"
---

aerynOS is a **stateless** operating system. The OS owns `/usr` and nothing else. Everything in `/etc` and `/var` belongs to you.

:::note[Stateless does not mean ephemeral]
"Stateless" does not mean your changes disappear on reboot, or that the system is read-only. Your configuration and data are kept as they are. Statelessness means the OS works without *any* state from you. It never writes into the places where your state lives.
:::

## What statelessness means

On most Linux distributions, the files that make up the OS sit next to the files you create and edit. A package might install `/etc/ssh/sshd_config`. You then change one line of it, and from then on that file is part OS and part yours. Over time `/etc` fills up with this mix of shipped defaults, partly edited defaults, leftovers from removed packages and real local configuration. Telling these apart is hard.

A stateless system draws a clear line between the two:

| Location | Owned by | What lives there |
| --- | --- | --- |
| `/usr` | The OS | Every file shipped by a package, including default configuration under `/usr/share/defaults` |
| `/etc` | You | Only the configuration you (or the administrator) chose to change |
| `/var` | You | Runtime and persistent data: logs, caches, databases, container images |
| `/home` | You | User data and per-user configuration |

Packages in aerynOS are **forbidden from shipping files outside `/usr`**. Software is patched or configured so that it works with nothing in `/etc` at all, reading its defaults from `/usr` instead. On a fresh install, `/etc` holds very little.

## Where the idea comes from

Red Hat first proposed a "stateless Linux" in 2004. The idea was developed most fully in Clear Linux OS, which is where aerynOS took many of its ideas from, and we keep refining them. Other projects have since taken up similar ideas, often called a "hermetic `/usr`".

This page covers everything you need to understand statelessness in aerynOS. For extra background, see the [Clear Linux stateless guide](https://github.com/clearlinux/clear-linux-documentation/blob/master/source/guides/clear/stateless.rst) in the archived Clear Linux documentation repository on GitHub.

## Why aerynOS is stateless

**No more merge conflicts on update.** On a traditional distribution, packages and administrators edit the same files in `/etc`. When an update ships a new version of a file you've changed, one side loses: either your edits get overwritten, or the new default is set aside for you to reconcile by hand, usually long after the update ran.

aerynOS has none of this. Packages only update files in `/usr`, and your files in `/etc` are never touched. There is nothing to merge, because the OS and you never write to the same file.

**Atomic updates and rollbacks.** Statelessness is what makes `moss`'s design possible. Every file the OS owns is under `/usr`, so a complete system state is just a `/usr` tree. `moss` builds a new tree from its content addressable store and swaps it into place in a single atomic operation. Rolling back means swapping an older tree back in.

If packages could write anywhere, a rollback would need to undo changes scattered across the filesystem, and it would risk throwing away your configuration along with the OS. Since the OS and your state are kept apart, `moss` can move between OS versions freely and leave your configuration as it is. See [Philosophy](/aerynos/philosophy/#atomic-updates) for more on how this works.

**You can see what you changed.** On aerynOS, a file in `/etc` exists because someone chose to put it there. Listing `/etc` gives you a short and accurate picture of how this machine differs from a stock install. This makes systems easier to audit, back up, debug and reproduce on another machine.

**Easy return to defaults.** Since shipped defaults are always in `/usr`, undoing a change is as simple as deleting your override. For example:

```bash
# Stop overriding the SSH daemon configuration
sudo rm /etc/ssh/sshd_config
```

The software then falls back to the default in `/usr/share/defaults`, which is always there and always matches the installed version.

**Sane defaults, everywhere.** A package that has to run with an empty `/etc` needs defaults that work out of the box. Statelessness makes us check and fix the defaults of every package we ship, rather than relying on each user to edit a config file after install.

## How aerynOS does it

A few parts of the aerynOS design go beyond simply keeping packages in `/usr`:

- **Atomic `/usr`.** Rather than updating `/usr` in place, `moss` builds each `/usr` as a complete, separate tree and swaps it in atomically, keeping earlier trees for rollback and for booting into older states.
- **Triggers instead of package scripts.** Packages cannot write to `/etc` or `/var` directly. When system files do need generating, `moss` runs triggers: transaction triggers in an isolated container that can only change the new `/usr` tree, and a small set of system triggers (for tools like `systemd-tmpfiles` and `systemd-sysusers`) that run after the transaction succeeds.
- **System accounts without `/etc/passwd` edits.** Packages define their users and groups through systemd `userdb` drop-ins in `/usr`, and fall back to `sysusers.d` only where needed. The long-term goal is to stop needing `/etc/passwd` and `/etc/group` altogether. See [System Accounts](/packaging/recipes/system-accounts/).

## Changing configuration

To change how a program behaves, put your change in `/etc`. The OS never writes there, so your change lasts through every update. There are two ways to do this.

### Use a drop-in, where the software supports it

Many programs read extra snippets from a `.d` directory, such as `/etc/sudoers.d` or `/etc/pam.d`. Create the directory if it does not exist and add a file that holds only the settings you want to change:

```bash
sudo mkdir -p /etc/sudoers.d
sudoedit /etc/sudoers.d/10-local
```

The program reads its defaults from `/usr/share/defaults` first, then applies your snippet on top.

### Otherwise, copy the default and edit it

If the program has no drop-in support, copy its default from `/usr/share/defaults` into the matching place under `/etc` and edit the copy:

```bash
sudo mkdir -p /etc/<program>
sudo cp /usr/share/defaults/<program>/<file> /etc/<program>/
sudoedit /etc/<program>/<file>
```

Your copy now replaces the default completely.

### Why drop-ins are better

A full copy fixes every setting at the moment you copied it. When a later update improves the default, your copy will not pick up the change. A drop-in holds only the lines you changed, so you keep getting the rest of the defaults as they are updated. Keep your changes as small as you can, and let the defaults handle everything else.

To undo either kind of change, delete your file from `/etc`. The program falls back to the default.

## Trade-offs

Statelessness is not free:

- **Patching upstream software.** Many programs expect their config in `/etc` and fail without it. Packagers sometimes need to patch software, or set build options, to make it read defaults from `/usr/share/defaults` or to work with no config at all.
- **Defaults are not where you might expect.** If you are used to editing files in `/etc` directly, it can be surprising to find `/etc/ssh` missing on a fresh install. The defaults are in `/usr/share/defaults/ssh`, and [Configuration Locations](/users/system-management/configuration-locations/) explains where to look.
- **`/usr` is managed by `moss`.** Each `moss` transaction replaces the whole tree, so changes made there by hand are not kept. To change configuration, override it in `/etc`. To add your own software, use `/opt` or `/usr/local` (a symlink to `/var/local`, so it is kept across updates). Anything that has to live in `/usr` itself needs to be [packaged](/packaging/workflow/) and installed with `moss`.
- **A full reset is not yet one command.** In principle, removing everything in `/etc` and `/var` would reset the OS. In practice, files like `/etc/fstab`, `/etc/machine-id`, `/etc/passwd` and your user accounts still live in `/etc` today, so do not wipe it. Reset individual programs by removing their overrides instead.

## For packagers

If you are writing a recipe for aerynOS:

- Install nothing outside `/usr`. Use the `%(vendordir)` macro (`/usr/share/defaults`) for default configuration. See [Using Macros](/packaging/macros/using-macros/).
- Make sure the software runs with an empty `/etc`. If it does not, patch it or add a default, usually under `%(vendordir)/<program>`.
- Use `userdb` or `sysusers.d` for system accounts, and `tmpfiles.d` for files and directories that must exist in `/etc` or `/var`, rather than creating them in a script.

## See also

- [Configuration Locations](/users/system-management/configuration-locations/): where defaults live and how to override them
- [Philosophy](/aerynos/philosophy/): how statelessness fits with atomic updates and rollbacks
- [System Accounts](/packaging/recipes/system-accounts/): managing users and groups the stateless way
