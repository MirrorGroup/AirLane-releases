# Airlane v1.0.12 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.12/pt.md)

**Meet AirLane, a split-routing proxy client for every platform**: Android, iOS, Windows, macOS, Linux and OpenWrt routers.

Phones, computers and routers usually need different proxy clients, with uneven features and quality, and a tedious setup to repeat on each device. AirLane sets out to fix that: one full-featured client for all platforms, with a consistent experience and cloud-synced configuration.

- **Consistent everywhere**: the same routing features on all six platforms, so learning one means knowing them all
- **Cloud-synced configuration**: set up one device and back it up to the cloud, then restore it on your other devices with the same account
- **No config files to write**: import a subscription and start, then pick the route for AI, streaming or games in the interface
- **Tools built in**: automatic route selection, failover, route tracing, unlock test, leak test and network diagnostics

> **AirLane 1.0.12 Beta is out.** Subscriptions can import more protocols, and you can pick a region for each policy. macOS, Linux, OpenWrt, Windows and Android are all updated. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane_1.0.12_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/Airlane-1.0.12-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.12-beta/airlane_1.0.12_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [TestFlight public beta](https://testflight.apple.com/join/8zT3f2ps) |

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.11

### Latest update: node editing, more rule sets, fewer drops

All packages were rebuilt again and are still numbered 1.0.12.

- **Edit nodes you added yourself**: change the name, server, port, credentials, transport and TLS of nodes added by link, QR code, web proxy or WireGuard, and delete single nodes on phones; subscription nodes cannot be edited
- **More ready-made rule sets, updated online**: new sets for Google, Microsoft, Apple, Iran, Russia and more; phones can now search and add several at once
- **Built-in policies stay in use after an import**: policies that come with a subscription are saved as a template to switch to when you want; the import shows how many rules it has and how many are usable
- **More complete Clash rule set conversion**: more formats are supported, and you see how many unsupported entries were skipped
- **Incomplete subscription links are recognised**: a link without https:// no longer fails with a confusing error
- **Google services now use the proxy**: Google Play, Google Search and other Google domains are no longer sent direct as if they were Chinese sites; the bundled rule sets are the December 30 version and check for updates soon after installation
- **More accurate node latency (iPhone, Android)**: the home, policy and proxy pages share the same test results, so fewer nodes are wrongly shown as untested; rule sets are no longer shown as not downloaded after resetting policies
- **Rule sets merged into traffic classes**: presets, your own classes and those from subscriptions are now in one list, and policies pick from it; the entries on the phone Policies page are now full width
- **Android background tips now match your phone brand**; the GitHub, X and Telegram icons in Tools now open on iPhone
- **Android**: fewer drops in the background, no more false “not connected” status or wrong network choice after switching networks, plus a guide to background settings
- **Windows**: fixed live connections failing on some websites when the system proxy is on
- **OpenWrt**: connecting and network diagnostics now warn you when a disabled proxy plugin is still competing with AirLane for traffic
- **iPhone / iPad**: fixed the VPN dropping during speed tests with many nodes; up to 1,000 nodes can be stored. Available in the new TestFlight build

**If you already have 1.0.12**, you will not see an update prompt; download and install again. On Windows, run the installer; on macOS and Android, install over the old version; on OpenWrt, the steps below upgrade it; on Ubuntu / Debian use `sudo apt install --reinstall ./Airlane_1.0.12_amd64.deb`, on Fedora `sudo dnf reinstall ./Airlane-1.0.12-1.x86_64.rpm`. Please report any problems.

### December 30 update (Windows, macOS, Linux, OpenWrt, Android)

All packages were rebuilt and are still numbered 1.0.12.

- **IPv6 can be blocked, and is by default**: your real IPv6 address cannot bypass the proxy, and nodes without IPv6 are not a problem. Change it in Settings → Network (on Android: Tools → Settings → Leak protection). After upgrading, IPv6 is blocked unless you had chosen to capture it
- **Busy ports are replaced automatically**: if another program is using 7890, 9090 or a similar port, AirLane switches to a free one and tells you instead of failing to connect. The core API port can now be changed in Settings
- **More accurate daily traffic**: totals come from the core, so very short connections are no longer missed
- **More accurate hit counts**: each policy counts its own hits per day; the clean-up button no longer deletes classes with several conditions that are still in use, and asks before deleting
- **Android keeps counting in the background**: traffic used while the app is in the background is added, and the connection time no longer resets when the system closes the app
- **OpenWrt**: DNS settings left behind by another proxy plugin no longer break name resolution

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
- On phones, the Fake-IP and domestic/foreign DNS switches did not respond

For the 1.0.11 changes, see the [previous release](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.11-beta).

## Install steps

- Windows: run `Airlane_1.0.12_x64-setup.exe`; the installer is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.12_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.12-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.12_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.12_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate — uninstall the old build first if the signature does not match
- iPhone / iPad: install Apple's [TestFlight](https://apps.apple.com/app/testflight/id899247664) app, then open the [beta link](https://testflight.apple.com/join/8zT3f2ps) on your device and tap Accept and Install

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).
