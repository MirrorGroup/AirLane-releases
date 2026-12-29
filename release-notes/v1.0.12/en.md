# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Meet AirLane, a split-routing proxy client for every platform**: Android, iOS, Windows, macOS, Linux and OpenWrt routers.

Phones, computers and routers usually need different proxy clients, with uneven features and quality, and a tedious setup to repeat on each device. AirLane sets out to fix that: one full-featured client for all platforms, with a consistent experience and cloud-synced configuration.

- **Consistent everywhere**: the same routing features on all six platforms, so learning one means knowing them all
- **Cloud-synced configuration**: set up one device and back it up to the cloud, then restore it on your other devices with the same account
- **No config files to write**: import a subscription and start, then pick the route for AI, streaming or games in the interface
- **Tools built in**: automatic route selection, failover, route tracing, unlock test, leak test and network diagnostics

> **AirLane 1.0.12 Beta is out.** Subscriptions can import more protocols, and you can pick a region for each policy. macOS, Linux and OpenWrt are updated; 1.0.12 for Windows and Android will follow, so the table lists 1.0.11 for now. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit), 1.0.11 | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit), 1.0.11 | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad | In TestFlight beta, not public yet |

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.11

### Subscription import

- **AnyTLS support**: import it from share links, Base64, Clash, sing-box and Surge
- **More protocols**: WireGuard, Snell (v4 / v5 / v6), SSH, HTTPS proxy, Shadowsocks + ShadowTLS, and Tailscale from sing-box subscriptions
- **User names are kept**: HTTP, SOCKS5 and similar nodes with an account in Clash and sing-box subscriptions now import completely
- **Skipped nodes are explained**: you see how many unsupported or incomplete nodes were skipped, and which protocols they use
- **Clearer node names**: sing-box subscriptions show the names set by the provider instead of “address:port”

### Policies and exits

- **Pick a region per policy**: choose Hong Kong, Japan, the US and other exit groups right on the Proxies page, without editing the policy
- **A clearer exit list**: only exit groups that take effect are listed; “Default node” is hidden, and global mode shows a “Global exit”

### Fixes

- The fallback policy ignored its exit group, so traffic that matched no rule kept using the previous exit
- On phones, the Fake-IP and domestic/foreign DNS switches did not respond (fixed on iPhone; Android gets it with its 1.0.12 package)

For the 1.0.11 changes, see the [previous release](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Install steps

- Windows: run `Airlane_1.0.11_x64-setup.exe`; the installer is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate — uninstall the old build first if the signature does not match

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself
- The clean-up button for unused traffic classes in Insights may delete custom classes with several conditions that are still in use; please avoid it until this is fixed

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).
