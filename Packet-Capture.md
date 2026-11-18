# Packet Capture (PCAP)

The router includes a built-in packet capture feature that streams traffic to Wireshark or other network tools in real-time via TCP.

## Capture Modes

The capture system supports three modes:

| Mode | Description | STA Traffic | AP Traffic | VPN Server Tunnel |
|------|-------------|-------------|------------|-------------------|
| **off** | Capture disabled | ❌ | ❌ | ❌ |
| **acl** | ACL Monitor mode - only capture packets matching ACL rules with `+M` flag | ✅ (if flagged) | ✅ (if flagged) | ✅ (if flagged) |
| **promisc** | Promiscuous mode - capture all AP client traffic | ❌ | ✅ All | ✅ All |

The *VPN Server Tunnel* column applies only to the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware with the [[WireGuard Server|WireGuard-Server]].

**Key behavior:**
- Packets are only buffered when a Wireshark client is connected (saves resources)
- In **ACL monitor mode** (`pcap mode acl`): Only packets matching rules with `+M` (monitor) flag are captured, from any interface
- In **promiscuous mode** (`pcap mode promisc`): All AP traffic is captured; STA traffic is only captured if it matches an ACL `+M` rule

The STA interface is intentionally excluded from promiscuous capture to avoid a feedback loop - the PCAP stream itself is sent over the STA interface to Wireshark.

### WireGuard server tunnel

> **ESP32 VPN Gateway only:** capturing the server tunnel is part of the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware (ESP32, ESP32-S3, WT32-ETH01 and ESP32-POE-ISO builds), not of the ESP32 NAT Router.

Traffic of [[WireGuard Server|WireGuard-Server]] clients is recorded on the tunnel interface, **decrypted**, with the client's own tunnel address (10.8.0.x). This covers all of its destinations: AP clients, the uplink network and the internet. On the uplink the same packets appear only after address translation, with the router's address as source.

The tunnel carries bare IP packets, so the router puts a synthetic Ethernet header in front of each captured one. Its MAC addresses show the direction:

| MAC | Meaning |
|-----|---------|
| `02:77:67:00:00:01` | the router's end of the tunnel |
| `02:77:67:00:00:02` | the VPN client side |

So `eth.src == 02:77:67:00:00:02` in Wireshark shows what the VPN clients send. In ACL monitor mode, use `allow_monitor` / `deny_monitor` rules on `to_wg` (VPN clients → router) and `from_wg` (router → VPN clients), e.g. `acl to_wg IP 10.8.0.2 any allow_monitor` for everything one client sends.

Traffic between a VPN client and an AP client is seen twice in promiscuous mode, once on the tunnel and once on the AP.

The encrypted WireGuard packets themselves (UDP 51820 on the uplink) can still be captured with a monitor rule on `to_esp` / `from_esp`, e.g. to see whether handshakes arrive.

### WireGuard VPN client tunnel

The tunnel of the [[WireGuard VPN client|WireGuard-VPN]] is not captured itself. What AP clients send through it is visible on the AP side instead: decrypted and with the AP client's own address (promiscuous mode, or monitor rules on `to_ap` / `from_ap`). Not visible are traffic that ends at the router itself through the tunnel (e.g. web UI or remote console over the VPN) and the packets inside the tunnel after address translation. The encrypted tunnel packets on the uplink can be captured with a monitor rule on `to_esp` / `from_esp` for the VPN endpoint's port.

## Connecting Wireshark

### Method 1: Pipe via netcat

```bash
nc <ESP32's IP address> 19000 | wireshark -k -i -
```

### Method 2: Direct pipe in Wireshark

- Go to Capture > Options > Manage Interfaces > Pipes
- Add new pipe: `TCP@<ESP32's IP address>:19000`

### Using zeek for analysis

```bash
mkdir zeek_logs && chmod 777 zeek_logs
nc <ESP32's IP address> 19000 | docker run --rm -i -v $(pwd)/zeek_logs:/logs -w /logs zeek/zeek:latest zeek -r -
```

## Use Cases for Monitor Rules

```
# Capture all DNS queries going to the Internet (for debugging)
acl from_esp UDP any * any 53 allow_monitor

# Capture specific client's traffic without blocking (by IP)
acl to_ap IP 192.168.4.100 any allow_monitor

# Capture specific client's traffic using device name
acl to_ap IP MyPhone any allow_monitor
```

## Web Interface

On the **Configuration page** (`/config`), the PCAP Packet Capture section allows you to:
- Select capture mode (Off / ACL Monitor / Promiscuous)
- View client connection status
- See captured/dropped packet counts
- Set the snaplen value (64-1600 bytes)

The **System Status page** (`/`) shows the current capture mode and statistics.

## Console Commands

```
pcap mode            # Show current capture mode
pcap mode off        # Disable capture
pcap mode acl        # ACL monitor mode (only +M flagged packets)
pcap mode promisc    # Promiscuous mode (all AP traffic)
pcap status          # Show capture statistics
pcap snaplen         # Show current snaplen (bytes per packet)
pcap snaplen 1500    # Set snaplen (64-1600 bytes)
pcap start           # Legacy: enable promiscuous mode
pcap stop            # Legacy: disable capture
```

## Technical Details

- **TCP Port**: 19000
- **Buffer Size**: 32KB ring buffer (16 KB on the ESP32c3)
- **Default Snaplen**: 96 bytes (64 bytes on the ESP32c3, configurable 64-1600)
- **Format**: Standard PCAP with DLT_EN10MB (Ethernet)
- **Single Client**: One Wireshark connection at a time

## Tips

- Use **promiscuous mode** to capture all traffic from WiFi clients
- Use **ACL monitor mode** to selectively capture specific traffic (e.g., DNS queries, specific hosts)
- Use a smaller snaplen (e.g., 128) to capture more packets in the buffer if you only need headers
- Use a larger snaplen (e.g., 1500) to capture full packet contents
- Check `pcap status` to monitor for dropped packets (buffer overflow)
- No packets are buffered until Wireshark connects, saving CPU and memory
