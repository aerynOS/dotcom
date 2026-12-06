---
title: Using system-models
lastUpdated: 2026-12-05T15:00:00Z
description: Understand how to use the system-model.kdl approach.
sidebar:
  order: 6
license: "CC-BY-SA-4.0"
copyright: "Copyright © 2025 aerynOS Developers"
---

:::tip[Use of the KDL v2 spec]
The system-model.kdl document described below uses [KDL v2 spec](https://kdl.dev/spec/). For the curious amongst you, you can [play](https://kdl.dev/play/) with the language in your browser.
:::

### The system-model concept

Internally, `moss` operates on the concept of a system-model.

At its core, a system-model contains a list of known (enabled or disabled) repositories in a prioritised order (highest priority wins), plus a list of explicitly selected packages added to the system-model.

`moss`' primary job is to resolve this system-model into a working system install, by looking up the explicitly added software packages in the highest-priority enabled repositories and then building a directed acyclic graph (DAG) of these explicit packages and their dependencies, which are then converted into a `moss` filesystem tree transaction, that essentially captures the entire contents of one `/usr` directory (minus `/usr/local`).

(See also: [philosophy](/aerynos/philosophy/))

By default, the user uses `moss` to add and remove packages (and repositories) to/from this system-model imperatively, via the `moss package add/remove`, `moss repository add/remove` and `moss repository enable/disable` commands.

As a convenience, it is possible to use the shorter `moss pkg` and `moss repo` forms, just as each `moss pkg (...)`  and `moss repo (...)` subcommand has a short alias form as well. 

See `moss pkg -h`  and `moss repo -h` for details.

Whenever the user mutates their implicit system-model using the above command, moss writes out a new `/usr` transaction, and *records* the corresponding system-model document in `/usr/.system-model.kdl`  in said transaction. In older versions of `moss`, this recorded system-model document lives in `/usr/lib/system-model.kdl`.

This approach enables `moss` to also support using a declarative system-model. Essentially, rather than using imperative `moss package (...)` or `moss repository (...)` commands, the user declares the desired system state using a `/etc/moss/system-model.kdl` document.

This article outlines how to use such a declarative system-model document.

A shortened representation of a `system-model.kdl` document is shown below:

```kdl title="system-model.kdl"
repositories {
    unstable {
        description "The default aerynOS repository"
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
}
```

:::note[This is not a full system-model.kdl document]
A real system-model.kdl document would have more explicitly selected packages listed, but this shortened list serves to demonstrate the structure of the system-model document.
:::

### Working with a declarative system-model.kdl document

Copy your recorded `/usr/.system-model.kdl` (or `/usr/lib/system-model.kdl`) document to `/etc/moss/system-model.kdl`.

```bash title="Command to copy system-model.kdl to /etc/moss/"
sudo cp /usr/.system-model.kdl /etc/moss/system-model.kdl
```

Alternatively, you can use `moss` to export a system-model.kdl document.

```bash title="Exporting a system-model.kdl using moss"
#Exports current system state as a system-model.kdl docvument to your Documents directory as `system-model-aerynos-fstxn-ID.kdl`
moss state export -o ~/Documents/
sudo cp ~/Documents/system-model-aerynos-fstxn-ID.kdl /etc/moss/system-model.kdl
```

When using a declarative system-model.kdl document and interacting with `moss` a warning will show up.

```text title="system-model warning"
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

Adding `disable_warning #true` at the top level anywhere in your system-model.kdl document  will disable this warning from showing up again. Here, we add the stanza at the top level of the start of the document:

```kdl title="system-model.kdl with disabled warning"
disable_warning #true
repositories {
    unstable {
        description "The default aerynOS repository"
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
}
```

### Making imperative changes

When your declared system-model is active, you can temporarily add and remove packages as you otherwise would:

```bash title="aerynOS specific commands to add packages"
sudo moss package add fastfetch
sudo moss package add asciinema
```

These commands would add fastfetch and asciinema to your implicit system-model (using your declared system-model document as a base), but would not add them in your actual declared system-model.kdl document.

If you were to run `sudo moss sync` at this point, your system would be synced back to your desired state as declared in your `/etc/moss/system-model.kdl` document; effectiveley, `moss` would remove the two packages (and their dependencies) that you added imperatively before.

This would also work in the reverse direction:

If you were to imperatively use `moss package remove` to remove the packages from your implicit system-model (so without changing your declared `/etc/moss/system-model.kdl` document), the next time you were to run `sudo moss sync`, the packages would be added back to your system as part of `moss` resolving your declared `/etc/moss/system-model.kdl` document and writing the resulting filesystem transaction out to disk.

```bash title="aerynOS specific command to sync your system"
sudo moss sync
sudo moss sync --dry-run #Shows what would happen but does not actually change your system
```

#### Staying up to date with upstream repositories

Using a declared system-model does not stop you from keeping in sync with upstream. You can still run `sudo moss sync --update` to refresh your view of your enabled upstream repositories and see if any packages explicitly added in your system-model.kdl document (or dependencies of such) can be updated.

#### Why make imperative changes?

Making imperative changes to your system can be helpful when testing package updates or experimenting with different packages available in upstream repositories before deciding whether you want to include them in your system-model.kdl document on a more permanent basis.

It allows you to experiment with your system while always having the safety of reverting back to your system-model.kdl document with a simple `sudo moss sync` command.

### Adding repositories


The system-model.kdl document allows you to list known repositories in a prioritised order. The structure is provided as below:

```kdl title="system-model.kdl with multiple repositories"
disable_warning #true
repositories {
    local {
        description "My local repository for testing purposes"
        uri "file:///home/khaga87/.cache/local_repo/x86_64/stone.index"
        priority 100
    }
    unstable {
        description "The default aerynOS repository"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/unstable"
        priority 0
    }
    volatile {
        description "The volatile aerynOS repository"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/volatile"
        priority 10
    }
}
packages {
    adw-gtk3
    amberol
    asciinema
    baobab
```

(See also: [Basic Packaging Workflow](/packaging/workflow/basic-workflow/) on how to imperatively add additional repositories)

:::tip[What happens if the same package is present in multiple repositories]
If the same package is present in multiple repositories, `moss` will resolve packages from the numerically highest priority repository from where they are available.

This can be important if you want to proritize the aerynOS volatile repository to get packages as soon as they are available, or a local or personal repository for your own testing purposes.
:::

#### Disabling repositories

Adding `enabled #false` at the bottom of a repository section within your system-model.kdl document will disable the repository from your system-model in any future sync operation. The example below has the volatile repository disabled:

```kdl title="system-model.kdl with disabled repository"
disable_warning #true
repositories {
    local {
        description "My local repository for testing purposes"
        uri "file:///home/khaga87/.cache/local_repo/x86_64/stone.index"
        priority 100
    }
    unstable {
        description "The default aerynOS repository"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/unstable"
        priority 0
    }
    volatile {
        description "The volatile aerynOS repository"
        base-uri "https://cdn.aerynos.dev/"
        version "stream/volatile"
        priority 10
        enabled #false
    }
}
packages {
    adw-gtk3
    amberol
    asciinema
    baobab
```


### Pinning to aerynOS Unstable Stream tags

The aerynOS Unstable Stream is updated on a periodic basis (weekly to semi-weekly) from the Volatile Stream. Every time the Volatile Stream is updated with new packages, a new `history` identifier is created.

The `history` identifier is (currently) a unique unix epoch timestamp.

:::note[What is unix epoch time]
Epoch time is a way for computers to track time by counting the number of seconds that have passed since 1 January 1970 00:00:00 UTC. This is a single number that is consistent throughout the world as it does not deal with time zones.
:::

Unstable Stream updates occur via the creation of named tags against specific history identifiers and assigning the Unstable Stream to one of these specific tags.

A list of available history identifiers, tags and official aerynOS streams can be found in our [moss-root-index.json](https://cdn.aerynos.dev/main/moss-root-index.json).

Users can use their system-model.kdl document to pin their system-model repository versions to a specific tag. 

```kdl title="system-model.kdl with a pinned Unstable Stream"
disable_warning #true
repositories {
    unstable {
        description "The default aerynOS repository"
        base-uri "https://cdn.aerynos.dev/"
        version "tag/2026-12-03-unstable-stream"
        priority 0
    }
}
packages {
    adw-gtk3
    amberol
    asciinema
    baobab
```

The `version` field has been changed from `version "stream/unstable"` to `version "tag/2026-12-03-unstable-stream"`. Using your system-model.kdl document in this way means you will stay pinned to the Unstable Stream as it was on 3 December 2026, regardless of whether the Unstable Stream is subsequently pointed to a newer history identifier.

This is potentially useful in a few scenarios:

- There is a "bad" update to a package that causes system issues, and an updated stream sync has not yet occurred.
- You would rather operate your system in a more traditional fixed-release model rather than aerynOS's curated rolling-release model.

## Where else can you use the system-model.kdl document?

#### Installer

The new `lichen-tui` installer can recognize `system-model.kdl` documents and install an aerynOS system based on that selection of repositories / packages rather than one of aerynOS's predefined options.

This is helpful for users who already have a highly customized system-model document and want to replicate their explicit selections on a new install without manually and tediously recreating it after installing a default aerynOS option.

#### Support

If you are having issues with your system, you can share your `system-model.kdl` document in our [Zulip community](https://aerynos.zulipchat.com/#narrow/channel/543560) so others can replicate your setup and see if they can reproduce your specific issues.

This won't be a perfect replication, as the issues could be hardware-related, but it can help reduce troubleshooting time and get you to a resolution faster.

:::danger[Issues with your system-model.kdl document]
If you have syntax issues with your system-model.kdl document, this can prevent the normal functioning of `moss`. Please double check your sytanx in line with this guide and the official [KDL v2 specification](https://kdl.dev/spec/). If you have further errors, you can reach out via our [Zulip community](https://aerynos.zulipchat.com/#narrow/channel/543560).
:::
