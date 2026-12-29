# Airlane v1.0.11 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.11/pt.md)

**Meet AirLane, a split-routing proxy client for every platform**: Android, iOS, Windows, macOS, Linux and OpenWrt routers.

Phones, computers and routers usually need different proxy clients, with uneven features and quality, and a tedious setup to repeat on each device. AirLane sets out to fix that: one full-featured client for all platforms, with a consistent experience and cloud-synced configuration.

- **Consistent everywhere**: the same routing features on all six platforms, so learning one means knowing them all
- **Cloud-synced configuration**: set up one device and back it up to the cloud, then restore it on your other devices with the same account
- **No config files to write**: import a subscription and start, then pick the route for AI, streaming or games in the interface
- **Tools built in**: automatic route selection, failover, route tracing, unlock test, leak test and network diagnostics

> **AirLane 1.0.11 Beta is officially out**, with every platform on the same version. If you installed 1.0.11 earlier, please download and install it again: the version number is the same, so the app will not prompt you. We have tested and tried out the main features on every platform. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane_1.0.11_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/Airlane-1.0.11-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.11-beta/airlane_1.0.11_openwrt_armv7.apk) |
| iPhone / iPad | In TestFlight beta, not public yet |

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.10

### Interface and appearance

- **New desktop interface**: redesigned layout, type and cards. It is new on macOS and further refined on Linux and OpenWrt
- **Switch from the home page**: rule / global / direct mode, system proxy and TUN take effect at once, with no reconnect
- **Make it yours**: theme colors or a custom color, four color styles (soft, ambient, vivid, mono) and a pure black mode for OLED screens
- **Welcome guide**: shown once after you install each new version, explaining how traffic is classified and routed; on first use it also helps you add a subscription or restore a backup
- **Adjustable latency colors**: choose which values count as green, yellow and red

### Home page data

- **Accurate usage per route**: connections and traffic are counted by the exit they actually use, so busy routes no longer show 0
- **Traffic stays counted after a connection closes** and keeps updating over long sessions; active connections are no longer capped at 200
- **Direct mode** shows your public address, location, ISP and local interface addresses
- **Global mode** shows the current node, public address, latency and traffic; click a node to switch
- **Your own address is shown as IPv4 first** instead of a long IPv6 string; IPv6-only networks still show IPv6

### Subscriptions and exits

- **Updating a subscription really syncs it**: new, changed and removed nodes are matched, and you see how many were added or removed
- **Your settings survive updates**: chosen exits, exit pools and proxy chains keep working, and regional pools keep their mode and selection
- **Existing nodes are protected** when a provider returns an empty subscription
- **Pick exits across subscriptions**: nodes from other subscriptions are listed by source

### Policies and rule sets

- **Redesigned rule sets page**: grouped by source, showing what each list contains, where matches go and when it was updated
- **Three ways to add rule sets**: ready-made, from a URL (.list / .txt / .srs detected automatically, updated daily) or your own; add several at once, or turn one into a traffic class
- **Failed updates explain the impact and what to do**, and deleting shows which classes use the list
- **Policies show only the nodes that really apply**: an exit group takes precedence, and you confirm changes that affect other policies

### Tools and Insights

- **Redesigned Tools page**: 13 tools in three cards (routing, checks, configuration), each with an icon and a short description; switch between tools of the same group without going back
- Snapshots, sharing and export, route chain, match simulation and route path are now in Tools; hit analysis is in Insights
- Tabs on the Policies and Proxies pages follow the order you use them

### Fixes

- macOS: TUN mode failed to start with a “core not found” error
- macOS: the system proxy stopped working after switching between Wi-Fi and Ethernet; it now follows the network and reports failures
- Adding a rule set always failed and never downloaded
- Global mode still went direct with some imported templates
- Direct traffic that matched no rule was counted as proxied, and Insights could count traffic twice
- Overlapping text in the live traffic card in narrow windows

For the 1.0.10 changes, see the [previous release](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.10-beta).

## Install steps

- Windows: run `Airlane_1.0.11_x64-setup.exe`; the installer is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.11_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.11-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.11_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.11_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate — uninstall the old build first if the signature does not match

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).
