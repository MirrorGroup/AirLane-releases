# Airlane v1.0.10 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.10/pt.md)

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
- **Backup password**: encrypt cloud and WebDAV backups with your own password, so not even we can read them. A forgotten password can't be recovered, and for now these backups can only be restored with the new iOS, macOS, Linux and OpenWrt packages
- **Clearer errors**: the app explains why TUN or the system proxy failed, and network diagnostics give advice per platform
- **macOS**: the background core service updates itself after an upgrade, with no reboot
- **More tolerant of imperfect nodes**: a node with an unusual or invalid setting is corrected or skipped on its own, instead of stopping the whole connection; Shadowsocks obfuscation plugins (obfs, v2ray-plugin) and Hysteria2 port hopping are supported (included in the iOS, macOS, Linux and OpenWrt packages)
- Delete your account from inside the app; the core is sing-box 1.14.11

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
