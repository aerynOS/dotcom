---
title: 'Using macros'
lastUpdated: 2026-12-04T19:00:00Z
description: "How action and definition macros work in a stone.yaml recipe"
sidebar:
  order: 5
license: "CC-BY-SA-4.0"
copyright: "Copyright © 2025 aerynOS Developers"
---

Macros are shorthand that `boulder` expands into shell before a build step runs. They keep recipes short, and they make sure every package uses the same paths, compiler flags, and build options. This page covers how macros work, how to look them up, and the definitions you will use most often.

## Action and definition macros

There are two kinds of macro:

| Kind | Syntax | What it does | Example |
|------|--------|--------------|---------|
| Action | `%name` | Expands to one or more shell commands. | `%configure`, `%make_install`, `%install_file` |
| Definition | `%(name)` | Expands to a value, usually a path or option. | `%(installroot)`, `%(libdir)`, `%(jobs)` |

Action macros are used at the start of a line in the `setup`, `build`, `install`, and `check` steps. Definition macros can be used anywhere in those steps, and in some metadata fields such as `rundeps` and `packages`.

```yaml
install     : |
    %make_install
    %install_file %(pkgdir)/nanorc -t %(installroot)%(vendordir)/nano
```

## How action macros expand

An action macro is replaced with its command text. Anything you write after the macro on the same line is appended to the end of that command.

For example, `%install_file` is defined as:

```bash
install -Dm00644
```

So both of these lines are valid, because everything after `%install_file` is passed straight to the coreutils `install` command:

```bash
%install_file %(pkgdir)/nanorc %(installroot)%(vendordir)/nano/nanorc
%install_file %(pkgdir)/nanorc -t %(installroot)%(vendordir)/nano
```

This means any option the underlying tool accepts also works with the macro. `-t <directory>` is an `install` option, not a macro option, which is why it is not listed in the macro descriptions. Run `install --help` or `man install` to see the full set.

The same applies to build system macros. Extra options are appended to the configure step. Put the macro on its own line ending in `\`, then list each option on its own indented line:

```yaml
setup       : |
    %meson \
        -Dtests=false
```

```yaml
setup       : |
    %cmake \
        -DOPENCL_HEADERS_BUILD_TESTING=OFF \
        -DOPENCL_HEADERS_BUILD_CXX_TESTS=OFF
```

This keeps diffs small when options are added or removed later.

:::note[Some macros already include options]
Check what a macro expands to before adding options. `%install_bin` is `install -Dm00755 -t %(installroot)%(bindir)`, so it only needs the files to install, for example `%install_bin nano`.
:::

Action macros also declare the build dependencies they need. `%meson` brings in `binary(meson)`, `binary(pkgconf)`, and `binary(cmake)`, for example, so you do not need to list those in `builddeps`.

## Finding and inspecting macros

`boulder recipe macros` prints every action and definition macro available in your build environment, with a short description:

```bash
boulder recipe macros
```

Pass a name to read a single macro:

```bash
boulder recipe macros install_file
boulder recipe macros vendordir
```

For definition macros, the listing shows the value one level deep. Many definitions are built from other definitions, so you may need to follow the chain. For example:

```
%(vendordir)    %(datadir)/defaults
%(datadir)      %(prefix)/share
%(prefix)       /usr
```

So `%(vendordir)` resolves to `/usr/share/defaults`.

To see the exact command an action macro runs, read its YAML file. Macros are installed with `boulder` in `/usr/share/boulder/macros/`:

| Path | What it contains |
|------|------------------|
| `/usr/share/boulder/macros/actions/` | Action macros, grouped by build system (`autotools.yaml`, `cmake.yaml`, `meson.yaml`, `misc.yaml`, and so on). |
| `/usr/share/boulder/macros/arch/base.yaml` | Core definition macros shared by every architecture. |
| `/usr/share/boulder/macros/arch/` | Per-architecture overrides, such as `x86_64.yaml` and `emul32/x86_64.yaml`. |

The pages in this section, such as [Miscellaneous](/packaging/macros/misc/) and [meson](/packaging/macros/meson/), list the action macros for each group.

## Common definition macros

These are the definitions you will use most often. Paths are shown fully resolved for a standard x86_64 build.

### Build locations

| Macro | Resolves to | Use it for |
|-------|-------------|------------|
| `%(installroot)` | The staging directory for the build | Prefix every path you install to. Files outside it are not packaged. |
| `%(pkgdir)` | The recipe's `pkg/` directory | Patches, config files, and other files shipped with the recipe. |
| `%(workdir)` | The unpacked source directory | Referring to the source tree from any step. |
| `%(buildroot)` | The parent directory of `%(workdir)` | All sources by default unpack/clone to this directory unless specified otherwise using unpackdir/clonedir |
| `%(sourcedir)` | The directory holding the downloaded upstream sources | Upstreams that are not unpacked automatically. |
| `%(builddir)` | `aerynos-builddir` | The out-of-tree build directory used by `%cmake`, `%meson`, and `%ninja`. |
| `%(jobs)` | Number of parallel build jobs | Passing `-j` to tools that are not wrapped by a macro. |

### Package metadata

| Macro | Resolves to |
|-------|-------------|
| `%(name)` | The recipe `name` |
| `%(version)` | The recipe `version` |
| `%(release)` | The recipe `release` |

### Install paths

| Macro | Resolves to |
|-------|-------------|
| `%(prefix)` | `/usr` |
| `%(bindir)` | `/usr/bin` |
| `%(sbindir)` | `/usr/sbin` |
| `%(libdir)` | `/usr/lib` (`/usr/lib32` in emul32 builds) |
| `%(libexecdir)` | `/usr/lib/%(name)` |
| `%(includedir)` | `/usr/include` |
| `%(datadir)` | `/usr/share` |
| `%(vendordir)` | `/usr/share/defaults` |
| `%(docdir)` | `/usr/share/doc` |
| `%(mandir)` | `/usr/share/man` |
| `%(localedir)` | `/usr/share/locale` |
| `%(sysconfdir)` | `/etc` |
| `%(localstatedir)` | `/var` |
| `%(runstatedir)` | `/run` |
| `%(tmpfilesdir)` | `/usr/lib/tmpfiles.d` |
| `%(sysusersdir)` | `/usr/lib/sysusers.d` |
| `%(udevrulesdir)` | `/usr/lib/udev/rules.d` |
| `%(bashcompletionsdir)` | `/usr/share/bash-completion/completions` |
| `%(fishcompletionsdir)` | `/usr/share/fish/vendor_completions.d` |
| `%(zshcompletionsdir)` | `/usr/share/zsh/site-functions` |

:::tip[Stateless configuration]
aerynOS is stateless, so packages should avoid shipping files in `/etc`. Where the software supports it, default configuration belongs in `%(vendordir)`, with `/etc` left for the user's own overrides.
:::

## Prefer macros over hardcoded paths

If you find yourself typing one of these paths in a recipe, use the macro instead:

| Instead of | Use |
|------------|-----|
| `/usr` | `%(prefix)` |
| `/usr/bin` | `%(bindir)` |
| `/usr/lib` or `/usr/lib64` | `%(libdir)` |
| `/usr/share` | `%(datadir)` |
| `/usr/share/defaults` | `%(vendordir)` |
| `/usr/share/man` | `%(mandir)` |
| `make -j8` | `%make` or `make -j "%(jobs)"` |
| `install -Dm644` | `%install_file` |
| `install -Dm755` | `%install_exe` |
| `install -dm755` | `%install_dir` |

Using the macro keeps the recipe correct if a path changes, and makes it work for emul32 builds where `%(libdir)` is different.

## Common mistakes

- **Missing `%(installroot)`.** Install paths must start with `%(installroot)`, for example `%(installroot)%(bindir)`. Without it, files are written to the build environment and not packaged.
- **Mixing build systems.** Pair macros from the same group: `%meson` with `%meson_build` and `%meson_install`, `%cmake` with `%cmake_build` and `%cmake_install`. `%make_install` does not work for a meson or cmake build.
- **Configure scripts that need bash.** `%configure`, `%autogen`, and `%reconfigure` run with `dash` because it is faster. If a script fails with bash-specific syntax errors, switch to the `_with_bash` variant, such as `%configure_with_bash`.
- **Parallel install failures.** If `%make_install` fails with parallel jobs, try `%make_install -j1`.
- **Literal percent signs.** `%` starts a macro, so write `%%` when you need a literal `%` in a build step, for example `printf "%%s\n"`.
