# Omarchy on CachyOS

Install [DHH's Omarchy](https://github.com/basecamp/omarchy) desktop configuration on top of [CachyOS](https://www.cachyos.org).

## What This Does

1. Prompts for your preferred Omarchy version (Stable or Bleeding Edge)
2. Adjusts Omarchy install scripts for CachyOS compatibility
3. Launches the Omarchy installation

## What This Does Not Do

- Install CachyOS or any other Linux distribution
- Partition, format, or encrypt disks
- Install or configure a boot loader
- Install or configure a display manager

## Pre-Requisites

A fresh CachyOS installation with:

- **File System:** BTRFS with Snapper (CachyOS default)
- **Shell:** Fish (CachyOS default)
- **Desktop:** Minimal (no DE) or Hyprland — do not install GNOME or KDE

## Installation

```bash
git clone https://github.com/3nvan/cachyos.git
cd cachyos/bin
chmod +x install-omarchy-on-cachyos.sh
./install-omarchy-on-cachyos.sh
```

## License

Use at your own risk. Always back up your system before running installation scripts.
