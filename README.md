# RagTAK

A single script that sets up a complete tactical communications server — ready for ATAK, WinTAK, voice, video, and remote management.

---

## What does it do?

Running one command installs and configures everything:

- **TAK Server** — the core. ATAK and WinTAK devices connect here to share locations, maps, and messages
- **RagTak Admin Panel** — a web interface to manage services, create users, and download connection bundles
- **Mumble** — low-latency voice comms, like a self-hosted TeamSpeak
- **Node-RED** — visual automation tool to connect TAK data to other systems
- **MediaMTX** — video streaming (RTSP/HLS/WebRTC) for drone feeds and cameras
- **Certificates** — automatically generated so all connections are encrypted
- **Firewall** — configured automatically
- **OpenVPN** *(installed by default)* — all services are locked behind the VPN — only SSH and the OpenVPN port are reachable from the internet. Clients connect via the OpenVPN Connect app before accessing TAK, Mumble, or the admin panel. Pass `--no-openvpn` to skip it.

---

## Before you start

### 1. Get the TAK Server package

TAK Server is free but requires registration — it is export-controlled software.

1. Go to [tak.gov](https://tak.gov) and create a free account
2. Navigate to **Products → TAK Server**
3. Download the file named `takserver_5.7-RELEASE8_all.deb`
4. Put that file in the same folder as `install_tak.sh`

### 2. Check your system

This script works on:
- Ubuntu 22.04 or 24.04 LTS
- Debian 11 or 12
- Linux Mint 21+

It does **not** work on:
- Windows or macOS (run it on a Linux server or VM)
- Non-LTS Ubuntu releases (e.g. 23.10, 24.10, 25.04) — TAK Server is only validated against LTS releases and the `.deb` package may fail to install on non-LTS due to library version differences

### 3. If you are using a VPS (cloud server)

The script automatically configures the firewall on your server (UFW). However, VPS providers also run their own firewall at the network level — outside the server — and the script cannot touch that. You need to open these ports in your **provider's control panel** manually, before running the script:

| Port | Protocol | What it's for |
|------|----------|---------------|
| 22 | TCP | SSH — **keep this open or you will lose access** |
| 8089 | TCP | ATAK / WinTAK connections |
| 8443 | TCP | TAK web admin panel |
| 8446 | TCP | Certificate enrollment |
| 8554 | TCP + UDP | Video streaming (RTSP) |
| 8888 | TCP | Video streaming (HLS) |
| 8889 | TCP | Video streaming (WebRTC) |
| 8189 | UDP | Video streaming (WebRTC ICE) |
| 64738 | TCP + UDP | Mumble voice |
| 1880 | TCP | Node-RED |
| 8080 | TCP | RagTAK Admin Panel |
| 1194 | UDP | OpenVPN *(default — omit only if you used `--no-openvpn`)* |

> OpenVPN is installed by default. In that case, ports 8089, 8443, 8080, 1880, and 64738 are **not** needed in the provider firewall — they are blocked from the internet and only reachable through the VPN tunnel. Only open 22 (SSH) and 1194 (OpenVPN). Pass `--no-openvpn` to the installer if you want all services exposed directly instead.

> Where to find this setting: AWS → Security Groups, DigitalOcean → Firewall, Hetzner → Firewall, Vultr → Firewall Rules.

---

## Installation

### Option A — Basic install (no domain name)

Use this if you just have an IP address.

```bash
sudo bash install_tak.sh
```

### Option B — With a domain name (recommended for internet-facing servers)

If you have a domain name pointed at your server, the script will automatically get a trusted SSL certificate from Let's Encrypt. This means:
- No certificate warnings in the browser
- ATAK connects without needing to import a trust store

```bash
DOMAIN=tak.example.com sudo bash install_tak.sh
```

Add an email to receive expiry notifications:
```bash
DOMAIN=tak.example.com LE_EMAIL=you@example.com sudo bash install_tak.sh
```

### Command-line options

| Flag | Effect |
|------|--------|
| `--openvpn` | Install OpenVPN (this is the default — listed for clarity). |
| `--no-openvpn` | Skip OpenVPN. All services are exposed on the public network. |
| `--use-ldap <url> <base-dn> [<admin-dn> <admin-pass>]` | Enable OpenLDAP login for the admin panel. Login binds as `uid=<username>,ou=people,<base-dn>` and only succeeds if the user is a member of `cn=tak-admin,ou=groups,<base-dn>`. Example: `--use-ldap ldap://10.8.0.2:389 "dc=example,dc=com" "cn=admin,dc=example,dc=com" "secret"` |
| `-h`, `--help` | Show usage and exit. |

Examples:
```bash
# Default — installs OpenVPN, services are VPN-only
sudo bash install_tak.sh

# Skip OpenVPN — services are directly reachable on their public ports
sudo bash install_tak.sh --no-openvpn

# Skip OpenVPN together with a domain name for Let's Encrypt
DOMAIN=tak.example.com sudo bash install_tak.sh --no-openvpn

# Enable LDAP login for the admin panel
sudo bash install_tak.sh --use-ldap ldap://10.8.0.2:389 "dc=example,dc=com" "cn=admin,dc=example,dc=com" "secret"
```

> The script takes about 2–5 minutes. Do not close the terminal while it runs.

---

## After installation

At the end of the script you will see a summary like this:

```
============================================================
  TAK Server Installation Complete
============================================================

  Service status
    TAK Server : active
    PostgreSQL : active
    Mumble     : active
    Node-RED   : active
    MediaMTX   : active
    RagTak     : active

  Endpoints
    Web Admin  : https://192.168.1.11:8443
    CoT/ATAK   : ssl://192.168.1.11:8089
    Mumble     : 192.168.1.11:64738
    Node-RED   : http://192.168.1.11:1880
    RagTak     : https://192.168.1.11:8080

  Mumble
    Superuser  : SuperUser / <generated-password>

  Node-RED
    Username   : admin
    Password   : <generated-password>

  RagTak Admin Panel
    URL        : https://192.168.1.11:8080
    Username   : Admin
    Password   : <generated-password>

  Next steps
    1. Import .../tak-admin.p12 into Firefox/Chrome
    TAK Admin  : tak-admin / <generated-password>  (web login, port 8443)
    ...
```

**Save this output** — it contains generated passwords you will need.

### Where are my files?

All certificates are copied to a `certs/` folder next to `install_tak.sh`:

```
install_tak.sh
certs/
  root-ca.pem          ← import into your browser
  tak-admin.p12        ← admin certificate for the web panel
  truststore-root.p12  ← trust store for ATAK / WinTAK
  client1.p12          ← device certificate (one per device)
  client2.p12
  ...
```

---

## RagTak Admin Panel

The admin panel is a web interface to manage your server after install. Open it at:

```
https://<your-server-ip>:8080
```

The panel is served **only over HTTPS** (there is no plain-HTTP listener), because the login form carries your password and the pages show service passwords. It presents the TAK server's own certificate, the one ports 8443 and 8446 use, so the browser warns until the TAK CA is trusted (see *Connecting your browser*). With Let's Encrypt (`DOMAIN=…`) it presents that certificate instead. An old bookmark to `http://…:8080` no longer works: change it to `https://`.

**QR codes for devices** point at the panel too (`https://…:8080/share/<token>`). A phone that does not trust the TAK CA yet shows a certificate warning before the download.

**Updating the panel on a server that is already installed:** copy the new `install_tak.sh` to the server and run

```bash
sudo bash install_tak.sh --panel-only
```

It replaces `/opt/takadmin/takadmin.py` (the old file is kept next to it as `takadmin.py.bak-<time>`) and restarts the panel. Nothing else on the server is touched. If the new panel does not answer over HTTPS, the old one is put back.

Log in with `Admin` and the password printed in the install summary.

### What you can do

- **Dashboard** — see which services are running and restart any of them
- **Users** — create a new TAK user in one click. It generates a TAK certificate and registers it on the server automatically
- **Downloads** — download ready-to-use bundles:
  - **Browser bundle** — root CA + admin cert, packaged with import instructions for Firefox
  - **ATAK bundle** — client cert per user, ready to copy to a phone

---

## Connecting your browser (TAK web admin)

The TAK web admin at port 8443 supports two login methods:

- **Certificate login** — import `tak-admin.p12` into your browser (see steps below). This is the primary method and works in all browsers.
- **Username / password login** — use `tak-admin` and the password printed in the install summary under **TAK Admin**. This works without any certificate import, directly at the login screen.

To use certificate login, import two files into your browser first.

### Firefox

**Step 1 — Import the certificate authority**

1. Open Firefox → type `about:preferences#privacy` in the address bar
2. Scroll down to **Certificates** → click **View Certificates**
3. Go to the **Authorities** tab → click **Import**
4. Select `root-ca.pem` from the `certs/` folder
5. Check **Trust this CA to identify websites** → click OK

**Step 2 — Import your admin certificate**

1. Still in the Certificate Manager → go to **Your Certificates** tab
2. Click **Import** → select `tak-admin.p12` from the `certs/` folder
3. Password: `atakatak`

**Step 3 — Open the admin panel**

Close and reopen Firefox completely, then go to:
```
https://<your-server-ip>:8443
```

Firefox will ask which certificate to use — select `tak-admin`.

### Chrome / Chromium

1. Go to `chrome://settings/certificates`
2. Under **Authorities** → click **Import** → select `root-ca.pem` → check **Trust this certificate for identifying websites**
3. Under **Your certificates** → click **Import** → select `tak-admin.p12` → enter password `atakatak`
4. Fully restart Chrome, then go to `https://<your-server-ip>:8443`

> **With Let's Encrypt:** Skip the CA import step entirely. Only import `tak-admin.p12`.

> **Tip:** The RagTak Admin Panel at port 8080 has a **Downloads → Browser bundle** link that packages both files with step-by-step instructions.

---

## Connecting ATAK (Android) and iTAK (iOS)

Each device needs its own client certificate. The script generates five: `client1.p12` through `client5.p12`. Use one per device — do not share the same `.p12` between two devices.

The same certificates and connection steps work for both ATAK (Android) and iTAK (iOS) — the apps use the same `.p12` format and connect to the same server on port 8089.

### Without Let's Encrypt

1. Copy these two files to your phone (USB cable, email, or cloud storage):
   - `truststore-root.p12` — password: `atakatak`
   - `client1.p12` — password: `atakatak`

2. In ATAK: **Settings → Network Preferences → TAK Servers → +**
3. Fill in:
   - Server address: your server IP or domain
   - Port: `8089`
   - Protocol: `SSL`
   - Trust Store: `truststore-root.p12` — password: `atakatak`
   - Client Certificate: `client1.p12` — password: `atakatak`
4. Tap OK — the dot next to the server should turn green

### With Let's Encrypt

1. Copy only `client1.p12` to your phone
2. Follow the same steps above but leave the Trust Store field empty
3. Connect to your domain name instead of an IP

> **Tip:** The RagTak Admin Panel has a **Downloads** page where you can grab a per-user ATAK bundle (cert + README) in one zip.

> **QR code transfer (no USB):** The Downloads page has a **QR button** next to each ATAK
> bundle and `.ovpn` file. Click it on your desktop — a 15-minute single-use QR code appears.
> Scan with your phone camera to download directly. No USB required.
>
> **OpenVPN mode:** The phone must be connected to the VPN before scanning (admin panel is
> only reachable at `10.8.0.1:8080`). For a brand-new device, transfer its `.ovpn` file once
> via USB or messaging app, connect VPN, then use QR for all future cert downloads.

---

## Connecting via OpenVPN

OpenVPN is installed by default (unless you passed `--no-openvpn`). In that case, all services (TAK, Mumble, Node-RED, admin panel) are only reachable through the VPN tunnel. You must connect OpenVPN first, then connect ATAK/iTAK to `10.8.0.1` instead of the public IP.

Client config files (one per device) are in the `certs/` folder:

| File | For |
|------|-----|
| `tak-admin.ovpn` | Admin workstation |
| `client1.ovpn` | ATAK device 1 |
| `client2.ovpn` | ATAK device 2 |
| `wintak.ovpn` | WinTAK workstation |

### Android / iOS (ATAK, iTAK)

1. Install **OpenVPN Connect** from the Play Store or App Store
2. Tap **+** → **Import from file** → select the `.ovpn` file for that device
3. Tap **Connect**
4. In ATAK/iTAK, set the TAK server address to `10.8.0.1:8089` (VPN address, not public IP)

### Windows / Linux

1. Install OpenVPN from [openvpn.net](https://openvpn.net/community-downloads/)
2. Import the `.ovpn` file and connect
3. Set WinTAK server address to `10.8.0.1:8089`

### Admin panel and Node-RED when using OpenVPN

Once connected to VPN:
- RagTAK Admin Panel: `https://10.8.0.1:8080`
- Node-RED: `http://10.8.0.1:1880`

---

## Connecting WinTAK (Windows)

Same files and same steps as ATAK above. Use `client2.p12` (or any unused client cert).

To create a named password-based account for WinTAK (in addition to the certificate):
```bash
sudo java -jar /opt/tak/utils/UserManager.jar usermod -A -p 'YourPassword' WinTAK
```

> `-A` grants administrator rights. Leave it out if you want a regular user account.

---

## Connecting Mumble (voice)

1. Download the Mumble client from [mumble.info](https://www.mumble.info)
2. Add a new server:
   - Address: your server IP or domain
   - Port: `64738`
   - Username: anything you like
   - Password: the server password from the install summary (if one was set)
3. Connect

The **SuperUser** password printed in the summary lets you create channels and manage permissions from the Mumble client.

---

## Node-RED

Open in any browser:
```
http://<your-server>:1880
```

Log in with the username and password from the install summary.

Node-RED lets you visually wire together TAK events, MQTT, webhooks, databases, and more — no coding required for basic flows.

---

## MediaMTX (video streaming)

MediaMTX receives video streams and re-publishes them in multiple formats. Useful for drone feeds, IP cameras, or body cameras.

### Sending a stream to the server

From a drone controller, camera, or OBS:
```
rtsp://<your-server-ip>:8554/<stream-name>
```

Replace `<stream-name>` with any name you choose (e.g. `drone1`).

### Watching a stream

| Format | URL |
|--------|-----|
| RTSP | `rtsp://<server>:8554/<stream-name>` |
| HLS (browser) | `http://<server>:8888/<stream-name>` |
| WebRTC (browser) | `http://<server>:8889/<stream-name>` |

Open the HLS or WebRTC URL directly in a browser — no app needed. Use RTSP in VLC or any RTSP-capable player.

---

## Customisation

You can override any of these before running the script:

| Variable | Default | Description |
|----------|---------|-------------|
| `DOMAIN` | *(empty)* | Your domain name — enables Let's Encrypt |
| `LE_EMAIL` | *(empty)* | Email for Let's Encrypt expiry warnings |
| `CERT_PASS` | `atakatak` | Password for all generated certificates |
| `MUMBLE_SERVER_NAME` | `TAK Mumble` | Name shown in Mumble server browser |
| `MUMBLE_PASS` | *(empty)* | Mumble server password (empty = open server) |
| `MUMBLE_MAX_USERS` | `50` | Max simultaneous Mumble connections |
| `NODERED_USER` | `admin` | Node-RED login username |
| `NODERED_PASS` | *(auto-generated)* | Node-RED login password |
| `TAKADMIN_PORT` | `8080` | RagTak Admin Panel port |
| `TAKADMIN_PASS` | *(auto-generated)* | RagTak Admin Panel password |
| `TAKADMIN_CERT` / `TAKADMIN_KEY` | *(the TAK server certificate)* | Set in `takadmin.service` to give the panel another certificate and key (PEM). The installer sets them to the Let's Encrypt files when `DOMAIN` is used |
| `TAK_ADMIN_PASS` | *(auto-generated)* | TAK web admin (port 8443) password for the `tak-admin` user |
| `INSTALL_OPENVPN` | `yes` | Override the OpenVPN default (`--no-openvpn` flag takes precedence) |
| `OPENVPN_PORT` | `1194` | OpenVPN listen port |
| `OPENVPN_PROTO` | `udp` | OpenVPN protocol (`udp` or `tcp`) |
| `OPENVPN_SUBNET` | `10.8.0` | VPN subnet — server gets `.1`, clients get `.2+` |
| `SKIP_MEDIAMTX` | *(unset)* | Set to any value to skip MediaMTX install |
| `LDAP_URL` | *(empty)* | LDAP server URL, e.g. `ldap://10.8.0.2:389`. Set together with `LDAP_BASE_DN` and `USE_LDAP=yes` to enable LDAP login |
| `LDAP_BASE_DN` | *(empty)* | Base DN, e.g. `dc=example,dc=com`. Login binds as `uid=<username>,ou=people,<base-dn>` |

Example:
```bash
DOMAIN=tak.myunit.com \
MUMBLE_SERVER_NAME="Alpha Team" \
MUMBLE_PASS="voicepass" \
NODERED_PASS="flowpass" \
sudo bash install_tak.sh
```

---

## Troubleshooting

**TAK Server not starting**
```bash
sudo systemctl status takserver
sudo tail -50 /opt/tak/logs/takserver-messaging.log
```

**ATAK shows "Socket is closed" or "IO Error"**
- Confirm port 8089 is open on all firewalls (both UFW and your VPS provider's)
- Use `truststore-root.p12` as the trust store, not `root-ca.pem`

**Browser shows certificate error**
- Make sure you imported both `root-ca.pem` (Authorities) and `tak-admin.p12` (Your Certificates)
- Close and reopen the browser completely after importing

**RagTak Admin Panel not loading**
```bash
sudo systemctl status takadmin
sudo journalctl -u takadmin -n 50
```

**Mumble not connecting**
```bash
sudo systemctl status mumble-server
sudo journalctl -u mumble-server -n 50
```

**Node-RED not loading**
```bash
sudo systemctl status node-red
sudo journalctl -u node-red -n 50
```

**OpenVPN not connecting**
```bash
sudo systemctl status openvpn@server
sudo journalctl -u openvpn@server -n 50
```

**Can't reach TAK / admin panel after connecting OpenVPN**
- Confirm the tunnel is up: `ip addr show tun0` should show a `10.8.0.x` address
- Use `10.8.0.1` as the server address, not the public IP
- Check UFW allows traffic from the VPN subnet: `sudo ufw status`

---

## Clean reinstall

If something goes wrong and you want to start fresh, use the included reset script:

```bash
sudo bash reset_vps.sh
```

Then run the installer again.

Or manually:

```bash
sudo systemctl stop takserver mediamtx mumble-server node-red takadmin
sudo apt-get purge -y takserver mumble-server
sudo rm -rf /opt/tak /opt/takadmin
sudo -u postgres dropdb --if-exists cot
sudo -u postgres dropuser --if-exists martiuser
sudo npm uninstall -g node-red
sudo userdel -r nodered 2>/dev/null || true
sudo rm -f /etc/letsencrypt/renewal-hooks/deploy/takserver.sh
sudo rm -f /etc/systemd/system/takadmin.service
sudo systemctl daemon-reload
sudo bash install_tak.sh
```
