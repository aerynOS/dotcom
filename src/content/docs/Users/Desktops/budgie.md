---
title: Budgie
lastUpdated: 2026-12-05T15:00:00Z
description: Budgie Desktop
sidebar:
  order: 5
license: "CC-BY-SA-4.0"
copyright: "Copyright © 2025 aerynOS Developers"
---

Budgie Desktop is a community-driven, free and open-source desktop environment originally created for Solus and now maintained by the [Buddies of Budgie](https://buddiesofbudgie.org/) organization. Built on the principle that a desktop should stay out of your way, it pairs a distraction-free workspace with modern flexibility and speed.

### Key Features

* **Budgie Menu:** A fast, search-as-you-type application launcher featuring category organization, favorites, quick folder access, and compact or expanded views.
* **Raven Sidebar:** An all-in-one slide-out panel combining unified notifications, calendar integration, media playback controls, and extensible system widgets.
* **Flexible Layouts:** Easily switch between traditional, dock-driven, or multi-panel layouts using **Budgie Desktop Settings**, with support for automatic or intelligent panel hiding on Wayland.

### Installing Budgie on aerynOS

Budgie Desktop is available to install via aerynOS' experimental `lichen-tui` installer. Given that we use a net-based installer, the latest version of Budgie Desktop available in the aerynOS Unstable repository will be installed on your system.

If you are already using a different desktop environment, you are able to install Budgie Desktop side by side and select which Desktop Environment to use in your login manager. You do this by installing one of three package sets:

```bash
sudo moss package add pkgset-aeryn-budgie-minimal
sudo moss package add pkgset-aeryn-budgie-recommended
sudo moss package add pkgset-aeryn-budgie-full
```

The names are fairly self-explanatory:
* **Minimal:** The minimum number of packages required for a Budgie Desktop session
* **Recommended:** The minimal Budgie Desktop session plus additional recommended applications
* **Full:** The recommended Budgie Desktop session plus additional optional applications
