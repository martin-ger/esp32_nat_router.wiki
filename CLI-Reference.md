# CLI Reference

Connect via serial console (Putty or GtkTerm) at **115200 bps**. Changes are stored persistently in NVS and take effect after restart unless noted otherwise.

Use `help [<command>]` to get built-in help for any command.

---

## System & Diagnostics

```
help  [<string>] [-v <0|1>]
  Print the summary of all registered commands if no arguments are given,
  otherwise print summary of given command.
      <string>  Name of command
  -v, --verbose=<0|1>  If specified, list console commands with given verbose level

version
  Get version of chip and SDK

restart
  Software reset of the chip

factory_reset
  Erase all settings (NVS namespace 'esp32_nat') and restart

heap
  Get current and size of free heap memory and the minimum that was available
  during program execution

tasks
  Get information about running tasks

ping  <host> [-c <n>] [-i <ms>] [-W <ms>] [-s <bytes>]
  Send ICMP echo requests to a network host
        <host>  Host address or IP to ping
  -c, --count=<n>  Number of pings (default 5)
  -i, --interval=<ms>  Interval in ms (default 1000)
  -W, --timeout=<ms>  Timeout in ms (default 1000)
  -s, --size=<bytes>  Payload size (default 64)

deep_sleep  [-t <t>] [--io=<n>] [--io_level=<0|1>]
  Enter deep sleep mode. Two wakeup modes are supported: timer and GPIO. If no
  wakeup option is specified, will sleep indefinitely.
  -t, --time=<t>  Wake up time, ms
      --io=<n>  If specified, wakeup using GPIO with given number
  --io_level=<0|1>  GPIO level to trigger wakeup

light_sleep  [-t <t>] [--io=<n>]... [--io_level=<0|1>]...
  Enter light sleep mode. Two wakeup modes are supported: timer and GPIO.
  Multiple GPIO pins can be specified using pairs of 'io' and 'io_level'
  arguments. Will also wake up on UART input.
  -t, --time=<t>  Wake up time, ms
      --io=<n>  If specified, wakeup using GPIO with given number
  --io_level=<0|1>  GPIO level to trigger wakeup
```

---

## Status & Monitoring

```
show  [status|config|mappings|acl|vpn|routes|ota]
  Show router status, config, mappings, ACL rules, VPN, routes or OTA info
  [status|config|mappings|acl|vpn|routes|ota]  Type of information
  status includes: uptime, uplink connection, IPs, byte counts, AP interface state, connected clients
  routes lists every network interface (address/prefix, gateway, up/link state) and marks the default route

bytes  [[reset]]
  Show or reset STA interface byte counts
       [reset]  reset byte counts or show current counts

client_stats  [enable|disable]
  Enable or disable per-client traffic statistics (TX/RX per connected AP client).
  Disabled by default to reduce CPU overhead on the packet hot path.
  When enabled, per-client stats appear in `show status` and on the Mappings web page.
  Setting is persisted in NVS and survives reboot.
```

Example `show routes` output with the VPN up in route-all mode:

```
Iface  Address             Gateway          State
-----  ------------------  ---------------  ---------------------
wg3    10.2.0.2/32         -                up  * default
ap2    192.168.4.1/24      192.168.4.1      up
st1    192.168.178.57/24   192.168.178.1    up
lo0    127.0.0.1/8         127.0.0.1        up
```

lwIP has no routing table: a packet leaves through the interface whose subnet contains the destination, and everything else uses the interface marked `* default`. `wg` is the WireGuard tunnel, `st` the STA uplink, `ap` the access point and `lo` loopback.

---

## WiFi — STA (Upstream / Uplink)

```
scan
  Scan for available WiFi networks
  On ESP32-C5, shows an additional Band column (2.4G/5G) for each network.

set_sta  <ssid> <passwd> [-u <ent_username>] [-a <ent_identity>] [-e <0-3>] [-p <0-3>] [-c <0|1>] [-t <0|1>]
  Set SSID and password of the STA interface
        <ssid>  SSID
      <passwd>  Password
  -u, --username=<ent_username>  Enterprise username
  -a, --identity=<ent_identity>  Enterprise identity
  -e, --eap=<0-3>  EAP method (0=Auto, 1=PEAP, 2=TTLS, 3=TLS)
  -p, --phase2=<0-3>  TTLS phase2 (0=MSCHAPv2, 1=MSCHAP, 2=PAP, 3=CHAP)
  -c, --cert-bundle=<0|1>  Use CA cert bundle for server validation
  -t, --no-time-check=<0|1>  Skip certificate time check

  Use an empty password for an open uplink network: set_sta MyOpenWiFi ""

set_sta_static  <ip> <subnet> <gw>
  Set Static IP for the STA interface
          <ip>  IP
      <subnet>  Subnet Mask
          <gw>  Gateway Address

set_sta_static dhcp
  Clear static IP settings and revert to DHCP (requires restart)

set_sta_mac  <octet> <octet> <octet> <octet> <octet> <octet>
  Set MAC address of the STA interface
       <octet>  First through sixth octet

set_sta_band  [auto|2.4|5]
  Set STA band preference (ESP32-C5 only)
  auto   Connect to strongest signal regardless of band (default)
  2.4    Prefer 2.4 GHz networks
  5      Prefer 5 GHz networks
  Without arguments, shows current setting. Requires restart.
  The router scans for the configured SSID and selects the best BSSID
  on the preferred band, falling back to the other band if unavailable.
```

---

## WiFi — AP (Hotspot)

```
set_ap  <ssid> <passwd>
  Set SSID and password of the SoftAP
        <ssid>  SSID of AP
      <passwd>  Password of AP

set_ap_ip  <ip>
  Set IP for the AP interface
          <ip>  IP

set_ap_dns  <dns>
  Set DNS server for AP clients (empty to use upstream)
         <dns>  DNS server IP (empty string to clear)

set_ap_nat  [on|off]
  Enable or disable NAT on the AP interface (default: on, requires restart)
  on   Enable NAT (default) — AP clients share the uplink IP via masquerading
  off  Disable NAT (routed mode) — requires static routes on the upstream router
  Without arguments, shows current setting.

set_ap_hidden
  Hide or show the AP SSID (on/off, requires restart)

set_ap_known_only
  Allow only clients with a fixed-IP DHCP reservation to join the AP (on/off)

set_ap_auth  [wpa2|wpa3|wpa2wpa3]
  Set AP authentication mode (requires restart)
  Without arguments, shows the current mode.
  wpa2wpa3 = WPA2/WPA3 transitional (default), wpa2 = WPA2 only, wpa3 = WPA3 only

set_ap_channel  [<0-13>]
  Set AP WiFi channel. Only available in Ethernet-uplink builds.
  0 = auto (default), 1-13 = fixed channel. Requires restart.
  Without arguments, shows current setting.

set_ap_mac  <octet> <octet> <octet> <octet> <octet> <octet>
  Set MAC address of the AP interface
       <octet>  First through sixth octet

ap   <enable|disable>
  Enable or disable the AP interface immediately (no reboot required)
  ap          - Show current AP status
  ap enable   - Enable the AP interface and persist the setting
  ap disable  - Disable the AP interface and persist the setting
```

---

## DHCP & Port Mapping

```
dhcp_reserve  [add|del|block] <mac> [<ip>] [-- <name>]
  Add/delete DHCP reservation or block a client by MAC
  [add|del|block]  add, delete, or block
         <mac>  MAC address (AA:BB:CC:DD:EE:FF)
          <ip>  IP address (required for add, use 0.0.0.0 to block)
  --, -n, ----name=<name>  optional device name

portmap  [add|del] [TCP|UDP] <ext_portno> <int_ip> <int_portno> [STA|VPN]
  Add or delete a portmapping to the router
     [add|del]  add or delete portmapping
     [TCP|UDP]  TCP or UDP port
  <ext_portno>  external port number
      <int_ip>  internal IP or device name
  <int_portno>  internal port number
     [STA|VPN]  interface to bind to (default: STA)
```

---

## Firewall (ACL)

```
acl   <list> <proto> <src> [<s_port>] <dst> [<d_port>] <action>
  Manage firewall ACL rules
  acl <list> <proto> <src> [<s_port>] <dst> [<d_port>] <action>  - Add rule
  acl <list> del <index>       - Delete rule at index
  acl <list> clear             - Clear all rules from list
  acl <list> clear_stats       - Clear statistics for list
  Lists: to_esp, from_esp, to_ap, from_ap
  Protocols: IP, TCP, UDP, ICMP
  Actions: allow, deny, allow_monitor, deny_monitor
```

See [Firewall](Firewall) for detailed usage and examples.

---

## VPN (WireGuard)

```
set_vpn  <private_key> <public_key> <endpoint> <address> [-k <psk>] [-m <mask>] [-d <dns>] [-p <port>] [-a <keepalive>] [-M <mtu>] [-e <0|1>] [-K <0|1>] [-R <0|1>] [-L <0|1>]
  Configure WireGuard VPN tunnel
  <private_key>  WireGuard private key (base64)
  <public_key>   Peer public key (base64)
  <endpoint>     Peer endpoint host/IP
  <address>      Tunnel IP address (e.g. 10.0.0.2)
  -k, --psk      Preshared key (optional; -k "" removes it)
  -m, --mask     Tunnel netmask (default: 255.255.255.0)
  -d, --dns      DNS server for AP clients while VPN is up (optional)
  -p, --port     Peer UDP port (default: 51820)
  -a, --keepalive Persistent keepalive seconds (0 = disabled)
  -M, --mtu      Tunnel MTU 1280-1420 (default: 1420; lower for CGNAT/PPPoE/LTE)
  -e, --enable   Enable VPN (0 or 1)
  -K, --killswitch Block AP client internet when VPN down (default: 1)
  -R, --route-all  Route all traffic through VPN (1) or only VPN subnet (0, split tunnel)
  -L, --lan-gw   LAN gateway: VPN peer reaches the uplink LAN via NAT (default: 0)
```

`-L` *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*: the LAN gateway option exists only in the ESP32 VPN Gateway firmware.

To import a provider `.conf` file (e.g. ProtonVPN), use the **Import Config** box on the `/vpn` web page.

See [WireGuard VPN](WireGuard-VPN) for setup instructions.

---

## WireGuard Server *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*

> **ESP32 VPN Gateway only:** the `wg_server` command is part of the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware (ESP32, ESP32-S3, WT32-ETH01 and ESP32-POE-ISO builds), not of the ESP32 NAT Router.

```
wg_server status                      - Show settings and peers
wg_server enable|disable              - Turn the server on/off (restart to apply)
wg_server port <port>                 - UDP listen port (restart to apply)
wg_server mtu <1280-1420>             - Tunnel MTU, MSS clamp = MTU-40 (restart;
                                        re-export client configs)
wg_server subnet <ip> [netmask]       - Server tunnel address (restart to apply)
wg_server host <name|ip>              - Public address written into client configs
wg_server host -                      - Clear it (configs use the uplink address)
wg_server genkey                      - New server key (restart; re-export all clients)
wg_server peer add <name> [-k <pubkey>] [-i <ip>] [-s] [-p | -P <psk>]
                                      - Add a client; without -k a key pair is
                                        generated and the config printed once.
                                        -s: split tunnel config instead of full
                                        -p: generate a preshared key
                                        -P: use this preshared key (base64)
wg_server peer del <name>             - Remove a client
wg_server peer conf <name> [-s]       - Print the config without the private key
```

See [WireGuard Server](WireGuard-Server) for setup instructions.

---

## Packet Capture

```
pcap  <action> [<mode>] [<bytes>]
  Control PCAP packet capture (TCP port 19000)
      <action>  mode|status|snaplen|start|stop
        <mode>  off|acl|promisc
       <bytes>  snaplen value (64-1600)
```

See [Packet Capture](Packet-Capture) for Wireshark integration details.

---

## Web Interface

```
web_ui   <enable|disable|port>
  Manage the web interface
  web_ui              - Show current status
  web_ui enable       - Enable web interface (after reboot)
  web_ui disable      - Disable web interface (after reboot)
  web_ui port <port>  - Set web server port (default 80, after reboot)

set_router_password
  Set router password for web and remote console (empty string to disable)
```

---

## Remote Access

```
remote_console   <action> [<args>]
  Manage remote console (network CLI access over SSH)
  remote_console status               - Show status and connection info
  remote_console enable               - Enable remote console (SSH)
  remote_console disable              - Disable remote console
  remote_console port <port>          - Set SSH port (default: 22)
  remote_console bind <ap,sta,vpn>    - Set interface binding
  remote_console timeout <seconds>    - Set idle timeout (0=none)
  remote_console kick                 - Disconnect current session
```

See [Remote Console](Remote-Console) for details.

---

## Logging

```
log_level  [<level>] [-t <tag>]
  Get/set logging level. Without arguments shows usage. Use -t to set level for a specific tag.
       <level>  Log level: none/error/warn/info/debug/verbose (or 0-5)
  -t, --tag=<tag>  Set level for specific tag only

syslog   <action> [<args>]
  Manage remote syslog forwarding
  syslog status                    - Show syslog configuration
  syslog enable <server> [<port>]  - Enable syslog (default port 514)
  syslog disable                   - Disable syslog forwarding
```

See [Syslog](Syslog) for details.

---

## MQTT / Home Assistant

```
mqtt  <action> [<arg1>] [<arg2>]
  Manage the MQTT Home Assistant integration
  mqtt status                      - Show connection state, broker, user and interval
  mqtt enable                      - Enable and start publishing (set the broker first)
  mqtt disable                     - Stop publishing and disconnect
  mqtt broker <uri>                - Set broker URI (e.g. mqtt://192.168.1.100:1883)
  mqtt user <username> <password>  - Set broker credentials
  mqtt interval <seconds>          - Set publish interval (5-3600, default 30), effective immediately
  mqtt rediscover                  - Re-publish the Home Assistant discovery configs

  After changing the broker or credentials while MQTT is running, use
  `mqtt disable` and `mqtt enable` to apply them.
  %xx hex encoding is not decoded here; put values with spaces in quotes.
```

See [MQTT Home Assistant](MQTT-Home-Assistant) for details.

---

## Network Settings

```
set_hostname  <name>
  Set DHCP client hostname for upstream network (empty to use default)
        <name>  Hostname (letters, digits, hyphens; max 32 chars)

set_ttl
  Set TTL override for IPv4 packets to/from upstream (0 = disabled)

set_watchdog  [seconds]
  Set reconnect watchdog timeout (0 = disabled, default)
        [seconds]  0-65535; reboot after this many continuous seconds without uplink
  Without arguments, shows current setting. Takes effect immediately.

set_tx_power  <dBm>
  Set WiFi TX power in dBm (2-20, 0 = max/default)
        <dBm>  TX power: 2, 5, 7, 8, 11, 13, 14, 15, 16, 18, 20 (0 = max/default)
  Without arguments, shows current and saved TX power.
  Non-zero values are applied immediately and saved for reboot.
  Setting 0 reverts to max power on next restart.

set_wifi_country  <CC>
  Set WiFi regulatory country code (2-char ISO 3166, e.g. US, DE, GB; or 01 for world-safe)
        <CC>  Two-character country code (case-insensitive). Default: 01 (world-safe, channels 1-11)
  Without arguments, shows current country code.
  Applied immediately and saved for reboot.

set_tz   <TZ string>
  Set timezone (POSIX TZ string)
  set_tz                   - Show current timezone
  set_tz <TZ string>       - Set timezone
  set_tz clear             - Clear timezone (revert to UTC)
```

---

## Hardware & LED

```
set_led_gpio
  Set GPIO for status LED (use 'none' to disable)

set_led_lowactive
  Set LED to low-active (inverted) mode for active-low LEDs

set_led_strip  <gpio_number|none>
  Set GPIO for addressable LED strip (WS2812/SK6812)
  <gpio_number>  GPIO pin for WS2812 data line (0-48)
  none           Disable addressable LED strip (default)
  Without arguments, shows current setting. Requires restart.

set_oled  <enable|disable>
  Enable or disable OLED display (ESP32-C3 and ESP32-S3 only)
  set_oled              - Show current status
  set_oled enable       - Enable OLED display (after reboot)
  set_oled disable      - Disable OLED display (after reboot)

set_oled_gpio  <sda> <scl>
  Set I2C GPIO pins for OLED display (ESP32-C3 and ESP32-S3 only, requires restart)
       <sda>  SDA GPIO number (0-48)
       <scl>  SCL GPIO number (0-48)
  Without arguments, shows current pin assignment.

set_antenna  [<gpio>] <0|1> [<enable_gpio>]
  Antenna (RF) switch for boards with an on-board and an external antenna
  <gpio>         GPIO that drives the RF switch (control pin)
  <0|1>          0 = on-board antenna, 1 = external antenna
  <enable_gpio>  Optional second pin, held low while the switch is in use
                 ("none" or omitted = the board has no enable pin)
  set_antenna                - Show the current configuration
  set_antenna 1              - Select the external antenna on the configured pin
  set_antenna 26 1           - Waveshare ESP32-C5-Zero: GPIO26 high = external
  set_antenna 14 1 3         - XIAO ESP32-C6: GPIO14 selects, GPIO3 enables
  set_antenna off            - Disable switching and release the pins
  Disabled by default, so no pin is driven until a control GPIO is set.
  Applied immediately, saved to NVS and re-applied on every boot.
  Also configurable on the web UI under Configuration -> Antenna Switch.

set_rf_switch_XIAO  <0|1>
  XIAO ESP32-C6 only: switch between built-in ceramic antenna (0) and external antenna (1)
  Uses GPIO3 (RF switch enable) and GPIO14 (antenna select). Default: 0 (built-in).
  Shorthand for "set_antenna 14 <0|1> 3"; the setting is saved to NVS and
  applied on every boot.
```

---

## Timezone Reference

The `set_tz` command uses POSIX TZ strings in the format `STDoffsetDST,start,end`:

| Example | Region |
|---------|--------|
| `CET-1CEST,M3.5.0/2,M10.5.0/3` | Central Europe (Berlin, Paris) |
| `EET-2EEST,M3.5.0/3,M10.5.0/4` | Eastern Europe (Helsinki, Athens) |
| `GMT0BST,M3.5.0/1,M10.5.0` | UK |
| `EST5EDT,M3.2.0,M11.1.0` | US Eastern |
| `CST6CDT,M3.2.0,M11.1.0` | US Central |
| `MST7MDT,M3.2.0,M11.1.0` | US Mountain |
| `PST8PDT,M3.2.0,M11.1.0` | US Pacific |
| `JST-9` | Japan (no DST) |
| `AEST-10AEDT,M10.1.0,M4.1.0/3` | Australia Eastern |
| `UTC` | UTC |

Note: The offset sign is inverted from what you might expect. UTC+1 (Central Europe) is written as `-1` because POSIX defines it as hours *west* of UTC.

The timezone is persisted in NVS and restored on boot. It affects syslog timestamps and any other time display.

---

## Special Characters

If you want to enter non-ASCII or special characters (incl. spaces) you can use HTTP-style hex encoding. For example, `My%20AccessPoint` results in the string `My AccessPoint`.

---

## Console Output: UART vs USB Serial/JTAG

All newer ESP32 boards have a built-in [USB Serial/JTAG Controller](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-guides/usb-serial-jtag-console.html).
If the USB port is connected directly to the USB Serial/JTAG Controller, you won't be able to use the console over UART.

You can change the console output to USB_SERIAL_JTAG:

**Menuconfig:**
`Component config` → `ESP System Settings` → `Channel for console output` → `USB Serial/JTAG Controller`

**Changing sdkconfig directly:**
```
CONFIG_ESP_CONSOLE_UART_DEFAULT=n
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
```

[Board comparison list](https://docs.espressif.com/projects/esp-idf/en/v5.0.4/esp32/hw-reference/chip-series-comparison.html)
