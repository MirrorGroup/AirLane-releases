# Airlane v1.0.13 Beta

[简体中文](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta) · **English** · [Русский](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/ru.md) · [فارسی](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fa.md) · [Español](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/es.md) · [Français](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/fr.md) · [Português](https://github.com/MirrorGroup/AirLane-releases/blob/main/release-notes/v1.0.13/pt.md)

**Meet AirLane, a split-routing proxy client for every platform**: Android, iOS, Windows, macOS, Linux and OpenWrt routers.

Phones, computers and routers usually need different proxy clients, with uneven features and quality, and a tedious setup to repeat on each device. AirLane sets out to fix that: one full-featured client for all platforms, with a consistent experience and cloud-synced configuration.

- **Consistent everywhere**: the same routing features on all six platforms, so learning one means knowing them all
- **Cloud-synced configuration**: set up one device and back it up to the cloud, then restore it on your other devices with the same account
- **No config files to write**: import a subscription and start, then pick the route for AI, streaming or games in the interface
- **Tools built in**: automatic route selection, failover, route tracing, unlock test, leak test and network diagnostics

> **AirLane 1.0.13 Beta is out.** Load balancing uses several nodes at once, exits show their IP reputation, and subscriptions with 1,000+ nodes no longer freeze the app. Questions and suggestions are welcome: [open an issue on GitHub](https://github.com/MirrorGroup/AirLane-releases/issues) or join our [Telegram group](https://t.me/airlanecloud).

Official website: [airlane.cloud](https://www.airlane.cloud/en) · Official download page: [airlane.cloud/download](https://www.airlane.cloud/en/download)

## Download

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | [.exe (recommended)](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64-setup.exe) · [.msi](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_x64_en-US.msi) |
| macOS 10.15+ (Intel / Apple silicon) | [.dmg](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_universal.dmg) |
| Android 8.0+ (64-bit) | [.apk](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_android_arm64.apk) |
| Ubuntu 22.04+ / Debian 12+ | [.deb x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_amd64.deb) · [.deb ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane_1.0.13_arm64.deb) |
| Fedora | [.rpm x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.x86_64.rpm) · [.rpm ARM64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/Airlane-1.0.13-1.aarch64.rpm) |
| OpenWrt 22.03 ~ 24.10 | .ipk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.ipk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.ipk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.ipk) |
| OpenWrt 25.12+ | .apk: [x86_64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_x86_64.apk) · [aarch64](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_aarch64.apk) · [armv7](https://github.com/MirrorGroup/AirLane-releases/releases/download/v1.0.13-beta/airlane_1.0.13_openwrt_armv7.apk) |
| iPhone / iPad (iOS 16+) | [TestFlight public beta](https://testflight.apple.com/join/8zT3f2ps) · currently 1.0.12 (40), same features |

The OpenWrt `.apk` files are for routers, not Android phones.

## What's new since 1.0.12

### Load balancing (Pro)

- **Use several nodes at once**: policies and exit pools have a new “Load balancing” mode that spreads connections evenly over 2, 4 or 8 nodes (4 by default), good for downloads and video
- **Only the broken node is replaced**: when one node stops working, the others stay in use
- **See where connections go**: the home page shows how many nodes are in use; select the exit to list connections and latency per node
- **When to use it**: connections to the same site leave from different IPs, so avoid it for AI, banking and other sites you sign in to; a single connection does not get faster. Existing rotation setups keep working as before

### Nodes, groups and speed tests

- **No more freezing with 1,000+ nodes**: the interface stays responsive after importing a large subscription, and node lists scroll more smoothly
- **Node table on phones**: country, name, protocol, latency, reputation and quality, sortable by tapping a header
- **Speed test progress on phones**: the lightning button shows progress and can stop the test; at the end you see how many were tested, usable and timed out. Each group can be tested on its own
- **iPhone tests every node**: tests now run inside the app, so nodes are no longer skipped for lack of VPN memory
- **Test interval per exit pool**: groups can use different intervals, or follow the global one
- **Pick nodes by rules (Pro)**: filter by region, name, subscription, protocol, latency and IP reputation; members update with the subscription. Also available while editing a policy
- **Lighter large groups**: each auto-test group uses at most 100 candidates, keeping those with the lowest latency

### IP reputation and home page

- **“Exit health” is now “IP reputation”**: see the score of the current exit IP and open the full report
- **Reputation in node lists**: nodes are checked one by one in the background after a manual speed test, and results are kept for a week
- **You choose what is checked**: under power saving, set the IP reputation check to all nodes, only those in use, or off. Checks go through the node itself to `ip.airlane.cloud`
- **Exit IP and time in use**: the home page lists the public IP of each route and how long it has been in use
- **Clicking an exit on the desktop home page** selects it and shows its reputation and quality; click again for details

### Policies and traffic classes

- **Drag to sort on phones**: tap Sort on the policies page and drag to change priority; on desktop, the arrows also work when priorities are equal
- **Save your own templates**: store the current classes and policies as a template (1 on the free plan, unlimited on Pro); imported and saved templates can be renamed
- **“All” in the online rule sets**: every set in one list, grouped by category
- **Presets in third-party policies**: policies that came with a subscription can use AirLane's preset classes too, and keep them when the template updates
- **Sturdier rule set downloads**: other sources are tried when one cannot be reached; unsupported or unused sets are labelled instead of always showing as failed
- **Clearer policy editor**: the same order on every platform: name, priority, class, behavior, exit mode, exit
- **Look at Pro settings first**: the free plan can open and adjust them, and is asked to upgrade only when saving

### Subscriptions and import

- **Pause a subscription**: its nodes are left out of connections, tests and automatic selection, and it is not updated; resuming restores everything
- **Edit a subscription**: change its name, link and update interval; if the new link fails, the existing nodes are kept
- **Import QR codes from the photo album (phones)**: images are read on the device, and camera access is not needed
- **Better port handling**: quoted ports are read correctly; nodes with an invalid port are skipped with a notice instead of silently becoming 443
- **“Add subscription” is now above the list on phones**: no more scrolling to the bottom

### DNS

- **The DNS for China can follow the system**: domestic domains use the DNS of the current network, and follow it when you switch networks
- **Intranet domains**: company or school sites use the current network's DNS and connect directly; write `domain=DNS address` to set a specific one. Works in every routing mode
- **Fallback for node domains**: when the DNS for China follows the system, node domains use a public DNS first and the current network's after 2 seconds

### Backup and sharing

- **Complete WebDAV and file backups**: policies, classes, groups and settings are included; WebDAV keeps the last 10 copies per device, and old backups can still be restored
- **WebDAV and file backups on phones**: no AirLane account needed
- **Node sharing rebuilt**: links use formats common to other clients; fixes errors when creating a link and missing QR codes

### Interface

- **Leaner desktop**: the statistics bars on the Proxies and Policies pages, the config check and Mesh networking are gone; templates moved to the Policies page; input fields have new colors
- **Phones**: switching the bottom tabs always opens the default page of that section; titles in the policy editor stand out more

### Fixes

- Connections made straight to an IP were blank or shown as “?”; they now show the target IP and their traffic is counted separately
- The core failed to start when the test interval was longer than 30 minutes
- The core failed to start when the default exit used failover or load balancing
- The policy and exit pages showed different selection modes for the same policy
- On iPhone, the connection time was reset after reopening the app

### Upgrading

- **How to upgrade**: install over the old version; your configuration is kept. Checking for updates in 1.0.12 finds the new version
- **Do not go back to an older version**: node passwords are now encrypted in a new way and converted at first start; 1.0.12 and earlier cannot read them, and you would have to update your subscriptions again
- **iPhone / iPad**: 1.0.13 is waiting for Apple's review; TestFlight currently offers 1.0.12 (40), which has the same features

For the 1.0.12 changes, see the [previous release](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.12-beta).

## Install steps

- Windows: run `Airlane_1.0.13_x64-setup.exe`; the installer is not code-signed, so click Run anyway if SmartScreen blocks it
- macOS: open the DMG and drag Airlane into Applications
- Ubuntu / Debian: `sudo apt install ./Airlane_1.0.13_amd64.deb`
- Fedora: `sudo dnf install ./Airlane-1.0.13-1.x86_64.rpm`
- OpenWrt (copy the file to `/tmp` first; run `uname -m` if unsure of the CPU):
  - 22.03 to 24.10: `opkg update && opkg install /tmp/airlane_1.0.13_openwrt_x86_64.ipk`
  - 25.12+: `apk update && apk add --allow-untrusted /tmp/airlane_1.0.13_openwrt_x86_64.apk`
  - then open it from Services → AirLane in LuCI
- Android: download the `.apk` and install; it is signed with a debug certificate — uninstall the old build first if the signature does not match
- iPhone / iPad: install Apple's [TestFlight](https://apps.apple.com/app/testflight/id899247664) app, then open the [beta link](https://testflight.apple.com/join/8zT3f2ps) on your device and tap Accept and Install

## Known limitations

- The Windows build is not code-signed and the Android APK uses a debug certificate
- The ARM `.rpm` has not been install-tested; the aarch64 and armv7 OpenWrt builds were only start-tested under emulation, not on real routers
- OpenWrt: if the kernel crashes, the LAN falls back to a direct connection and the proxy does not reconnect by itself

Screenshots and SHA-256 checksums are on the [release page](https://github.com/MirrorGroup/AirLane-releases/releases/tag/v1.0.13-beta).
