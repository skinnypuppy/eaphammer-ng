# eaphammer-ng

**A modern, maintained-stack replacement for [eaphammer](https://github.com/s0md3v/eaphammer)** — WPA/WPA2/WPA-Enterprise rogue access point (evil twin) attacks, driven by Pentoo's **hostapd-mana** (v2.12).

Python 3 stdlib only: **no pip dependencies, no bundled forks** of hostapd or wpa_supplicant. If your distro ships hostapd-mana, this runs.

```
                  _
  ___  __ _ _ __ | |__   __ _ _ __ ___   ___ _ __      _ __   __ _
 / _ \/ _` | '_ \| '_ \ / _` | '_ ` _ \| '_ ` _ \ / _ \ '__|____| '_ \ / _` |
|  __/ (_| | |_) | | | | (_| | | | | | | | | | | |  __/ | |_____| | | | (_| |
 \___|\__,_| .__/|_| |_|\__,_|_| |_| |_|_| |_| |_|\___|_|       |_| |_|\__, |
           |_|                                                         |___/
        WPA-Enterprise evil twin suite - ng edition
```

## Why a rewrite

Original eaphammer ships its own hostapd fork that is increasingly hard to
build on modern toolchains. This tool instead drives **hostapd-mana** — the
MANA/WPE-patched hostapd Pentoo maintains as a package — and wraps everything
else around it:

- **EAP credential capture** (MANA WPE mode): MSCHAPv2 challenge/response,
  PAP, and GTC plaintext harvesting, parsed live and saved as asleap
  command lines and hashcat `-m 5500` hashes
- **Karma / MANA loud / known-beacons** (SSID allowlist) modes
- **EAP method negotiation presets** — including a **GTC downgrade** preset
  (`PEAP [ver=1]` + GTC-only phase 2) that pushes clients into cleartext
  token disclosure
- **Captive portal** for open networks with automatic DHCP/DNS (dnsmasq),
  credential logging, and zero-warning **HTTPS** when you feed it a real
  publicly-trusted certificate (Let's Encrypt via DNS-01 — no ports needed
  on the attack box)
- **Cert-scan**: probe the *real* network's RADIUS server, recover its
  certificate chain (via wpa_supplicant's EAP-PEER-CERT log lines or
  raw EAPOL TLS reassembly), and print the exact `certs` command to mirror
  it for your rogue AP
- **Enterprise identity harvesting** (open 802.1X "idents" mode) — collect
  EAP identities/username formats without capturing credentials
- **Client certificate extraction** from EAP-TLS captures (pcap parsing of
  fragmented EAP-TLS Certificate messages, DER output)
- **WPA-PSK rogue AP + handshake capture** on the same radio via monitor
  VIFs, auto-converted to hashcat 22000 with hcxpcapngtool
- **PMKID/handshake hunting** and **WPA3-SAE capture** (hcxdumptool), with
  hashcat 22000/22001 conversion
- **EAP password spraying** against real enterprise networks, with a
  lockout guard (configurable sleep after N failures)
- **Deauth** against real-AP clients (single radio or second radio)
- **Timed PowerShell payload generator** for portal-compromised Windows
  clients
- **Responder-style LLMNR/NBT-NS poisoning** hand-off (launches Responder on
  the AP interface) and an NTLM relay scaffold for captured hashes

## Requirements

Pentoo / Gentoo (emerge — never pip into the system python):

```
emerge net-wireless/hostapd-mana net-dns/dnsmasq dev-libs/openssl \
       net-wireless/aircrack-ng net-wireless/hcxdumptool \
       net-wireless/hcxtools app-crypt/hashcat
```

`asleap` for the crack subcommand and `responder` for poisoning are
optional; the tool tells you what's missing per subcommand. Everything else
is Python 3.8+ stdlib.

Debian/Kali-style distros need a MANA-patched hostapd (Kali's
`hostapd-wpe` works with a small path tweak).

## Usage

Each subcommand is self-documenting (`-h`). The two you'll use most:

```bash
# 1. certificates for the rogue AP (mirror a real org after cert-scan)
eaphammer-ng certs --cn auth.corp.local --org Corp

# 2. see what the real network's RADIUS cert looks like, then mirror it
eaphammer-ng cert-scan -i wlan0 -e CorpWifi
eaphammer-ng certs --cn 'CN=from scan' --force

# 3. run the evil twin, capture Enterprise creds
sudo eaphammer-ng run -i wlan1 -e CorpWifi --negotiate balanced

#    ...or go loud / karma / known-beacons
sudo eaphammer-ng run -i wlan1 --karma
sudo eaphammer-ng run -i wlan1 --known-ssids CorpWifi Corp-Guest

#    GTC downgrade to catch cleartext tokens (RSA SecurID-style clients)
sudo eaphammer-ng run -i wlan1 -e CorpWifi --negotiate gtc_downgrade

# 4. open network + captive portal (add --portal-domain + cert for HTTPS)
sudo eaphammer-ng run -i wlan1 -e FreeWiFi --auth open --portal

# 5. crack what you captured
eaphammer-ng crack --loot loot/creds-*.txt --wordlist rockyou.txt
```

There is also a curses TUI with per-screen remembered settings and a
command preview before launch:

```bash
eaphammer-ng-tui
```

## Subcommands

| Subcommand | What it does |
|---|---|
| `certs` | generate the CA/server certs used by the rogue AP |
| `cert-scan` | probe the real AP and dump its RADIUS certificate chain |
| `run` | main attack: rogue AP (EAP / open+portal / PSK) + credential capture; `--dhcp` keeps PSK/EAP victims attached |
| `idents` | harvest EAP identities (usernames) without creds capture |
| `pmkid` | PMKID/handshake capture on PSK networks via hcxdumptool |
| `sae-capture` | WPA3-SAE handshake capture (hcxdumptool) |
| `dragonblood` | hashcat -m 22001 offline attack on captured SAE handshakes |
| `eap-spray` | password spray against a live WPA-EAP network (lockout guard) |
| `deauth` | kick clients off the real AP (same or second radio) |
| `client-cert-scan` | pull client certificates out of EAP-TLS pcaps |
| `portal-cert` | import/generate the HTTPS portal certificate |
| `payload` | timed PowerShell payload generator for portal victims |
| `ntlm-relay` | scaffold for relaying captured NetNTLM hashes |
| `crack` | asleap attacks against captured MSCHAPv2 material |
| `scan` | airodump-ng scan with EAP/open/WPA filters (feeds the TUI) |

Captured material lands in `loot/`, raw logs in `logs/`, generated configs
in `run/` — all three are gitignored, as are `certs/` and any keys.

## Capture notes (what hcxpcapngtool needs)

`--capture` records EAPOL **plus our AP's beacons and probe responses** -
hcxpcapngtool refuses to write a hash unless it sees a beacon mapping the
BSSID to an ESSID, so an EAPOL-only capture yields nothing. The capture is
packet-buffered (`tcpdump -U`) so the file is usable even after a hard kill.

## Verified

Live end-to-end test on Gentoo/Pentoo against a real victim device
(Android phone) over the air, radios: MediaTek mt7925u (AP + monitor VIF
simultaneously) and a second USB card for scanning:

- rogue AP boots in all three auth modes; MANA WPE engaged for
  `--auth wpa-eap --negotiate gtc_downgrade` (PEAP v1 + GTC preset)
- open + captive portal: phone associated, obtained a DHCP lease, the
  portal rendered and **submitted credentials were captured to loot**
  (username, password, UA, IP)
- WPA2-PSK rogue AP: the phone's 4-way handshake was captured by a
  **monitor VIF running on the same radio as the AP**, converted with
  hcxpcapngtool to hashcat `-m 22000` (ESSID embedded), and hashcat
  recovered the known-good passphrase from a wordlist with decoys
- OTA verification: the AP's beacons were confirmed from the second
  radio at -15 dBm using `eaphammer-ng scan` itself
- cleanup: monitor VIFs, dnsmasq, portal server and interface state are
  restored on every exit path (SIGINT/SIGTERM verified)
- warning added after live testing: NetworkManager managing the attack
  interface tears the AP down mid-attack (`run` detects and warns);
  set `nmcli dev set <iface> managed no`

## Legal

Rogue AP, credential capture, and spraying tools are dual-use. Use only on
networks and equipment you own or have **written authorization** to test.

## Credits

- Original eaphammer concept and workflow: s0md3v
- MANA/WPE hostile AP technique: SensePost (mana), Brad Antoniewicz (WPE)
- Built for Pentoo's hostapd-mana package. eaphammer-ng itself: GPL-3.0.
