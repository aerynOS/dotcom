---
title: Using system-models
lastUpdated: 2026-12-05T15:00:00Z
description: Understand how to use the system-model.kdl approach.
sidebar:
  order: 6
license: "CC-BY-SA-4.0"
copyright: "Copyright © 2025 aerynOS Developers"
---

By default, aerynOS operates in an imperative manner, meaning that a system is configured incrementally by a series of package additions and removals over time on top of a base install of aerynOS using the `lichen` TUI installer.

Optionally, aerynOS supports a more declarative system-model approach using a `system-model.kdl` file. The process of working in this declarative manner is explained on this page.

## system-model.kdl

The centerpiece of aerynOS's declarative approach is the `system-model.kdl` file. These files can either be built from scratch, or for an easier starting point, an existing install has its current equivalent system-model located at `/usr/lib/system-model.kdl`. This file is updated every time a transaction is made on an aerynOS install, so it will always stay up to date regardless of whether you use aerynOS in an imperative or declarative way.

The structure of `system-model.kdl` is fairly simple:

1. Repositories
2. Explicitly installed packages

A shortened example version of a `system-model.kdl` file is shown below:

```kdl
repositories {
    unstable {
        description "n/a"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/unstable"
        priority 0
    }
}
packages {
    adw-gtk3
    amberol
    asciinema
    baobab
    bash
    bash-completion
    brightnessctl
    brush
    btrfs-progs
    build-essential
    ca-certificates
    cava
    celluloid
    dash
    dbus
    dbus-broker
    ddcutil
    decibels
    dmidecode
    dux-calendar
    dux-files
    dux-search
    dux-shell
    e2fsprogs
    // A real system-model.kdl file would have more packages, but this is a shorter list to demonstrate the structure
}
```

### How to work with system-model.kdl

To operate aerynOS in a declarative way, your `system-model.kdl` needs to be located in `/etc/moss/`. As such, you need to copy your `system-model.kdl` file to this location:

```bash
sudo cp /usr/lib/system-model.kdl /etc/moss/
```

Your system is now in declarative mode. You can use a text editor to modify your `system-model.kdl` either directly in `/etc/moss/` or elsewhere on your system before copying it into `/etc/moss/` once you are happy with it.

### system-model warning

If you interact with `moss` in ways that would normally imperatively change your system state, you will receive the following warning:

```text
INFO: "/etc/moss/system-model.kdl" is present & therefore active.
Hence:
- In model-mode, the system-model file is the source of truth and defines
  the desired package and repository state of the system.
- Any changes made via `moss` commands will be temporary until the
  system-model file is updated.
- The system state can be reverted to match the system-model file's state
  by doing a `moss sync`.
- To disable this warning, add `disable_warning #true` on a separate line
  at the top level of "/etc/moss/system-model.kdl".
- To exit model-mode, remove or rename "/etc/moss/system-model.kdl".
```

#### How to disable this warning

Adding `disable_warning #true` at the start of your `system-model.kdl` file will prevent this warning from showing up again.

```kdl
disable_warning #true
repositories {
    unstable {
        description "n/a"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/unstable"
        priority 0
    }
}
packages {
    adw-gtk3
    amberol
    // A real system-model.kdl file would have more packages, but this is a shorter list to demonstrate the structure
}
```

### Making imperative changes to your system

When you are using the system-model approach, you can temporarily add and remove packages as you normally would:

```bash
sudo moss pkg add fastfetch
sudo moss pkg add asciinema
```

These commands add `fastfetch` and `asciinema` to your system, but do not add them to your `system-model.kdl`. If you run `sudo moss sync`, your system will sync back to your `system-model.kdl` file in `/etc/moss/` by removing these two packages.

This works in reverse as well: if you remove packages from your system without changing your `/etc/moss/system-model.kdl` file, the next time you run `sudo moss sync`, the packages will be added back to your system.

To make permanent changes to your system, you need to amend your `system-model.kdl` file in `/etc/moss/system-model.kdl` and then run `sudo moss sync`.

#### Why make imperative changes?

Making temporary changes to your system can be helpful when testing package updates or experimenting with different packages available in upstream repositories before deciding whether you want to include them in your system-model on a more permanent basis.

It allows you to experiment with your system while always having the safety of reverting back to your system-model with a simple `sudo moss sync` command.

### Staying up to date with upstream repositories

A declarative system-model approach does not stop you from keeping in sync with upstream. You can still run `sudo moss sync -u` to sync your view to upstream repositories and see if any packages can be updated.

### Pinning to stream tags

You can review the `moss-root-index.json` file [here](https://cdn.aerynos.dev/main/moss-root-index.json). This shows the full list of stream tags and which historic tags the volatile and unstable streams are currently pointed to.

If, for whatever reason, you want to pin to a specific stream tag, you can do this by updating the `version` field in your `system-model.kdl` as shown below:

```kdl
disable_warning #true
repositories {
    unstable {
        description "n/a"
        base-uri "https://cdn.aerynos.dev/"
        version "tag/2026-12-03-unstable-stream"
        priority 0
    }
}
packages {
    adw-gtk3
    amberol
    // A real system-model.kdl file would have more packages, but this is a shorter list to demonstrate the structure
}
```

The version line has changed from `version "stream/unstable"` to `version "tag/2026-12-03-unstable-stream"`. Using your system-model with this approach means you will stay pinned to the repository as it was on 3 December 2026, regardless of whether the unstable stream is subsequently updated.

This is potentially useful in a few scenarios:

- There is a "bad" update to a package that causes system issues, and an updated stream sync has not yet occurred.
- You would rather operate your system in a more traditional fixed-release model rather than aerynOS's curated rolling-release model.

## Where else can you use system-model.kdl files?

#### Installer

The new `lichen-tui` installer can recognize `system-model.kdl` files and install a system based on that system-model rather than using a predefined option.

This is helpful for users who already have a highly customized system-model and want to replicate their system on a new install without manually and tediously recreating it after installing a default aerynOS option.

#### Support

If you are having issues with your system, you can share your `system-model.kdl` in our Zulip community so others can replicate your setup and see if they can reproduce your specific issues.

This won't be a perfect replication, as the issues could be hardware-related, but it can help reduce troubleshooting time and get you to a resolution faster.
