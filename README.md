# wifi-ap – Wi-Fi access point for SMHUB

A small app for **SMLIGHT SMHUB OS** that creates a 2.4 GHz Wi-Fi network from the hub, meant for connecting home-automation devices directly to the hub.

- **The hub uses Ethernet while the AP is on**: the hub's own Wi-Fi connection is disconnected when the AP is turned on and reconnected when it is turned off (the AIC8800 cannot run both reliably, see below). Before turning the AP on, the app asks for confirmation and shows whether a wired connection is detected.
- **DHCP and DNS** for the clients (dnsmasq from SMHUB OS) and **internet sharing with NAT** (optional).
- **WPA2, WPA2/WPA3, WPA3 or open**, hidden SSID, password generator.
- **Automatic channel**: scans and picks the least busy of channels 1, 6 and 11. Manual channel 1–13 is also possible.
- **QR code** to connect a phone, and a **list of connected devices** (name, MAC, IP, signal, connected time, traffic).
- The AP comes back after a reboot if it was enabled; a watchdog restarts it if hostapd stops.
- Shows up in the hub panel like any other app (sidebar + iframe), with a **Spanish / English** UI and light/dark theme.

## Requirements

- SMHUB with **SMHUB OS 1.0.x** (tested on a **SMHUB Nano MG24**, SMHUB OS 1.0.2, smhub-services 1.x and 2.x, AIC8800 Wi-Fi).
- `hostapd`, bundled in the package (see Build): the `wpa_supplicant` shipped with SMHUB OS has no AP mode and there is no `hostapd` package, so NetworkManager cannot create access points.
- Everything else is already in SMHUB OS: `iw`, `dnsmasq`, `iptables`, `nmcli`, `qrencode` and Python 3 (standard library only).

**AIC8800 limitations (SMHUB Nano):**

- **2.4 GHz only.** An AP on 5 GHz hangs the driver while the hub Wi-Fi is connected (the hardware watchdog reboots the hub), and with the hub Wi-Fi disconnected hostapd reports AP-ENABLED on channels 36–48 but the network is not visible.
- **AP + Wi-Fi client together is unreliable.** On the same 2.4 GHz channel the AP beacons are intermittent (the network appears and disappears, phones fail to connect), and while the hub is connected on 5 GHz the AP does not transmit at all. That is why the app always disconnects the hub Wi-Fi while the AP is on: the hub needs to be connected by **Ethernet** (required when internet sharing is on).

## How it works

| File | Purpose |
|---|---|
| `app/server.py` | HTTP server and API on port 8096. Creates `ap0` (`iw ... interface add ap0 type __ap`), keeps it unmanaged by NetworkManager, writes `hostapd.conf`, runs hostapd and dnsmasq, sets up NAT with dedicated iptables chains (`WIFIAP_*`), and cleans everything up when the AP is turned off |
| `app/index.html` | Web UI (ES/EN) |
| `app/hubauth.py` | Sign-in with the hub's account (see below) |
| `app/icon.svg` | The app's icon |
| `app/hostapd`, `app/hostapd_cli` | Static hostapd 2.11 for riscv64 (not in the repository, built with `hostapd/build-hostapd.sh`) |
| `hostapd/` | Cross-compilation script and hostapd `.config` (nl80211, WPA2/WPA3-SAE, control interface; OpenSSL and libnl linked statically) |
| `control/` | Package metadata: `control`, `schema.json` (`iframe_port: 8096`, data folder, icon, which hubs it is for), `openrc`, `postinst`, `prerm`, `postrm` |
| `translations/` | The package description in other languages |

API:

| Method | Path | Description |
|---|---|---|
| GET | `/api/state` | Configuration, AP status, uplink, connected clients, last hostapd log lines |
| POST | `/api/enable` | `{"enabled": true\|false}` |
| POST | `/api/config` | Save settings (applied immediately if the AP is on) |
| GET | `/api/qr.svg` | Wi-Fi QR code |
| GET | `/api/password` | Random password suggestion |

Settings are stored in `/opt/wifi-ap/data/config.json` (mode 600). Default network: `10.42.0.1/24`, DHCP range `.10`–`.250`.

## Sign-in

The app uses the **hub's own account**: the same user (e-mail) and password as the hub's panel. The app does not store passwords; it asks the hub's backend on `127.0.0.1:8000` to check them (`POST /api/v2/session` on smhub-services 2.x, `POST /api/v1/login/access-token` on 1.x) and then keeps its own session cookie for 7 days (`app/hubauth.py`). After 5 wrong passwords from one address it waits 5 minutes.

When the hub does not ask for a sign-in (no account set in the hub's security settings), anyone on the network can open the hub's panel, so the app does not ask either, and its page shows a warning. Set an account in the hub to protect both.

## Why it runs as root

The hub shows **Runs as root** on the app's card. The app needs it because it creates the `ap0` interface (`iw`), runs hostapd and dnsmasq, adds its own iptables chains for NAT, writes `/etc/NetworkManager/conf.d/90-wifi-ap.conf` (so NetworkManager leaves `ap0` alone) and turns the hub's Wi-Fi profiles off and on again (`nmcli`). It touches nothing else and does not download or run code from elsewhere.

## Install

**From the hub** (smhub-services 2.2.2 or later): **Apps > Community**, then **wifi-ap** and **Install**. Hubs offer updates by themselves.

**By hand** (also on smhub-services 1.x): download `wifi-ap_<version>_riscv64.ipk` from the [latest release](https://github.com/gluoncompany/smhub-wifi-ap/releases/latest), copy it to the hub and, in the hub's terminal or over SSH:

```bash
sudo opkg install ./wifi-ap_<version>_riscv64.ipk
sudo rc-service smhub-services restart   # 1.x only: shows the app in the panel
```

The app is under **Apps** and in the menu, and also at `http://<hub-ip>:8096`.

## Uninstall

**Remove** on the app's page in the hub, or `sudo opkg remove wifi-ap`.

## Build

hostapd is not in the repository: it is built from its sources for riscv64 on a Debian/Ubuntu x86_64 machine (cross-compiler, about 5 minutes), which leaves `app/hostapd` and `app/hostapd_cli`:

```bash
sh hostapd/build-hostapd.sh
```

Then the packaging tool of [smhub-community-apps](https://github.com/smlight-smhub/smhub-community-apps) makes the `.ipk`:

```bash
git clone https://github.com/smlight-smhub/smhub-community-apps
python3 smhub-community-apps/tools/apps.py package . --out out
```

A push to `main` with a new `Version` in `control/control` makes the release by itself: `.github/workflows/release.yml` builds hostapd, packages the app and attaches the `.ipk` to the release.

## License

MIT, see [LICENSE](LICENSE). The bundled hostapd binary is built from the unmodified hostapd 2.11 sources (BSD license, © Jouni Malinen and contributors), statically linked with OpenSSL 3 (Apache 2.0) and libnl (LGPL 2.1).

## Notes

- This is not an official SMLIGHT app. It is listed in the hub's **Community** apps, which SMLIGHT does not check or support. Issues: [here](https://github.com/gluoncompany/smhub-wifi-ap/issues).
- Turning the AP on or off never touches Ethernet. The hub's Wi-Fi connection is disconnected while the AP is on and restored when it is turned off (or when the service stops). The AP state survives reboots: if it was on, it comes back on and the hub Wi-Fi stays disconnected.
- With **netconfig** 1.0.5 or later, the hub Wi-Fi controls are blocked in netconfig while the AP is on, so both apps never fight over the radio.
