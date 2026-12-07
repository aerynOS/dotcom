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

Red Hat first proposed the idea of a "stateless Linux" in 2004. Several projects have explored it since. The most complete version ran in **Clear Linux OS**, Intel's performance-focused distribution. Members of the aerynOS team worked on and with Clear Linux and Solus. aerynOS follows the Clear Linux model closely, and we keep refining it.

Clear Linux stated the goal as an OS that "functions without excessive user configuration or customization". Its rules will look familiar:

- `/usr` was managed by the OS, and any file you wrote there could be removed by the next update.
- `/etc`, `/var`, `/opt`, `/home` and `/usr/local` belonged to the user.
- Shipped defaults lived in `/usr/share/defaults` and served as templates. To customise a program, you copied its default into `/etc` and edited the copy.
- User configuration was meant to hold "the minimal set of desired changes", and to rely on the defaults for everything else.
- Since the OS never touched `/etc` or `/var`, deleting them returned the system to how it was just after installation.

Intel discontinued Clear Linux in 2025. Its [stateless documentation](https://clearlinux.github.io/clear-linux-documentation/guides/clear/stateless.html) is still available as an archive and is worth reading for background. Other projects have since taken up similar ideas, often called a "hermetic `/usr`".

## Why aerynOS is stateless

### No more merge conflicts on update

On a traditional distribution, when a package updates a config file you have edited, the package manager has to choose. It can overwrite your changes, keep your file and drop the new default somewhere like `.rpmnew` or `.pacnew`, or stop and ask you mid-update. Each choice leaves you with a 3-way merge to sort out by hand, often long after the update ran.

aerynOS has none of this. Packages only update files in `/usr`, and your files in `/etc` are never touched. There is nothing to merge, because the OS and you never write to the same file.

### Atomic updates and rollbacks

Statelessness is what makes `moss`'s design possible. Every file the OS owns is under `/usr`, so a complete system state is just a `/usr` tree. `moss` builds a new tree from its content addressable store and swaps it into place in a single atomic operation. Rolling back means swapping an older tree back in.

If packages could write anywhere, a rollback would need to undo changes scattered across the filesystem, and it would risk throwing away your configuration along with the OS. Since the OS and your state are kept apart, `moss` can move between OS versions freely and leave your configuration as it is. See [Philosophy](/aerynos/philosophy/#atomic-updates) for more on how this works.

### You can see what you changed

On aerynOS, a file in `/etc` exists because someone chose to put it there. Listing `/etc` gives you a short and accurate picture of how this machine differs from a stock install. This makes systems easier to audit, back up, debug and reproduce on another machine.

### Easy return to defaults

Since shipped defaults are always in `/usr`, undoing a change is as simple as deleting your override:

```bash
# Stop overriding the SSH daemon configuration
sudo rm /etc/ssh/sshd_config
```

The software falls back to the default in `/usr/share/defaults`, which is always there and always matches the installed version.

### Sane defaults, everywhere

A package that has to run with an empty `/etc` needs defaults that work out of the box. Statelessness makes us check and fix the defaults of every package we ship, rather than relying on each user to edit a config file after install.

## How aerynOS builds on the Clear Linux model

aerynOS keeps the core rules of the Clear Linux approach and goes further in a few areas:

- **Atomic `/usr`.** Clear Linux updated `/usr` in place with `swupd`. aerynOS builds each `/usr` as a complete, separate tree and swaps it in atomically, keeping earlier trees for rollback and for booting into older states.
- **Triggers instead of package scripts.** Packages cannot write to `/etc` or `/var` directly. When system files do need generating, `moss` runs triggers: transaction triggers in an isolated container that can only change the new `/usr` tree, and a small set of system triggers (for tools like `systemd-tmpfiles` and `systemd-sysusers`) that run after the transaction succeeds.
- **System accounts without `/etc/passwd` edits.** Packages define their users and groups through systemd `userdb` drop-ins in `/usr`, and fall back to `sysusers.d` only where needed. The long-term goal is to stop needing `/etc/passwd` and `/etc/group` altogether. See [System Accounts](/packaging/recipes/system-accounts/).
- **Prefer drop-ins to copies.** Where software supports drop-in directories, such as `/etc/ssh/sshd_config.d` or `/etc/sudoers.d`, use them rather than copying a whole default file into `/etc`. A full copy freezes every setting at the time you copied it, so you miss later improvements to the defaults. A drop-in holds only the lines you changed.

## Trade-offs

Statelessness is not free:

- **Patching upstream software.** Many programs expect their config in `/etc` and fail without it. Packagers sometimes need to patch software, or set build options, to make it read defaults from `/usr/share/defaults` or to work with no config at all.
- **Defaults are not where you might expect.** If you are used to editing files in `/etc` directly, it can be surprising to find `/etc/ssh` missing on a fresh install. The defaults are in `/usr/share/defaults/ssh`, and [Configuration Locations](/users/system-management/configuration-locations/) explains where to look.
- **Do not edit `/usr`.** Changes made under `/usr` are not kept. The next `moss` transaction replaces the whole tree. Put local software in `/usr/local` or `/opt`, and configuration in `/etc`.
- **A full reset is not yet one command.** In principle, removing everything in `/etc` and `/var` would reset the OS. In practice, files like `/etc/fstab`, `/etc/machine-id`, `/etc/passwd` and your user accounts still live in `/etc` today, so do not wipe it. Reset individual programs by removing their overrides instead.

## For packagers

If you are writing a recipe for aerynOS:

- Install nothing outside `/usr`. Use the `%(vendordir)` macro (`/usr/share/defaults`) for default configuration. See [Using Macros](/packaging/macros/using-macros/).
- Make sure the software runs with an empty `/etc`. If it does not, patch it or add a default to `%(vendordir)`.
- Use `userdb` or `sysusers.d` for system accounts, and `tmpfiles.d` for files and directories that must exist in `/etc` or `/var`, rather than creating them in a script.

## See also

- [Configuration Locations](/users/system-management/configuration-locations/): where defaults live and how to override them
- [Philosophy](/aerynos/philosophy/): how statelessness fits with atomic updates and rollbacks
- [System Accounts](/packaging/recipes/system-accounts/): managing users and groups the stateless way
