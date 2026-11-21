# Web Interface

The web interface allows for the configuration of all parameters. Connect your PC or smartphone to the WiFi SSID "ESP32_NAT_Router" and point your browser to "http://192.168.4.1" (or later the configured AP IP address).

The web interface consists of seven pages:

## System Status Page (/)

The main dashboard displays:
- SSID and AP IP address (or **"AP Interface: Disabled"** when the AP is turned off)
- Number of connected AP clients
- Uplink connection status with signal strength
- STA IP address
- VPN status (when enabled)
- VPN Server status with the number of connected clients (when enabled) *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*
- Bytes sent/received
- Monitoring (PCAP capture) status
- Uptime

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Index.png">

## Getting Started Page (/setup)

A simplified setup page for first-time configuration:
- **Access Point**: Set AP SSID and password
- **Uplink (Internet)**: Set upstream WiFi SSID and password. Leaving the password field empty keeps the stored password; tick **Open network (no password)** to clear it for an open uplink

The WiFi Scan page "Connect" buttons link directly to this page with the SSID pre-filled. Click "Save & Reboot" to apply changes.

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Started.png">

## WiFi Scan Page (/scan)

Shows a WiFi network scan and allows for direct connection via the Getting Started page. On ESP32-C5, a channel column with band indicator (2.4G/5G) is displayed for each network.

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Scan.png">

## Configuration Page (/config)

Configure all advanced router settings:
- **Access Point Settings**: Configure the ESP32's access point name, password, IP address, DNS server, MAC address, security mode (WPA2/WPA3, WPA2 only, or WPA3 only), and the **Enabled** checkbox to enable or disable the AP interface (takes effect after reboot)
- **Station Settings (Uplink)**: Enter the SSID and password for the upstream WiFi network, with optional WPA2-Enterprise settings (EAP method, TTLS Phase 2, CA cert bundle, time check), MAC address customization, and band preference (auto/2.4 GHz/5 GHz on ESP32-C5)
  - An empty password field means **unchanged**: the stored password is kept. To connect to an open network, tick **Open network (no password)**, which clears the stored password on save. The box is pre-ticked when no STA password is stored, and typing a password unticks it.
  - A leftover password matters: with a stored password of 8+ characters, ESP-IDF only accepts WPA2 or stronger, so the router will not join an open network until the password is cleared.
- **Static IP Settings**: Optionally configure a static IP for the STA (upstream) interface
- **Remote Console**: Enable/disable, port, interface binding (AP/STA/VPN), and idle timeout
- **PCAP Packet Capture**: Capture mode, snaplen (max bytes per packet), and connection status
- **Antenna Switch**: Control GPIO, optional enable GPIO, and the selected antenna (on-board or external) for boards with an RF switch (e.g. GPIO 26 on the Waveshare ESP32-C5-Zero, GPIO 14 with enable GPIO 3 on the XIAO ESP32-C6). Disabled until a control GPIO is set; changes apply immediately without a reboot
- **Firmware Update (OTA)**: Over-the-air firmware updates, running partition, version, and build info
- **Device Management**: Config backup/restore, reboot, and danger zone (disable web interface)

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Config.png">

Be aware that changes to AP settings (including the AP IP address) also affect the config interface itself - after changing the AP IP address, reconnect to the ESP32 at the new IP address to continue configuration. Also all currently defined DHCP reservations and port forwards will be deleted.

### Config Backup / Restore

The Configuration page includes a **Config Backup / Restore** section under Device Management.

#### Export (Write Config)

Enter an optional passphrase in the **Passphrase** field and click **Write Config**. The browser downloads `esp32_nat_config.json`.

- **No passphrase**: the file is plain JSON — human-readable and directly importable. The following secrets are **omitted**: STA WiFi password, AP WiFi password, WireGuard private key, and WireGuard PSK. All other settings are exported in cleartext.
- **With passphrase**: the file is an encrypted JSON envelope. The configuration is protected with XChaCha20-Poly1305 using a key derived from your passphrase via PBKDF2-HMAC-SHA256 (10 000 iterations). WireGuard private key and PSK **are included** in encrypted exports for a complete backup. The file is safe to store in cloud storage or email to yourself.

> **Remember your passphrase.** It is not stored anywhere on the device. Without it the encrypted file cannot be recovered.

#### Import (Read Config)

1. If the file was exported with a passphrase, enter it in the **Passphrase** field.
2. Click **Choose file...** and select the `.json` file.
3. Click **Read Config**.

The device detects automatically whether the file is encrypted or plain. A wrong or missing passphrase is rejected before any settings are written. The device reboots automatically after a successful import.

Encrypted config files are fully portable — they can be imported onto any device running this firmware, not just the one that exported them.

### Firmware Update (OTA)

The Configuration page includes an **OTA (Over-The-Air)** firmware update section:

- **Running**: Shows the currently active OTA partition (e.g., `ota_0` or `ota_1`)
- **Version**: The firmware version (set via `PROJECT_VER` in CMakeLists.txt)
- **Built**: Build date and time

To update firmware:
1. Build the new firmware with `idf.py build`
2. Navigate to the Configuration page
3. In the "Firmware Update (OTA)" section, click "Choose .bin file..." and select the `.bin` file from the `build/` directory
4. Click "Upload Firmware"
5. A progress bar shows the upload status
6. The device reboots automatically after a successful update

The upload validates the firmware before applying:
- Checks for valid firmware header (magic byte)
- Verifies the firmware is built for the correct chip type (e.g., ESP32 vs ESP32-C3)
- Validates the image integrity after writing

If rollback support is enabled (`CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y` in sdkconfig.defaults), the new firmware must confirm itself on first boot. If it fails to start, the device automatically rolls back to the previous working firmware.

**Note:** OTA updates the application firmware only. The bootloader can only be updated via serial flash (`idf.py flash`).

## Mappings Page (/mappings)

Manage network mappings, i.e. IP addresses via DHCP and ports via port forwarding:
- **Connected Clients**: Shows all currently connected clients with MAC, IP, and optionally name. Each client has a **Reserve** button to assign a fixed IP, and a **Block** button to blacklist the client by MAC address.
- **DHCP Reservations**: Assign fixed IP addresses to specific MAC addresses (useful for servers/devices that need consistent IPs). Blocked clients show **BLOCKED** in red. Make sure you assign port numbers in the range of the DHCP pool.
- **Allow only known clients**: Switch above the reservations table. When ticked, only MACs with a fixed-IP reservation can join the AP; all others are blocked on connect. Takes effect for new connections without a reboot. See [WiFi and Network](WiFi-and-Network#allowing-only-known-clients-mac-allowlist).
- **Port Forwarding**: Create port mappings to access devices behind the NAT router (e.g., `TCP 8080 -> 192.168.4.2:80`). Each mapping can be bound to the **STA** (upstream WiFi) or **VPN** (WireGuard tunnel) interface.

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Mappings.png">

## Firewall Page (/firewall)

Configure Access Control Lists (ACLs) for packet filtering:
- **Four ACL Lists**: Control traffic in each direction (to_esp, from_esp, to_ap, from_ap)
- **Rule Management**: Add rules with protocol, source/destination IP, ports, and action (allow/deny)
- **Device Names**: Use device names from DHCP reservations instead of IP addresses for single-host rules
- **Monitoring**: Enable packet capture for specific rules with the Monitor flag
- **Statistics**: View hit counters for each rule and overall ACL statistics

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_Firewall.png">

## VPN Page (/vpn)

Configure WireGuard VPN tunnel for upstream traffic:
- **Status**: Connection state (Connected/Handshake Pending/Disconnected), tunnel IP, MSS/PMTU values
- **Import Config**: Paste a standard WireGuard `.conf` file (e.g. from ProtonVPN) and click **Import & Reboot** to auto-fill every field. See [WireGuard VPN](WireGuard-VPN#importing-a-config-file) for the field mapping and limitations.
- **Configuration**: Enable/disable, private key, public key, preshared key (optional), endpoint, port, tunnel IP, netmask, DNS, keepalive, MTU

When VPN is enabled, all NATed traffic from AP clients is routed through the WireGuard tunnel. MSS clamping (1380) and Path MTU (1440) are automatically applied. The VPN auto-reconnects when the STA interface goes down and comes back up. If a **DNS** is set, AP clients are handed that resolver while the VPN is enabled (reverting to the upstream DNS when it is disabled).

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/UI_VPN.png">

*([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))* In the ESP32 VPN Gateway firmware this button is labeled **VPN Client**, and the index page has no WiFi Scan button (the scan stays reachable from Getting Started).

## VPN Server Page (/wgserver)

> **ESP32 VPN Gateway only:** this page is part of the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware (ESP32, ESP32-S3, WT32-ETH01 and ESP32-POE-ISO builds), not of the ESP32 NAT Router.

Runs the [[WireGuard Server|WireGuard-Server]] for inbound VPN clients:
- **Status**: server state and public key
- **Settings**: enabled (on/off), listen port, MTU, tunnel IP and netmask, public host; **Save & Reboot** reboots when anything but the public host changed
- **Clients**: name, tunnel IP, state, endpoint, last handshake, traffic, preshared key; **Config** and **Delete** per client
- **Add Client**: name, optional public key, optional tunnel IP, preshared key (none / generate / enter), full or split tunnel. With a generated key pair the config is shown once, with a QR code for the WireGuard app and a download button

## Security

The web interface is visible on both interfaces (AP and STA) and allows configuration access to all parameters. Two security mechanisms are available:

### Password Protection

You can protect the `/config` and `/mappings` pages with a password. The main status page (`/`) remains accessible but will show a login form.

**Setting a Password (Web Interface):**
- On the main page (`/`), scroll to the "Set Password" section
- Enter and confirm your new password
- Click "Set Password"
- The page will reload and show a login form

**Setting a Password (Serial Console):**
```
set_router_password mypassword
```

To disable password protection, set an empty password:
```
set_router_password ""
```

When password protection is enabled:
- The main page shows system status and a login form
- After successful login, you can access `/config` and `/mappings`
- Sessions expire after 30 minutes of inactivity
- A "Logout" button appears on all pages when logged in

**Failed logins:** after a wrong password the router holds off the next check for a short time — 1 second at first, doubling every 3 consecutive failures up to 30 seconds. A login sent during that time is refused with **"Too many failed logins. Try again in N s."** without the password being checked, so a correct password has to be re-entered once the wait is over. The backoff is shared with the [[SSH remote console|Remote-Console#login-protection]] and resets after a successful login or 15 minutes without failures. Pages you are already logged into keep working.

### Disabling the Web Interface

For maximum security in open environments, you can completely disable the web interface:

**From the Web Interface:**
- Navigate to the `/config` page
- Scroll to the "Danger Zone" section at the bottom
- Click "Disable" button
- Confirm the warning dialog
- The device will reboot with the web interface disabled

**From the Serial Console:**
```
web_ui disable
```

After disabling, the web interface will be completely inaccessible. Re-enable it via the serial console with:
```
web_ui enable
```

If you made a mistake and have lost all contact with the ESP you can still use the serial console to reconfigure it. All parameter settings are stored in NVS (non volatile storage), which is *not* erased by simple re-flashing the binaries. If you want to wipe it out, use "esptool.py -p /dev/ttyUSB0 erase_flash".
