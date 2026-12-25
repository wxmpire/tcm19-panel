<div align="center">

# TCM19 Panel

**A personal VPN and proxy management panel**<br>
Persian (RTL) · English · Russian interface

![version](https://img.shields.io/badge/version-1.99.14-2f6fed?style=flat-square)
![python](https://img.shields.io/badge/FastAPI-SQLite-009688?style=flat-square)
![os](https://img.shields.io/badge/Ubuntu%20%2F%20Debian-supported-e95420?style=flat-square)
![engines](https://img.shields.io/badge/engines-11-8957e5?style=flat-square)

[Install](#install) · [Features](#features) · [Menu](#the-tcm19-menu) · [Nodes](#extra-servers-nodes) · [FAQ](#faq) · **[راهنمای فارسی](README.fa.md)**

</div>

---

## Highlights

| | |
|---|---|
| 🧩 **11 engines** | Xray, sing-box, Mihomo, WireGuard, AmneziaWG, OpenVPN, OpenConnect, Juicity, Telegram MTProxy, dnstt, Slipstream |
| 👥 **Users and resellers** | Quotas, expiry, device and speed limits, reseller admins, a personal subscription page with QR codes |
| 🌍 **Many servers, one panel** | Add extra servers as nodes and give every user their configs |
| 🛡️ **Built for filtering** | DNS tunnels, Smart DNS, clean Cloudflare IPs, Fragment and Mux, per-country exits (Tor, Psiphon, NordVPN) |
| 🔁 **Smart routing** | Outbounds with auto failover groups, Iran-direct rules, per-user blocks (torrent, ads, adult, QUIC) |
| 🩺 **Easy to run** | Server diagnostics, health alerts, in-panel updates, automatic backups, Telegram bot |

> [!TIP]
> Just want it running? Jump to [Install](#install): one command on a fresh Ubuntu or Debian server, then `tcm19` opens the menu.

## Contents

- [Screenshots](#screenshots)
- [Install](#install)
- [Update and remove](#update-and-remove)
- [Features](#features)
- [The `tcm19` menu](#the-tcm19-menu)
- [Extra servers (nodes)](#extra-servers-nodes)
- [User subscription page](#user-subscription-page)
- [Reseller admins](#reseller-admins)
- [Telegram bot](#telegram-bot)
- [API](#api)
- [Backup and restore](#backup-and-restore)
- [Security](#security)
- [FAQ](#faq)
- [Version history](#version-history)
- [Disclaimer](#disclaimer)

---

## Screenshots

<div align="center">

| Users | User form and blocks |
|:---:|:---:|
| <img src="docs/screenshots/en/users.png" width="300"> | <img src="docs/screenshots/en/user-form.png" width="300"> |

| Server health | Extra servers (nodes) |
|:---:|:---:|
| <img src="docs/screenshots/en/health.png" width="300"> | <img src="docs/screenshots/en/nodes.png" width="300"> |

| Reseller admins |
|:---:|
| <img src="docs/screenshots/en/resellers.png" width="300"> |

</div>

> [!NOTE]
> Screenshots use made-up sample data. The panel speaks Persian, English and Russian (language button in the top bar); these screenshots are the English interface, see [README.fa.md](README.fa.md) for the Persian ones.

---

## Install

Requirements:

- A fresh Ubuntu or Debian server and `root` access
- If you use a domain: it must point at the server's IP (needed for a free SSL certificate)
- The panel port and your inbound ports must be open in the firewall

### One-line install

```bash
bash <(curl -Ls https://raw.githubusercontent.com/wxmpire/TCM19-panel/main/install.sh) https://raw.githubusercontent.com/wxmpire/TCM19-panel/main/vpnpanel-installer.tgz
```

The installer asks the following (press Enter for a random or default value):

1. Install with an **IP** or a **domain** (a domain gets a free SSL certificate)
2. Admin username and password
3. Which engines to install: Xray, sing-box, Mihomo, WireGuard, OpenVPN

When it finishes it prints the panel address and login. Open the management menu any time with `tcm19`. The other engines (AmneziaWG, OpenConnect, Juicity, MTProxy, dnstt, Slipstream) are installed later from the **Engines** page or the menu.

### Unattended install (environment variables)

```bash
PANEL_MODE=domain PANEL_DOMAIN=example.com PANEL_PORT=34567 \
PANEL_USER=admin PANEL_PASS='a-strong-password' \
INSTALL_XRAY=1 INSTALL_SINGBOX=1 \
bash <(curl -Ls https://raw.githubusercontent.com/wxmpire/TCM19-panel/main/install.sh) https://raw.githubusercontent.com/wxmpire/TCM19-panel/main/vpnpanel-installer.tgz
```

Variables: `PANEL_MODE` (`ip` or `domain`), `PANEL_DOMAIN`, `PANEL_PORT`, `PANEL_PATH` (secret path, `none` = no path), `PANEL_USER`, `PANEL_PASS`, `INSTALL_XRAY`, `INSTALL_SINGBOX`, `INSTALL_MIHOMO`, `INSTALL_WIREGUARD`.

### Install from a package file (no hosting needed)

Upload `tcm19-X.Y.Z.tgz` to `/root` (for example with SFTP), then:

```bash
cd /root && tar xzf tcm19-X.Y.Z.tgz && bash vpnpanel-installer/install.sh
```

---

## Update and remove

> [!TIP]
> The easiest way: open **Server → Panel update** and press the button.

**From the panel:** open **Server → Panel update**. It shows the installed version and the latest one on GitHub, and one button runs the update. A backup of the panel files is made in `/root` first, and the update rolls back by itself if the panel does not start.

**From the terminal:** `tcm19 update` (latest from GitHub) or `tcm19 update /path/to/file.tgz` (a specific package). Running the install command again also works: only the code changes, data and services are kept. Afterwards hard-refresh the browser (`Ctrl+F5`).

**Roll back:** `tcm19` → option 4. **Uninstall:** `tcm19` → option 5.

Data lives in `/opt/vpnpanel/data/` (database: `panel.db`).

---

## Features

### Users and subscriptions

- Data quota, expiry date, periodic usage reset
- Simultaneous device limit (counted from concurrent IPs)
- Speed limit for WireGuard and OpenVPN
- Bulk user creation, kicking online users, an "Online" page
- Account-sharing detection by IP country (warn, Telegram alert, or automatic disable)
- Activity log and usage charts (per user, per server, top users, day/week/month)
- **Config names:** `username (inbound name)`, for example `Amir (Finland static)`. Per-country exits are named `Amir (🇨🇦 Canada)`
- **Status lines (optional):** two non-connecting rows at the top of the app's list showing data and days left, and a warning row for expired or out-of-data users
- Import from other panels: 3x-ui / Sanaei (`x-ui.db`), Marzban, Marzneshin, Nova and a raw Xray `config.json`. Users, inbounds (Reality keys kept), tunnels, outbounds, routing rules and resellers are imported; a preview comes first and nothing is deleted

### Protocols and engines

| Engine | Protocols |
|---|---|
| **Xray** | VLESS, VMess, Trojan, Shadowsocks (Reality, TLS, WebSocket, gRPC, HTTPUpgrade, XHTTP, …), SOCKS5/HTTP |
| **sing-box** | The same family, plus Hysteria2, TUIC, Hysteria, AnyTLS, NaiveProxy, ShadowTLS |
| **Mihomo** | Mieru, Sudoku, ShadowQUIC, TrustTunnel |
| **WireGuard** | Keys and IP generated per user, file and QR |
| **AmneziaWG** | Obfuscated WireGuard on its own interface, port and subnet |
| **OpenVPN** | CA and a certificate per user generated automatically, `.ovpn` file |
| **OpenConnect (ocserv)** | Cisco AnyConnect compatible; works with the Cisco Secure Client, OpenConnect apps; uses each user's panel username and password |
| **Juicity** | QUIC-based proxy; a `juicity://` link per user (traffic is not counted per user, see FAQ) |
| **Telegram MTProxy** | A personal `tg://proxy` link per user (FakeTLS / Secure / Classic) plus the WEB proxy of Telegram Desktop |
| **dnstt** | DNS tunnel for heavy filtering, with ready-made clients per user |
| **Slipstream** | QUIC-based DNS tunnel, usually several times faster than dnstt; bundles for Android, iOS, Windows and Mac |

From the **Engines** page you can install, update, start/stop, restart or remove every engine and read the install log. dnstt and Slipstream can share UDP port 53 with Smart DNS.

### Outbounds and routing

- Direct, Block, Cloudflare WARP, Tor, Psiphon (per country)
- **NordVPN** (NordLynx) with an account token; several countries in one go
- SOCKS5, HTTP, Shadowsocks and WireGuard upstreams
- **Auto group (failover):** several outbounds in one group; traffic goes through the fastest one that works and moves on when it fails
- Routing rules by inbound, domain (`geosite:` …), IP (`geoip:`), port, network and protocol
- Every save is checked by the engine before it is applied and rolled back on error
- A test button sends a real request through the outbound and shows the exit IP and country
- **Per-country exits for users:** each Tor / Psiphon / NordVPN exit becomes its own config in the subscription

### Client configs

- Full **JSON configs for Xray and sing-box** (`/sub/TOKEN/xray`, `/sub/TOKEN/singbox`) and a **Clash / Mihomo** config, with optional **Fragment** and **Mux**
- **Iran direct (optional):** Iranian sites and IPs open without the VPN (Xray and Clash fully; sing-box for `.ir` domains, well-known Iranian sites and IPs it is connected to directly)
- **Clean Cloudflare IPs:** the panel scans for clean Cloudflare IPs automatically (from the panel or from a node) and adds extra configs that use them, for domains that are proxied by Cloudflare. The port is selectable (default 2096)
- Cloudflare IP scanner page, usable from a node inside the target country

### Per-user and per-reseller blocks

On/off switches in the user form and the reseller form:

- Block BitTorrent
- Block ads
- Block adult sites
- Block QUIC (UDP/443)

A block turned on for a reseller applies to all of their users. They work on Xray inbounds (and nodes).

### Smart DNS

Users only set the server's address as DNS on a phone, router or console (PlayStation, Xbox, Nintendo). Listed sites (AI services, games, music and video, developer tools, or your own domains) go through this server, everything else resolves normally. Includes DNS over TLS (port 853), DNS over HTTPS (`/dns-query` on the panel domain), an SNI proxy on ports 443 and 80, automatic or manual ports, rate limiting and an allow-list.

### Tunnels

Simple forward, forward via an outbound, reverse tunnel, SSH tunnel and kernel forward (iptables), each with connection instructions and a traffic counter.

### Server health and diagnostics

- **Health:** CPU / RAM / disk charts, alerts in the log and Telegram with adjustable thresholds, and a check that inbound ports are still answering
- **Server diagnostics:** one button checks engines, listening ports, port clashes, the ufw firewall, certificate expiry, the panel domain's DNS record, IP forwarding, clock sync, disk space, whether the server can reach GitHub and go.dev, and subnet overlaps, and says how to fix each problem
- Inbound connection test: port, domain/DNS, TLS certificate and Reality target

### Extra servers (nodes)

Xray and WireGuard on other servers, managed from this panel. Details below.

---

## The `tcm19` menu

After installing, type `tcm19` in the terminal:

| No. | Action |
|---|---|
| 1 – 5 | Reinstall, update, update the menu, roll back, uninstall |
| 6 – 10 | Reset admin username and password, unlock login, reset settings, change panel port, view settings |
| 11 – 18 | Start, stop, restart the panel, restart the engines, status, logs, autostart on, autostart off |
| 19 – 24 | SSL certificate, Cloudflare certificate, server IPs, firewall (ufw), SSH tunnel / panel bind, Engines Manager |
| 25 – 27 | BBR, geo files, speed test |
| 28 | Backup / restore the database |
| 29 | Log out all panel sessions |
| 30 | Telegram bot |

The **Engines Manager** lists all 11 engines; pick one to install, update, start, stop, restart, read its log or remove it.

Shortcuts: `tcm19 engines`, `tcm19 kick`, `tcm19 update [file|url]`, `tcm19 backup`, `tcm19 status`.

---

## Extra servers (nodes)

Users, quotas and subscription links stay in the main panel. A small agent runs on the second server; the panel pushes the config to it, collects usage and adds that server's configs to every user's subscription.

**On the second server** (from the main panel: Servers → Add server shows the one-line install command), or from a package file:

```bash
cd /root && tar xzf tcm19-X.Y.Z.tgz && bash vpnpanel-installer/install-node.sh
```

It prints an address and a **connection code**; enter them in the main panel under **Servers → Add server**.

Lost the connection code? On the node:

```bash
bash /root/vpnpanel-installer/install-node.sh show
```

Remove the node agent: `bash /root/vpnpanel-installer/install-node.sh uninstall`

**How it works:**

- The panel and node talk over HTTPS with a self-signed certificate pinned by its SHA-256 fingerprint (inside the connection code)
- Every request is HMAC-signed, with a clock-skew limit and replay protection
- VLESS / VMess / Trojan / Shadowsocks inbounds with Reality or without TLS run on nodes
- **WireGuard on a node:** tick "also enable WireGuard on this server"; keys and IPs are the panel's, and each node adds its own WG file to the user's subscription
- A Telegram message is sent when a node goes down or comes back, and an "update node agent" button is available

**Node limits:**

- Routing, tunnels and the panel's outbounds are not applied on nodes
- Online users, device/country limits and speed limits do not cover nodes
- OpenVPN on a node is not supported yet

---

## User subscription page

Opening the subscription link in a browser shows a personal page (VPN apps get the same link as a normal subscription):

- Status, data and time rings, a 14-day usage chart
- Copy and QR for the link and for each config
- "Add to app" buttons for iOS, Android, Windows and Mac
- Clash and WireGuard configs (one per node), AmneziaWG, OpenVPN file
- Sections for OpenConnect (server, username, password, apps), Telegram proxies, dnstt and Slipstream (ready-made clients)
- Three languages: Persian, English, Russian
- Custom colours, logo and a notice message from the settings

Force a view with `?page=1` (page) or `?raw=1` (app format). The page is `noindex`, but anyone who has the link can open it, so do not share it.

---

## Reseller admins

Separate admins with quotas (Settings → Admins):

- Maximum number of users and total data
- Allowed inbounds
- Blocks that are forced on for all of their users
- They only see their own users; the "My account" page shows their quota use

---

## Telegram bot

From Settings → Telegram bot or `tcm19` option 30:

1. Create a bot with @BotFather and enter its token in the panel
2. Send the bot the `/start CODE` command shown by the panel (valid for 24 hours)

Features: user and config management, status and engines, tunnels, automatic backups, speed test, Check-Host ping, updating by sending a file, alerts (IP/country limit, server health, node up/down), notices to users themselves (connection from the subscription page, data/expiry warnings, a renewal request button) and a mini app.

---

## API

Create keys under Settings → API (prefix `tcm_`):

- **Read-only** or **full** access
- For bots and scripts; sensitive routes (admin and key management) are not reachable with an API key
- Copy-ready code samples on the same page

---

## Backup and restore

Settings → Backup:

- Full `.tgz` backup: database, data, certificates, OpenVPN files, and the dnstt keys and Slipstream certificate (losing those would break every client of those tunnels)
- Automatic daily backup
- Restore from a file or from the server
- Import from another panel (see Features)

---

## Security

- JWT login valid for 30 days; changing the password or "log out all devices" revokes every session
- Login rate limiting per IP and username
- Passwords of at least 8 characters
- Security headers, `noindex` on the subscription page
- API keys with a scope and blocked paths
- Reseller panels can only reach allowed endpoints

If you find a security hole, please report it privately before publishing it (a private issue or a direct message).

---

## FAQ

<details>
<summary><b>Show all questions</b></summary>

**After an update the panel still shows the old page.**
Hard-refresh the browser (`Ctrl+F5`; on a phone, clear the cache).

**I forgot the admin password.**
`tcm19` → option 6.

**After several wrong passwords I cannot log in.**
`tcm19` → option 7 (unlock).

**I lost the node connection code.**
On the node: `bash /root/vpnpanel-installer/install-node.sh show`

**Ads or adult sites are not blocked.**
These need the geosite file that comes with Xray. Make sure Xray is fully installed and the settings were applied after the change.

**Users' countries are not shown.**
`geoip.dat` was not found; `tcm19` → option 26.

**An update broke something.**
`tcm19` → option 4 (roll back).

**Installing dnstt or AmneziaWG fails while downloading Go.**
`go.dev` may be blocked from your server. The installer already tries several mirrors and then `apt`. If all fail, put `go1.22.12.linux-amd64.tar.gz` on the server and run the install with `GO_TARBALL=/path/to/that/file`.

**Why is Juicity traffic not counted per user?**
Juicity has no traffic counters and all users share one UDP port. In the Juicity settings you can give it only to users without a data limit.

**Something is not working and I do not know what.**
Open **Server → Server diagnostics**; it checks engines, ports, firewall, certificate, DNS, clock and more, and tells you what to fix.

</details>

---

## Version history

<details>
<summary><b>Show the full version history</b></summary>

| Version | Highlights |
|---|---|
| v1.69 | Usage multiplier (this server and nodes); a save button in every settings card |
| v1.70 | MASQUE protocol (Xray): inbound + subscription-page card (v1.72.0: ALPN h2,h3,http/1.1) |
| v1.71 | Server check: engine config test, port conflicts, recent engine errors |
| v1.72 | Custom UUID per user, custom subscription text, suggested free port per template |
| v1.73 | Telegram sales bot (card/wallet/crypto/Zarinpal, editable menus, plans, orders) |
| v1.73.1 | Sales bot: approval errors shown, plans without inbounds fixed |
| v1.73.2 | Bots: API calls now work with a secret path (fixes HTTP 404 on approval) |
| v1.73.3 | Sales bot plans: WireGuard, OpenVPN, per-country exits |
| v1.73.4 | Sales bot plans: Telegram proxy + Cisco (OpenConnect) delivery |
| v1.73.5 | Per-user switches for Telegram proxy and OpenConnect (user form + sales-bot plans) |
| v1.73.6 | Sales bot: plan categories + category buttons inside submenus |
| v1.74.0 | Sales bot: visual bot designer, guided buy flow, coupons, referral, manual/reseller plans |
| v1.74.1 | Sales bot: unlimited submenu depth |
| v1.75.0 | Sales bot: sell from other servers/panels (TCM19 node, Marzban, 3x-ui, webhook) |
| v1.75.1 | Sales bot plans: device, speed and reset limits |
| v1.68.1 | General settings: each section in its own card |
| v1.68 | Secret path for the panel address; install asks for port and path |
| v1.67 | Service logs page; bulk actions on users (add days / data, reset usage) |
| v1.66.4 | Subscription page: quick 3-step guide for DNSTT and Slipstream |
| v1.66.3 | dnstt install: Go module mirrors when proxy.golang.org returns 403 |
| v1.66.2 | Clean-IP scan: falls back to Cloudflare DoH and shows the addresses it saw |
| v1.66.1 | Fix: proxied (orange cloud) domains with IPv6 records were not recognised in the clean-IP scan |
| v1.66 | Choose the TLS certificate per inbound, for OpenConnect and for Juicity |
| v1.65 | "Iran direct" routing in client configs; status lines in the subscription |
| v1.64 | New config naming, in-panel update page, tidy terminal menu, Juicity in Clash, clean IPs in JSON configs |
| v1.63 | Server diagnostics; dnstt keys and Slipstream certificate added to backups |
| v1.62 | Juicity engine |
| v1.61 | OpenConnect (ocserv) engine; Go download mirrors for dnstt and AmneziaWG |
| v1.60 | Automatic clean Cloudflare IP configs, selectable port |
| v1.59 | Auto group (failover) outbound |
| v1.58 | AmneziaWG engine |
| v1.56–57 | Slipstream engine and ready-made clients for Android, iOS, Windows, Mac |
| v1.55 | Full JSON configs for Xray and sing-box, Fragment and Mux |
| v1.54 | Smart DNS, DoT and DoH |
| v1.53 | dnstt DNS tunnel |
| v1.52 | Inbound connection tests |
| v1.51 | Import from 3x-ui, Marzban, Marzneshin, Nova and raw Xray configs |
| v1.50 | Telegram MTProxy engine |
| v1.49 | Usage chart, Cloudflare IP scanner, Telegram notices for users |
| v1.48 | One-command node install |
| v1.47 | Per-country exits with NordVPN; Persian / English / Russian UI; modern look |
| v1.45 | WireGuard on nodes |
| v1.44 | Per-user and per-reseller blocks (torrent, ads, adult, QUIC) |
| v1.41–43 | NordVPN as an outbound (NordLynx), several countries at once |
| v1.40 | WireGuard and OpenVPN on the Engines page |
| v1.38–39 | Multi-server panel (nodes) |
| v1.37 | Server health and account-sharing detection |
| v1.35 | Reseller admins, "My account", better subscription page |
| v1.34 | Activity log, online users, usage chart, device and speed limits |
| v1.33 | Telegram bot |
| v1.32 | Backup and restore |
| v1.27–29 | OpenVPN engine and engine management in the menu |
| v1.21–24 | Tunnels |
| v1.15–19 | Mihomo engine and the subscription page |

</details>

---

## Disclaimer

> [!WARNING]
> A personal tool, provided as is, without warranty. You are responsible for how you use it and for complying with local laws and your hosting provider's terms.
