# Omarchy on CachyOS

Install [DHH's Omarchy](https://github.com/basecamp/omarchy) desktop configuration on top of [CachyOS](https://www.cachyos.org).

## What This Does

1. Prompts for your preferred Omarchy version (Stable or Bleeding Edge)
2. Adjusts Omarchy install scripts for CachyOS compatibility
3. Configures NVIDIA 580xx proprietary drivers
4. Launches the Omarchy installation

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

## NVIDIA Hardware Acceleration

After installation, to enable hardware video decode:

**Chromium:**
1. Add `--enable-features=VaapiOnNvidiaGPUs` to `~/.config/chromium-flags.conf`
2. Install [enhanced-h264ify](https://chromewebstore.google.com/detail/enhanced-h264ify/omkfmpieigblcllmkgbflkikinpkodlk) and disable VP8/AV1 codecs

**Firefox:**
1. Install [enhanced-h264ify](https://addons.mozilla.org/en-US/firefox/addon/enhanced-h264ify/) and disable VP8/AV1
2. Add these overrides to your `user.js`:
```js
user_pref("media.hardware-video-decoding.force-enabled", true);
user_pref("media.hardware-video-encoding.force-enabled", true);
user_pref("layers.acceleration.force-enabled", true);
user_pref("webgl.force-enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.rdd-ffmpeg.enabled", true);
user_pref("media.av1.enabled", true);
user_pref("widget.dmabuf.force-enabled", true);
user_pref("gfx.x11-egl.force-enabled", true);
```

## License

Use at your own risk. Always back up your system before running installation scripts.
