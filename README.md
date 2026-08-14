# 🔒 LAN-TLS — Universal 10-Year Local SSL/TLS Certificate & Trust Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: Linux | Windows | macOS | Android | iOS](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Android%20%7C%20iOS-blue.svg)]()
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(OpenSSL%20only)-green.svg)]()

> **The zero-friction HTTPS solution for Homelabs, Home Assistant, Proxmox, Self-Hosters, and Local Web Developers.**
> Generate a single, permanent 10-year Root CA + Server Certificate pre-populated with **all 1–254 IP addresses across all common home LAN subnets** (`192.168.1.x`, `192.168.0.x`, `192.168.29.x`, `10.0.0.x`, etc.) + Android-compatible PKCS#12 bundles.

---

## ⚡ The Problem LAN-TLS Solves

When you self-host services on your local network (Home Assistant, Proxmox, TrueNAS, Nginx, Pi-hole, local Node.js / Python apps, SIP/VoIP servers):

1. **"Your connection is not private"**: Browsers constantly block local HTTPS URLs.
2. **DHCP Breaks Certificates**: If your router reassigns your server's IP address (e.g. from `.4` to `.15`), traditional certs break and must be regenerated.
3. **Android PKCS#12 Bug**: Modern Android versions (11/12/13/14) reject plain `.crt` files and demand legacy 3DES PKCS#12 (`.p12`) bundles.
4. **Heavyweight Alternatives**: Tools like `step-ca` require running background daemons, and `mkcert` requires manual IP typing on every change.

**LAN-TLS bakes all 1–254 IPs into the Subject Alternative Names (SAN) upfront. Install once on your phone/PC, and all local HTTPS services work for 10 years without warnings.**

---

## 🚀 Quick Start

### 1. Generate Certificates (Zero Python / Go needed)

* **🐧 Linux / macOS**:
  ```bash
  git clone https://github.com/sidhantjohnaind/lan-tls.git
  cd lan-tls
  chmod +x *.sh
  ./generate_certs.sh
  ```
* **🪟 Windows**:
  Double-click **`generate_certs.bat`**.

---

## 📂 Output Files (`certs/` directory)

| File | Type | Purpose |
|---|---|---|
| **`LocalLAN_RootCA.pem` / `.crt`** | X.509 v3 Public Certificate | Drop into **Nginx / Caddy / Apache / Node.js** as `ssl_certificate`. Also install as Root CA on client devices. |
| **`LocalLAN_RootCA.key`** | 2048-bit RSA Private Key | Drop into your web server / service as `ssl_certificate_key`. |
| **`LocalLAN_RootCA.p12` / `.pfx`** | Universal Android PKCS#12 Bundle | Install on Android phones/tablets (Password: **`1234`**, friendly name pre-set). |

---

## 🛡️ 1-Click Trust Installers

Install the Root CA once on your client devices to get permanent **🔒 Green Padlock / Secure** status:

* **🐧 Linux (Debian, Ubuntu, Arch, Fedora, openSUSE, Alpine + Chrome/Firefox NSS DB)**:
  ```bash
  sudo ./install_ca.sh
  ```
* **🪟 Windows (All versions)**:
  Double-click **`install_ca.bat`** (auto-requests Administrator privileges and adds the cert to *Trusted Root Certification Authorities*).
* **📱 Android**:
  Transfer `LocalLAN_RootCA.p12` -> Settings -> **Security** -> **Install from storage** -> **CA certificate** -> Enter password `1234`.
* **🍏 iOS / iPhone**:
  AirDrop / Download `LocalLAN_RootCA.pem` -> Settings -> **Profile Downloaded** -> Install -> **General** -> **About** -> **Certificate Trust Settings** -> Enable **Full Trust**.

---

## 🌐 Web Server Examples

### Nginx
```nginx
server {
    listen 443 ssl;
    server_name 192.168.1.50 localhost;

    ssl_certificate     /path/to/certs/LocalLAN_RootCA.pem;
    ssl_certificate_key /path/to/certs/LocalLAN_RootCA.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

### Caddy
```caddyfile
https://192.168.1.50 {
    tls /path/to/certs/LocalLAN_RootCA.pem /path/to/certs/LocalLAN_RootCA.key
    reverse_proxy localhost:8080
}
```

### Node.js (Express)
```javascript
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('certs/LocalLAN_RootCA.key'),
  cert: fs.readFileSync('certs/LocalLAN_RootCA.pem')
};

https.createServer(options, app).listen(443);
```

---

## 🔄 Multi-Boot / Multi-OS Synchronization

If you dual-boot between Linux and Windows or need to move credentials to another machine:
* **Linux**: `./sync_lan_certs.sh` (includes direct disk sync and 1-click ZIP export/import).
* **Windows**: Double-click `sync_lan_certs.bat`.

---

## 🧹 Clean Uninstaller

* **Linux**: `sudo ./uninstall_ca.sh`
* **Windows**: Double-click `uninstall_ca.bat`

---

## 📄 License

MIT License — see [LICENSE](LICENSE)

---

## 🔐 Security & Privacy Architecture (How Encryption Works)

A common question is: *“If all my local devices trust the same Root CA certificate, can one device spy on another?”*

**Answer: No! Every connection uses an independent, unique encryption key.**

```
📱 Phone A (Client)   ──[ Unique Session Key #1 (AES-256-GCM) ]──►  💻 Server
💻 Laptop B (Client)  ──[ Unique Session Key #2 (AES-256-GCM) ]──►  💻 Server
📺 Smart TV (Client)  ──[ Unique Session Key #3 (AES-256-GCM) ]──►  💻 Server
```

1. **Certificate = ID Card (Authentication Only)**:
   * The Root CA / Server Certificate is only used to verify the server's identity during the initial TLS handshake. It is **never** used to encrypt the actual data stream.
2. **Ephemeral Key Exchange (ECDHE)**:
   * During every connection handshake, the client and server negotiate a **temporary, unique symmetric session key** (e.g. `AES-256-GCM` or `ChaCha20-Poly1305`).
3. **Perfect Forward Secrecy (PFS)**:
   * Even if someone captures all raw Wi-Fi packets, they cannot decrypt any traffic. Session keys exist only in volatile RAM for the duration of that specific connection and are destroyed immediately upon disconnect.

