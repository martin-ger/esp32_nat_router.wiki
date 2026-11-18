# ESP32 NAT Router

This is a firmware to use the ESP32 as WiFi NAT router. It routes between the network of the AP interface and the STA or ETH interface as uplink network. It can also work as a VPN router using WireGuard as uplink.

**Use cases:**
- Simple range extender for an existing WiFi network
- An additional WiFi network with different SSID/password and restricted access for guests or IOT devices
- VPN-Router using WireGuard
- Converter from a corporate (WPA2-Enterprise) network to a regular (WPA-PSK) network for simple devices
- Classic WiFi router with Ethernet uplink
- MCP-server to control your network using agentic AI
- Debugging and monitoring of WiFi devices

## Key Features

- **NAT Routing**: Full WiFi NAT router with IP forwarding (15+ Mbps throughput)
- **WireGuard VPN**: Optional VPN tunnel for upstream traffic with automatic MSS clamping and Path MTU
- **WireGuard Server** *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*: Let up to 8 clients connect in to the AP network and the internet, with client configs and QR codes generated on the device
- **DHCP Reservations**: Assign fixed IPs to specific MAC addresses
- **Port Forwarding**: Map external ports to internal devices
- **Firewall**: Define ACL to restrict or monitor traffic
- **PCAP Capture**: Live packet capture can be streamed to Wireshark or other network tools
- **WPA2-Enterprise Support**: Connect to corporate networks (PEAP, TTLS, TLS) and convert them to WPA2-PSK
- **Ethernet Support**: Use a W32-ET01 board with LAN8720 PHY to get Ethernet uplink
- **Web Interface**: Web UI with password protection for easy configuration
- **Serial Console**: Full CLI for advanced configuration
- **Remote Console**: Network-accessible CLI via TCP (password protected, per-interface binding)
- **LED Status Indicator**: Visual feedback for connection and traffic status
- **OLED Display**: Status display on 72x40 I2C SSD1306 OLEDs (as found on some ESP32-C3 mini boards)
- **MCP Bridge (AI-Ready)**: BETA - Control the router from AI assistants (Claude, etc.) via the Model Context Protocol
- **Home-Assistant Integration**: Status of the router and its known clients available via MQTT
- **Portability**: Runs on all WiFi-enabled ESP32 types (**not ESP8266** - look here instead: [esp_wifi_repeater](https://github.com/martin-ger/esp_wifi_repeater))

The maximum number of simultaneously connected WiFi clients is 8 (5 on the ESP32c3) due to RAM limitations.

## First Boot

After first boot the ESP32 NAT Router will offer a WiFi network with an open AP and the ssid "ESP32_NAT_Router". Configuration can either be done via a web interface or via the serial console.

1. Connect to the "ESP32_NAT_Router" WiFi network
2. Open `http://192.168.4.1` in your browser
3. Configure your upstream WiFi and AP settings
4. Save and reboot

## Documentation

- [[Web Interface|Web-Interface]] — Web UI pages, security, backup/restore
- [[WiFi and Network|WiFi-and-Network]] — DHCP reservations, port forwarding, WPA2-Enterprise, TTL, DNS
- [[Firewall|Firewall]] — ACL packet filtering rules and configuration
- [[Packet Capture|Packet-Capture]] — PCAP streaming to Wireshark
- [[WireGuard VPN|WireGuard-VPN]] — VPN tunnel configuration and server setup
- [[WireGuard Server|WireGuard-Server]] — Inbound VPN server for remote clients *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*
- [[Remote Console|Remote-Console]] — Network-accessible CLI via TCP
- [[Security]] — Hardening guide: interface binding, VPN, ACL, credential handling
- [[MCP Bridge|MCP-Bridge]] — AI assistant integration via Model Context Protocol
- [[MQTT-Home-Assistant|MQTT-Home-Assistant]] — Integration via MQTT
- [[CLI Reference|CLI-Reference]] — Full command listing for the serial/remote console
- [[NVS Storage|NVS-Storage]] — Reference of all persisted configuration keys
- [[Hardware|Hardware]] — LED status, OLED display, antenna switch, factory reset
- [[WT32-ETH01]] — Ethernet uplink variant (LAN8720 PHY)
- [[Installation|Installation]] — Flashing pre-built binaries
- [[Building|Building]] — Compiling from source with ESP-IDF or PlatformIO
