# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Meet AirLane, a split-routing proxy client for every platform**: Android, iOS, Windows, macOS, Linux and OpenWrt routers.

Phones, computers and routers usually need different proxy clients, with uneven features and quality, and a tedious setup to repeat on each device. AirLane sets out to fix that: one full-featured client for all platforms, with a consistent experience and cloud-synced configuration.

- **Consistent everywhere**: the same routing features on all six platforms, so learning one means knowing them all
- **Cloud-synced configuration**: set up one device and back it up to the cloud, then restore it on your other devices with the same account
- **No config files to write**: import a subscription and start, then pick the route for AI, streaming or games in the interface
- **Tools built in**: automatic route selection, failover, route tracing, unlock test, leak test and network diagnostics

> **Welcome to the beta.** We have tested and tried out the main features on every platform. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit), 1.0.10 | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/Airlane_1.0.10_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.10 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.10-beta/airlane_1.0.10_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | In TestFlight beta, not public yet |

Windows and Android are still on 1.0.10 for now.

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.10

- **Real usage on the home page**: connections and traffic are counted by the exit they actually use, stay counted after a connection closes, and keep updating over long sessions
- **See your exit in direct and global mode**: direct mode shows your public and local interface addresses; global mode shows the current node and its public address, and one click switches nodes
- **Redesigned rule sets page**: each list shows what it contains, where matching traffic goes and when it was updated, and can be turned into a traffic class
- **Tidier menus**: snapshots, sharing, route chain and match simulation are now in Tools, hit analysis is in Insights, and the Policies and Proxies tabs follow the order you use them
- **Clearer policies**: a policy that uses an exit group shows only the nodes that really apply
- **macOS**: fixed TUN mode failing with a “core not found” error, fixed system proxy setup, and brought the new interface already used on Linux and OpenWrt
- **More accurate stats**: direct traffic that matched no rule is no longer counted as proxied

For the 1.0.10 changes, see the [previous release](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Install steps

- Windows: run `Airlane_1.0.10_x64-setup.exe`; the beta is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate for the beta — uninstall the old build first if the signature does not match

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).
