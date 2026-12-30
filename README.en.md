# AirLane Releases

[简体中文](README.md) · **English** · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md)

**AirLane is a visual traffic-orchestration client**: powered by the sing-box kernel, it wraps nodes, protocols, rules and exits into a policy system you can actually see — 38+ protocols, a visual policy tree, decision-level chain tracing and automation Profiles, across Windows, macOS, Linux, OpenWrt, iOS and Android.

This repository is the official distribution channel for AirLane client builds (release assets only — no source code).

- **Download the latest version**: [Releases](../../releases/latest)
- **Website**: https://www.airlane.cloud
- **Documentation**: https://www.airlane.cloud/en/docs

---

## Four platforms, one routing model

> Screenshots show the 1.0.10 beta (Chinese interface) with sample nodes, traffic and addresses.

### iOS

![AirLane on iOS: home, exits, policies, insights and dark mode](images/v1.0.10/ios.png)

- **Full policy control**: view and edit flow classes, behaviors, policies and templates on the phone, not just an on/off switch
- **See where traffic goes**: live traffic, share per route, top domains and live connections
- **Built-in troubleshooting**: route tracing, leak test, network diagnostics and unlock test
- **Tunable battery use**: a dedicated power-saving section for background refresh and checks

The iOS app is in public beta (iOS 16 or later): install Apple's [TestFlight](https://apps.apple.com/app/testflight/id899247664) app, then open the [beta link](https://testflight.apple.com/join/8zT3f2ps) on your iPhone or iPad.

### macOS

![AirLane on macOS: home](images/v1.0.11/macos.png)

- **Everything on one screen**: current exits, latency, jitter, loss, live traffic, and the full path of a request from your Mac to the exit
- **System proxy or TUN in one click**: TUN asks for authorization once, and the app tells you if it did not take effect
- **Keyboard friendly**: ⌘1 to ⌘6 switch pages, ⌘K searches exits, rules and settings
- **Universal build** for Intel and Apple silicon, signed and notarized by Apple

### Linux

![AirLane on Linux: home in dark mode](images/v1.0.10/linux.png)

- **The same interface and routing features as macOS**, not just a command line
- **Kernel managed by systemd**: authorize once to use TUN; the service restarts on the new version when you upgrade the package
- `.deb` and `.rpm` for x86_64 and ARM64

### OpenWrt

![AirLane on OpenWrt: control page in desktop and phone browsers](images/v1.0.10/openwrt.png)

- **Runs on the router, covers every device**: including TVs and consoles that cannot install a client
- **Full visual policies** in the browser, on desktop or phone, with no config files to write
- **Falls back to a direct connection** if the kernel fails, so the network stays up
- x86_64, aarch64 and armv7, as `.ipk` and `.apk`

## AirLane vs. a typical proxy client

| | Typical proxy client | AirLane |
|---|---|---|
| Configuration | Hand-written YAML / JSON | Visual policy tree, compiled and pushed |
| Routing granularity | Static rule lists | Four-layer model: classifier → behavior → policy → exit pool |
| Observability | Connection logs | Route path, hit analytics, chain trace, traffic attribution |
| Failure handling | Manual node switching | Health-checked automatic failover with a self-healing log |
| Node sources | Your own subscriptions | Subscriptions + PoolVIP shared pool + Mesh + shared VPS |

## The seven modules

The left navigation is organized into seven numbered modules:

| Module | What it does |
|---|---|
| 01 Dashboard | Connect switch, live traffic, route path, exit selection |
| 02 Network | Exit groups, LAN sharing |
| 03 Subscriptions | Import, dedup & grouping, share & export |
| 04 Policies | Classifiers, behaviors, policies, exit pools, rule sets, route chain |
| 05 Insights | Live connections, traffic ranking, attribution, stability reports |
| 06 Tools | Unlock test, chain trace, leak test, diagnostics, automation |
| 07 Settings | Identity, TUN, DNS, kernel, routing profiles |

## Usage guide

> Screenshots below are from the Windows build (v1.0.4, Chinese UI); the layout is identical across platforms.

### Dashboard: connection status at a glance

![AirLane dashboard: connection card, live traffic and network health](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/dashboard.png)

1. **Navigation** — seven numbered modules: Dashboard, Network, Subscriptions, Policies, Insights, Tools, Settings
2. **Connection card** — current exit node, protocol and latency; the play button connects / disconnects
3. **Exit health** — composite health score of the current exit, with latency and connection count
4. **Live traffic** — upload/download throughput curves and cumulative totals
5. **Network health** — latency, jitter, loss and availability bars refreshing live

The route path under the dashboard draws the full chain a request walks:

![Route path visualization and the exit selection table](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/route-path.png)

1. **Route chain** — local IP → TUN inbound → domain sniffing (Sniff + Fake-IP) → rule matching → exit group → current exit → exit IP
2. **Rule matching** — shows the matched policy and rule count
3. **Total latency** — end-to-end latency across the whole chain
4. **Exit table** — every exit sorted live by latency, jitter, loss and score; click a row to switch

### Network: exit groups and LAN sharing

![Exit groups: AI, streaming, social and more](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/exit-groups.png)

Exits are grouped **by purpose**: AI services via the US, streaming via Germany, social via the UK — each group has its own selector and never interferes with the others.

![LAN sharing settings](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/lan-share.png)

Turn on **LAN sharing** and phones, TVs and tablets can use the computer's exits as a proxy (default port 7891, optional access auth) — no per-device setup needed.

### Subscriptions: nodes and configs

![Add config: remote subscription, local file, manual node](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/add-subscription.png)

Three import paths: remote subscription URL, local file, or a single manual node — with scheduled auto-update and provider management.

Advanced subscription features:

- **Auto dedup & region grouping**: deduplicated by node fingerprint, grouped into regions automatically
- **One-click Clash migration**: import Clash YAML and get a migration report — rules carry over intact
- **Version snapshots**: every change saved as a snapshot, diffable and rollbackable
- **Share & export**: node links, QR codes, Clash YAML, sing-box JSON, AIRLANE config packs, WebDAV backup

> Migrating from Clash / mihomo? Drop the YAML subscription link or config file into Subscriptions → Add config — AirLane parses every proxy group and produces a migration report.

### Policies: the heart of AirLane

![Policy overview: classifiers, behaviors, policies and exit pools](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/policy-overview.png)

All traffic flows through a four-layer model:

| Layer | Concept | Role |
|---|---|---|
| 1 | **Classifier** | Tag traffic by domain / IP / process / protocol |
| 2 | **Behavior** | Decide the action: Route / Direct / Block / Reject / DNS |
| 3 | **Policy** | Bind an exit pool and pick a selector: auto / smart / manual / failover / load-balance |
| 4 | **Exit pool** | Candidate node set, organized by region and health |

Rule sets support GEOSITE, GEOIP, remote rule-providers and built-in local sets (e.g. AirLane-AI, AirLane-Ads).

![Route chain: the compiled match order](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/route-chain.png)

The **route chain** shows the real match order after your policies compile into sing-box — not a config file, but the running route table, with per-rule hit counts. Companion tools:

- **Hit analytics**: cumulative / daily hit counts and traffic per policy; zero-hit rules stand out
- **Match simulator**: enter any domain (e.g. `chat.openai.com`) to preview which rule it hits and which exit it takes — with a "why" explanation

> ⚠️ Rules match top-down and stop at the first hit. Always place broad rules (like a MATCH catch-all) last.

### Insights: where every byte goes

![Live connections: process, domain, rule and exit per connection](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/connections.png)

- **Live connections**: every active connection's process, target domain, matched rule and exit, tallied as proxied / direct / blocked
- **Traffic ranking**: top talkers by SNI domain or process
- **Traffic attribution**: how much traffic each exit node consumed, with weekly/monthly reports
- **Latency & stability**: 24h latency curve, P95, 7-day availability and switch count
- **Kernel log**: raw sing-box logs, filterable by level

### Tools: a professional diagnostic suite

![Chain trace: per-hop timing breakdown for a domain](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/chain-trace.png)

**Chain trace** breaks a domain's full path into hops: inbound → DNS → classifier → policy → exit → target, each timed separately so the slow hop is obvious.

![Unlock test: streaming and AI availability matrix](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/unlock-test.png)

- **Unlock test**: Netflix / Disney+ / ChatGPT / YouTube / TikTok matrix with real exit regions (unlocked / partial / unavailable)
- **Leak test**: five-dimension check across exit, DNS, coverage, routing and browser privacy, plus strict WebRTC/STUN blocking and IPv6 egress control
- **Config check**: 11 validations against the sing-box config about to be generated; fixable items auto-repair
- **Network diagnostics**: 14 live checks (kernel, proxy port, TUN, DNS…) with a self-healing failover log and exportable report

![Automation: Profiles, network awareness and scheduled tasks](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/automation.png)

**Automation** lets AirLane act on its own: Profiles (whole policy + DNS sets, switchable in one click), network-aware triggers (switch Profile when Wi-Fi changes), and scheduled tasks.

### Settings: system and kernel

![Network settings: TUN mode, system proxy and mixed port](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/settings-network.png)

- **TUN mode**: system-level traffic capture, IPv4/IPv6 dual-stack; once the kernel service is installed TUN stays active without re-elevation
- **System proxy / mixed port**: HTTP/HTTPS takeover via system proxy; local mixed port defaults to 7890
- **Domain sniffing**: sniff TLS SNI / HTTP Host / QUIC on bare-IP traffic before routing
- **DNS**: mainland-China / overseas schemes, DoH, Fake-IP (198.18.0.0/15), pollution detection, split-DNS leak prevention
- **Kernel**: sing-box, MUX multiplexing, log level, automatic snapshot before apply

> ⚠️ TUN mode needs admin rights and the Wintun driver (a system extension grant on macOS). The first enable installs the kernel service; afterwards it runs permanently without re-elevation.

![Identity mode: user account vs. anonymous mode](https://cdn.jsdelivr.net/gh/MirrorGroup/airlane-web@main/public/docs-images/welcome/settings-user.png)

**Identity mode** decides how configs and shared resources sync:

- **User account**: username/password, email OTP or Google SSO, full quotas
- **Anonymous mode**: no credentials — generate a pairing code on airlane.cloud (XXXX-XXXX, valid 10 min, single use) to bind up to 2 devices, with access to shared VPS, residential-IP and Mesh resources

> Anonymous identities have no account or password — credentials live on the device only, are reclaimed after long inactivity, and get no config-template quota. Choose a user account for multi-device sync or full quotas.

**Routing Profiles** in config management snapshot your policies, rule sets and user rules — the built-in "AirLane recommended" profile works out of the box; advanced users can view and edit the final sing-box `config.json` directly.

When minimized to the tray, the tray menu switches each group's exit or disconnects without opening the main window.

## Up and running in five minutes

1. **Install** — grab the build for your platform from the [download page](https://www.airlane.cloud/en/download). First launch runs fully local — no signup needed.
2. **Import a subscription** — open Subscriptions → Add config, then paste a subscription URL or import a Clash YAML / local file.
3. **Check the routing profile** — in Settings → Config management, make sure the "AirLane recommended" Routing Profile is active — exits come pre-grouped by purpose.
4. **Connect** — back on the Dashboard, hit connect. To capture all traffic, enable TUN mode under Settings → Network.
5. **Verify the path** — open Tools → Chain trace, enter a domain and confirm it exits where you expect.

Full walkthrough: [Quick Start](https://www.airlane.cloud/en/docs/quick-start).

## Privacy and data

- **Local-first**: while signed out, everything stays on the device; node credentials live in the system keychain (Credential Manager / Keychain)
- **Sign-in is only for sync**: identity, quotas and PoolVIP / Mesh shared resources need an account; proxied traffic never passes through AirLane servers
- **Anonymous mode**: no email or password — bind with a pairing code; long-offline anonymous identities are reclaimed

## FAQ

<details><summary>What kernel does AirLane use?</summary>sing-box. AirLane builds a visual policy layer on top of it — the policy tree compiles to a native sing-box config.json; no fork, no private protocol.</details>
<details><summary>Can I use it without an account?</summary>Yes. Everything runs locally while signed out. For multi-device sync or shared resources, pick anonymous mode (pairing code, no email) or register an account.</details>
<details><summary>Which proxy protocols are supported?</summary>38+, including Hysteria2, TUIC, VLESS + Reality, Trojan, Shadowsocks-2022, VMess, WireGuard — all natively via the sing-box kernel.</details>
<details><summary>How is AirLane different from Clash / mihomo clients?</summary>Clash/mihomo are rule-driven proxy kernels. AirLane adds a full visual policy system on top: a four-layer traffic model, the compiled route chain, hit analytics, chain tracing, automation Profiles, plus PoolVIP / Mesh cloud resources.</details>
<details><summary>Which platforms are supported?</summary>Windows, macOS, Linux, OpenWrt, iOS and Android.</details>
<details><summary>Is my traffic logged or uploaded?</summary>No. Connection records and traffic stats stay on the device. AirLane servers only carry account, quota and shared-resource metadata — never your proxied traffic.</details>

## Next steps

- [Quick Start](https://www.airlane.cloud/en/docs/quick-start): add an exit, create policies, verify with chain trace
- [Account Center](https://www.airlane.cloud/en/docs/account-center): anonymous identities, pairing codes, devices and quotas
- [Blog](https://www.airlane.cloud/en/blog): protocol explainers and hands-on guides
