# WiFi and Network Configuration

## DHCP Reservations

To ensure devices behind the router always get the same IP address, you can configure DHCP reservations:

```
dhcp_reserve add AA:BB:CC:DD:EE:FF 192.168.4.10 -n MyServer
                                                    ↑ optional friendly name
                                   ↑ reserved IP address
                 ↑ device MAC address
```

This is useful for servers or IoT devices that other devices need to connect to reliably.

### Blocking Clients (MAC Blacklist)

You can block specific WiFi clients by MAC address. Blocked clients are immediately deauthenticated when they try to connect to the AP. This reuses the DHCP reservation table with a special IP address of `0.0.0.0` to indicate a blocked client.

**Serial Console:**
```
dhcp_reserve block AA:BB:CC:DD:EE:FF -n "Unwanted Device"
```

**Web Interface:** On the `/mappings` page, click the **Block** button next to a connected client, then submit the form. Blocked entries show **BLOCKED** in red in the reservations table.

To unblock a client, delete its reservation:
```
dhcp_reserve del AA:BB:CC:DD:EE:FF
```

### Allowing Only Known Clients (MAC Allowlist)

Instead of blocking individual devices, you can block every device that is not known. With **Allow only known clients** switched on, only MAC addresses that have a DHCP reservation with a fixed IP can join the AP; every other client is deauthenticated on connect, just like a blocked one. Explicit **BLOCKED** entries keep blocking.

**Serial Console:**
```
dhcp_reserve add AA:BB:CC:DD:EE:FF 192.168.4.10 -n "Laptop"
set_ap_known_only on      # off to disable, no argument to show the state
```

**Web Interface:** On the `/mappings` page, tick **Allow only known clients** under *DHCP Reservations* (you are asked to confirm).

Notes:
- The setting applies to new connections immediately, no reboot needed. Clients that are already connected stay connected until they disconnect.
- Make sure your own device has a fixed-IP reservation before switching it on, otherwise you lock yourself out of the AP. To recover, use the serial console (`set_ap_known_only off`), or the web interface from the uplink side if it is reachable there. Saving the `/setup` page also switches the option off.
- The reservation table holds `AP_MAX_CONNECTIONS + 2` entries (shared by reservations and blocked entries), which limits how many devices can be allowed.

## Port Forwarding

If you want to access a device behind the esp32 NAT router: `PC -> local router -> esp32NAT -> server`

Let's say "server" is exposing a webserver on port 80 and you want to access that from your PC outside the NAT network.
For that you need to configure a port mapping (via the web interface at `/mappings` or the serial console):

```
portmap add TCP 8080 192.168.4.2 80
                                 ↑ port of the webserver
                            ↑ server's ip in esp32NAT network
                  ↑ exposed port in the local router's network
```

Assuming the esp32NAT's IP address in your `local router` is `192.168.0.57`, you can access the server by typing `192.168.0.57:8080` into your browser. Be aware that you can't forward to the routers port 80 as long as the conig webserver runs here. If you absolutly need that, either turn off the web server or recompile the sources with a different config port.

### Interface Selection (STA / VPN)

Each port mapping can be bound to either the **STA** (upstream WiFi) or **VPN** (WireGuard tunnel) interface. This controls which external IP the mapping is exposed on:

- **STA** (default): The port is forwarded on the router's upstream WiFi IP. Use this for standard port forwarding.
- **VPN**: The port is forwarded on the WireGuard tunnel IP. Use this to expose services through the VPN. VPN port mappings are only active while the VPN tunnel is connected.

Via the serial console, append `VPN` to bind a mapping to the VPN interface:
```
portmap add TCP 8080 192.168.4.2 80 VPN
```

**Tip:** When you assign a name to a DHCP reservation, you can use that name instead of the IP address when creating firewall (ACL) rules. For example, after creating a reservation with `-n MyPhone`, you can use `MyPhone` as source or destination in ACL rules.

## 5 GHz Band Selection (ESP32-C5)

The ESP32-C5 supports dual-band WiFi (2.4 GHz and 5 GHz). Since the ESP32 operates in AP+STA mode with a single radio, the AP channel always follows the STA channel — there is no independent channel selection.

When connecting to an upstream network that is available on both bands, you can configure a band preference:

| Setting | Behavior |
|---------|----------|
| `auto` | Connect to the strongest signal regardless of band (default) |
| `2.4` | Prefer 2.4 GHz — longer range, more congested |
| `5` | Prefer 5 GHz — higher throughput, shorter range |

The router performs a BSSID-aware connection: it scans for all access points with the configured SSID, filters by the preferred band, and connects to the strongest one. If no APs are found on the preferred band, it falls back to the other band automatically.

### Configuration

**Web Interface:** On the `/config` page, a "Band Preference" dropdown appears in the Station Settings section (ESP32-C5 only).

**Serial Console:**
```
set_sta_band auto       # Auto-select best signal (default)
set_sta_band 2.4        # Prefer 2.4 GHz
set_sta_band 5          # Prefer 5 GHz
set_sta_band            # Show current setting
```

Changes require a restart. The `show status` and `show config` commands display the current band and preference on ESP32-C5. The `scan` command includes a Band column showing 2.4G or 5G for each network.

## WPA2-Enterprise

The router supports connecting to WPA2-Enterprise (802.1X) networks, commonly used in corporate and university environments. This allows the ESP32 to bridge an enterprise network to a standard WPA2-PSK access point.

### Supported EAP Methods

| Value | Method | Description |
|-------|--------|-------------|
| 0 | Auto | Automatic detection (default) |
| 1 | PEAP | Protected EAP (most common in corporate networks) |
| 2 | TTLS | Tunneled TLS |
| 3 | TLS | Certificate-based TLS |

### TTLS Phase 2 Methods

| Value | Method |
|-------|--------|
| 0 | MSCHAPv2 (default) |
| 1 | MSCHAP |
| 2 | PAP |
| 3 | CHAP |

### Configuration

**Web Interface:** On the `/config` page, the Station Settings section includes fields for Enterprise username, identity, EAP method, TTLS Phase 2, and options for CA cert bundle and certificate time check.

**Serial Console:**
```
set_sta MyCorpWiFi mypassword -u john.doe -a anonymous -e 1 -p 0 -c 1 -t 1
```

| Flag | Description |
|------|-------------|
| `-u` | Enterprise username |
| `-a` | Enterprise identity (defaults to username if omitted) |
| `-e` | EAP method (0=Auto, 1=PEAP, 2=TTLS, 3=TLS) |
| `-p` | TTLS Phase 2 (0=MSCHAPv2, 1=MSCHAP, 2=PAP, 3=CHAP) |
| `-c 1` | Enable CA certificate bundle for server validation |
| `-t 1` | Skip certificate time check (useful if device has no RTC) |

All settings are persisted in NVS and applied on next connection.

## Hidden SSID

The AP can be configured to hide its SSID from network scans. When enabled, clients must know the exact SSID to connect.

### Configuration

```
set_ap_hidden on        # Hide the AP SSID
set_ap_hidden off       # Show the AP SSID (default)
set_ap_hidden           # Show current setting
```

Changes require a restart to take effect.

**Note**: Hiding the SSID provides minimal security benefit. The SSID is still transmitted in probe responses and association frames. Use strong WPA2 passwords for actual security.

## TTL Override

The router can override the TTL (Time To Live) value in the IPv4 header of packets on the STA uplink, in both directions:
- **Upstream**: packets sent to the upstream network get the configured TTL just before they leave (after the normal decrement when forwarding).
- **Downstream**: packets received from the upstream network get the configured TTL *before* they are forwarded to AP clients (like an nftables/iptables prerouting `ttl set` rule).

This can be useful to:
- Hide the presence of a NAT router from ISPs that detect multiple devices via TTL variations
- Ensure consistent TTL values for all outgoing traffic
- Bypass anti-tethering hotspots that send packets with TTL=1 to their clients, which a router would otherwise have to drop when forwarding them

### Configuration

```
set_ttl 64          # Set TTL to 64 for upstream and downstream packets
set_ttl 0           # Disable TTL override (default, no change)
set_ttl             # Show current setting
```

The setting is stored in NVS and takes effect immediately (no restart required).

**Notes**:
- Only IPv4 is affected.
- The downstream rewrite needs a value of 2 or more; with `set_ttl 1` only upstream packets are changed.
- Traffic between the ESP32 and its connected clients that does not cross the uplink is not affected.

## DHCP Hostname

By default, the ESP32 identifies itself as "espressif" when requesting an IP address from the upstream network (DHCP Option 12). You can change this to a custom hostname:

```
set_hostname myrouter      # Set hostname to "myrouter"
set_hostname ""            # Clear (reverts to default "espressif")
```

The hostname appears in your upstream router's DHCP client list. Only letters, digits, and hyphens are allowed (max 32 characters). Changes require a restart.

## Reconnect Watchdog

The reconnect watchdog automatically reboots the ESP32 if the uplink (STA or Ethernet) has been down continuously for longer than a configured timeout. This is useful in remote or unattended deployments where the router may get stuck in a reconnect loop that only a reboot can resolve.

- The watchdog counter starts only when the uplink is down and resets to zero on every successful connection.
- Setting the timeout to `0` disables the watchdog entirely (default).

### Configuration

```
set_watchdog           # Show current setting
set_watchdog 60        # Reboot after 60 s without uplink
set_watchdog 300       # Reboot after 5 minutes without uplink
set_watchdog 0         # Disable watchdog (default)
```

The setting is stored in NVS and takes effect immediately (no restart required). When triggered, a warning is logged before rebooting:

```
W (12345) ESP32 NAT router: Watchdog: no uplink for 60 s, restarting
```

## Custom DNS Server

By default, the DNS server distributed to AP clients via DHCP is automatically learned from the upstream WiFi connection. Before the first successful STA connection, `1.1.1.1` is used as a fallback.

You can override this with a custom DNS server that is always used regardless of the upstream:

**Web Interface:** On the `/config` page, set the "DNS Server" field in Access Point Settings (leave empty for automatic/upstream DNS).

**Serial Console:**
```
set_ap_dns 1.1.1.1         # Use Cloudflare DNS
set_ap_dns 8.8.8.8         # Use Google DNS
set_ap_dns ""              # Clear custom DNS (use upstream, default)
```

## WiFi Country Code

The country code sets the regulatory domain for the WiFi radio. It controls which channels are permitted and the maximum allowed TX power on each channel. Setting the correct country code for your location ensures legal compliance and can unlock additional channels (e.g. channels 12–13 in Europe).

The default is `01`, the "world-safe" regulatory domain. It permits only the channels that are universally allowed in every country (channels 1–11 at standard power), so it works everywhere without any configuration.

### Common country codes

| Code | Country / Region |
|------|-----------------|
| `01` | World-safe default (channels 1–11) |
| `US` | United States (channels 1–11) |
| `GB` | United Kingdom (channels 1–13) |
| `DE` | Germany (channels 1–13) |
| `JP` | Japan (channels 1–13 + channel 14 for 802.11b) |
| `AU` | Australia (channels 1–13) |
| `CN` | China (channels 1–13) |

For a full list of codes see [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).

### Configuration

```
set_wifi_country         # Show current country code
set_wifi_country 01      # World-safe default (channels 1–11)
set_wifi_country US      # United States
set_wifi_country DE      # Germany (channels 1–13)
```

The code is stored in NVS and applied immediately without a restart. It is also re-applied automatically on every boot. `show config` displays the active code.

The `show config` command displays the current DNS setting under AP Settings. Changes require a restart to take effect.
