# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/pt.md)

**Your traffic. Your call.** Six platforms, one visual routing system: see where your traffic goes and why at a glance, and change it in a few clicks.

> **Welcome to the beta.** We have tested and tried out the main features on every platform. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane-1.0.10-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_openwrt_armv7.apk) |
| iPhone / iPad | In TestFlight beta, not public yet |

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.8

- **New interface** for the desktop apps and the router control page, usable in narrow windows and phone browsers
- **Seven languages**: Chinese, English, Russian, Persian, Spanish, French and Portuguese
- **Automation rules** switch the connection, proxy mode and policy template by Wi-Fi, network type and time (Pro)
- **Reworked template import**: the policies you preview are the ones you get
- **More complete cloud backup**: restores nodes, policies, rule sets and templates, including on another platform
- **Clearer errors**: the app explains why TUN or the system proxy failed, and network diagnostics give advice per platform
- **macOS**: the background core service updates itself after an upgrade, with no reboot
- Delete your account from inside the app; the core is sing-box 1.14.11

The Android package was replaced on December 27 to fix two overlapping rows on the home page. The version is unchanged, so download it again if you already installed 1.0.10.

## Install steps

- Windows: run `Airlane_1.0.10_x64-setup.exe`; the beta is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.10_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.10-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.10_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.10_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate for the beta — uninstall the old build first if the signature does not match

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).
