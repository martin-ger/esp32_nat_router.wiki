# WireGuard VPN

The router supports an optional WireGuard VPN tunnel for upstream traffic. When enabled, traffic from AP clients is routed through the WireGuard tunnel while the physical STA WiFi link remains unchanged.

## Features

- **Auto-reconnect**: VPN reconnects automatically when the STA interface goes down and comes back up
- **Web Configuration**: Full configuration via the `/vpn` page
- **Config Import**: Paste a standard WireGuard `.conf` file (e.g. from ProtonVPN) on the `/vpn` page to auto-fill all settings
- **CLI Configuration**: Use `set_vpn` command for console-based setup
- **Custom DNS**: Optionally hand a specific DNS server to AP clients while the VPN is enabled, preventing DNS leaks outside the tunnel
- **Split Tunneling**: Route all traffic through VPN (default) or only VPN-subnet traffic, letting internet traffic go direct via STA (configurable via `-R` flag or web UI)
- **Kill Switch**: Blocks non-local AP client traffic when VPN is enabled but not connected, preventing data leakage outside the tunnel. In route-all mode, blocks all non-local traffic; in split tunnel mode, blocks only VPN-subnet-destined traffic (enabled by default, configurable via `-K` flag or web UI)
- **Automatic MSS/PMTU**: Derived from the tunnel MTU (default 1420 → MSS clamp 1380, Path MTU 1420) and enabled automatically when VPN is active
- **LAN Gateway** (opt-in) *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))*: other machines on the VPN reach hosts on the router's uplink network, NAT'ed to the router's uplink address, with MSS clamping and Path MTU for those hosts (see [LAN Gateway](#lan-gateway))

## Quick Start

1. Configure via web interface (`/vpn` page) or CLI:
```
set_vpn <your_private_key> <peer_public_key> <endpoint_ip> <tunnel_ip> -e 1
```

2. Check status:
```
show vpn
```

## Configuration

| Setting | CLI Flag | Default | Description |
|---------|----------|---------|-------------|
| Private Key | (positional) | - | Your WireGuard private key (base64) |
| Public Key | (positional) | - | Peer's public key (base64) |
| Endpoint | (positional) | - | Peer endpoint IP or hostname |
| Tunnel IP | (positional) | - | Your tunnel IP (e.g. 10.0.0.2) |
| Preshared Key | `-k` | empty | Optional preshared key; `-k ""` removes it |
| Netmask | `-m` | 255.255.255.0 | Tunnel netmask |
| DNS | `-d` | empty | DNS server handed to AP clients while VPN is enabled (optional) |
| Port | `-p` | 51820 | Peer UDP port |
| Keepalive | `-a` | 0 | Persistent keepalive (seconds, 0=disabled) |
| MTU | `-M` | 1420 | Tunnel MTU (1280–1420). MSS clamp = MTU − 40, Path MTU = MTU |
| Enabled | `-e` | 0 | Enable VPN (0 or 1) |
| Kill Switch | `-K` | 1 | Block AP client internet when VPN is down (0 or 1) |
| Route All | `-R` | 1 | Route all traffic through VPN (1) or only VPN subnet (0, split tunnel) |
| LAN Gateway *([VPN Gateway only](https://github.com/martin-ger/esp32_vpn_gateway))* | `-L` | 0 | Let the VPN peer reach hosts on the uplink network (0 or 1), see below |

All settings are persisted in NVS and applied after restart.

## LAN Gateway

> **ESP32 VPN Gateway only:** the LAN gateway is part of the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware (ESP32, ESP32-S3, WT32-ETH01 and ESP32-POE-ISO builds), not of the ESP32 NAT Router.

By default, the tunnel only serves the router's own AP clients. With the LAN gateway on (`set_vpn -L 1` or **LAN Gateway** on the `/vpn` page, then restart), machines on the VPN can also reach hosts on the router's **uplink network** — the network the ESP32 joined as a WiFi station (or, on Ethernet builds, its wired LAN). Example: a laptop connected to your WireGuard server from anywhere opens `http://192.168.178.20` on the network where the ESP32 sits.

How it works:

- **NAT**: packets arriving through the tunnel for an address in the uplink subnet are masqueraded to the ESP32's uplink address. LAN hosts answer the ESP32, so the main router of that network needs **no static route** back into the VPN. To the LAN hosts, all such connections come from the ESP32.
- **MSS clamping**: TCP SYNs through the tunnel are clamped to tunnel MTU − 40 in both directions, so LAN hosts (which assume 1500) send segments that fit the tunnel.
- **Path MTU**: if a LAN host sends a reply with DF set that is larger than the tunnel MTU, the ESP32 answers with ICMP Fragmentation Needed (reporting the tunnel MTU), so the host lowers its packet size.

Only the uplink subnet itself is reachable (e.g. `192.168.178.0/24`); the ESP32 does not act as an internet exit for VPN peers. AP clients keep working as before.

### Server side

The VPN server must send traffic for the uplink subnet into the ESP32's tunnel. On a Linux WireGuard server, add the subnet to the ESP32 peer's `AllowedIPs`:

```ini
[Peer]
# ESP32 VPN Gateway
PublicKey = <contents of esp32_public.key>
AllowedIPs = 10.0.0.2/32, 192.168.4.0/24, 192.168.178.0/24
```

The remote machines must route that subnet through their own tunnel as well (add it to their `AllowedIPs` for the server peer). The subnet must not overlap with the networks those machines are on.

The ESP32 accepts tunnel packets from any source address (its peer's allowed IPs are `0.0.0.0/0`), so the remote machines can be other clients of the same WireGuard server or hosts behind it.

### Notes and limits

- **Security**: with the LAN gateway on, every machine that can send through the VPN server to this peer reaches the whole uplink network. Use it only with a VPN you control. The kill switch does not affect this feature.
- **Requires NAT on the AP** (the default). In routed AP mode (AP NAT unchecked) the router has no NAT table, and tunnel packets go to the LAN untranslated as before.
- **Sessions**: connections are started from the VPN side. The NAT table is shared with the AP clients (512 entries).
- **Throughput**: traffic enters and leaves on the same radio (WiFi uplink), so expect a fraction of the normal VPN throughput.
- **Path MTU** is reported for replies from the 16 most recently used remote endpoints (address, protocol, port); TCP is covered by the MSS clamp in any case.
- The WireGuard server built into this firmware (`wg_server`) routes only each client's own tunnel address, not subnets behind a client, so it can't serve as the hub for this; use a Linux (or similar) WireGuard server.
- `show vpn` shows `LAN Gateway: on (active)` while it is applied to a connected tunnel.

## Importing a Config File

Most VPN providers (ProtonVPN, Mullvad, etc.) and `wg-quick` produce a standard WireGuard `.conf` file. Instead of copying each field by hand, open the `/vpn` page, paste the whole file into the **Import Config** box, and click **Import & Reboot**.

The importer maps the standard config keys onto the router's settings:

| `.conf` line | Mapped to |
|--------------|-----------|
| `PrivateKey` | Private Key |
| `Address = 10.2.0.2/32` | Tunnel IP + Netmask (CIDR prefix converted to a dotted netmask) |
| `DNS = 10.2.0.1` | DNS |
| `PublicKey` | Public Key |
| `PresharedKey` | Preshared Key |
| `Endpoint = host:51820` | Endpoint + Port |
| `PersistentKeepalive` | Keepalive |
| `MTU` | MTU (if present) |
| `AllowedIPs` | Route All (`0.0.0.0/0` → on; anything else → split tunnel) |

After a successful import the VPN is enabled and the device reboots to apply the settings.

**Notes / limitations:**

- IPv4 only — IPv6 addresses and DNS entries are skipped, and only the first `Address` is used.
- A single peer is supported; with multiple `[Peer]` sections the last one wins.
- `PrivateKey`, `PublicKey`, `Endpoint`, and `Address` are required. A file missing any of these is rejected and the current configuration is left unchanged.
- `wg-quick` directives the router doesn't use (`Table`, `PreUp`/`PostUp`, etc.) are ignored.

## Setting Up a WireGuard Server on Linux

To use the ESP32 NAT Router as a VPN client, you need a WireGuard server (peer) to connect to. Here's how to set one up on a Linux machine.

### 1. Install WireGuard

```bash
# Debian/Ubuntu
sudo apt install wireguard

# Fedora
sudo dnf install wireguard-tools

# Arch
sudo pacman -S wireguard-tools
```

### 2. Generate Keys

```bash
# Server keys
wg genkey | tee server_private.key | wg pubkey > server_public.key

# ESP32 client keys
wg genkey | tee esp32_private.key | wg pubkey > esp32_public.key

# Optional: preshared key for extra security
wg genpsk > preshared.key
```

### 3. Configure the Server

Create `/etc/wireguard/wg0.conf`:

```ini
[Interface]
PrivateKey = <contents of server_private.key>
Address = 10.0.0.1/24
ListenPort = 51820

# Enable IP forwarding and NAT for client traffic
PostUp = iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE; sysctl -w net.ipv4.ip_forward=1
PostDown = iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
# ESP32 NAT Router
PublicKey = <contents of esp32_public.key>
# PresharedKey = <contents of preshared.key>    # optional
AllowedIPs = 10.0.0.2/32, 192.168.4.0/24
```

Replace `eth0` with your server's internet-facing interface (check with `ip route show default`).

The `AllowedIPs` line includes:
- `10.0.0.2/32` - the ESP32's tunnel address
- `192.168.4.0/24` - the ESP32's AP subnet, so the server can route traffic back to AP clients

### 4. Start the Server

```bash
# Start and enable on boot
sudo systemctl enable --now wg-quick@wg0

# Verify
sudo wg show
```

### 5. Open the Firewall

```bash
sudo ufw allow 51820/udp
```

### 6. Configure the ESP32

Use the server's public key and the ESP32's private key to configure the router:

**Web interface** (`/vpn` page):
- Private Key: contents of `esp32_private.key`
- Public Key: contents of `server_public.key`
- Endpoint: your server's public IP or hostname
- Port: 51820
- Tunnel IP: 10.0.0.2
- Netmask: 255.255.255.0
- DNS: (optional) DNS server to push to AP clients, e.g. 10.0.0.1
- Keepalive: 25 (recommended when ESP32 is behind NAT)
- Enable: checked

**CLI:**
```
set_vpn <esp32_private_key> <server_public_key> <server_ip> 10.0.0.2 -p 51820 -a 25 -e 1
```

### 7. Verify the Connection

On the server:
```bash
sudo wg show
```

You should see a handshake timestamp and data transfer for the ESP32 peer. On the ESP32, `show vpn` or the `/vpn` web page should show "Connected".

In route-all mode, `show routes` should mark the WireGuard interface (`wg…`) as `* default`. In split tunnel mode the uplink (`st…`, or the Ethernet interface on wired builds) stays the default.

## Troubleshooting

- **No handshake**: Check that UDP port 51820 is reachable on the server. Verify keys are correct (public/private not swapped).
- **Traffic bypasses the tunnel in route-all mode**: run `show routes`. If the uplink rather than `wg…` is marked `* default` while the VPN is connected, the default route was not re-asserted after an uplink event (e.g. a DHCP renewal); reconnecting the VPN or restarting the router restores it. Please report it as a bug.
- **Handshake but no traffic**: Ensure IP forwarding is enabled (`sysctl net.ipv4.ip_forward`) and the MASQUERADE rule is active (`iptables -t nat -L`).
- **DNS not working**: The ESP32 routes all client traffic through the tunnel. Make sure the server can forward DNS queries, set a tunnel DNS with `set_vpn -d <dns_ip>` (or the DNS field on the `/vpn` page) to push a specific resolver to AP clients while the VPN is up, or set a public DNS on the ESP32's AP (`set_ap_dns 1.1.1.1`).
- **MTU issues** (tunnel shows *Connected* but most TCP/UDP traffic stalls): the uplink path MTU is probably below 1500 — common with carrier-grade NAT, PPPoE and LTE. Lower the router's tunnel **MTU** (web UI or `set_vpn -M <mtu>`), e.g. to 1320 for a path MTU of 1380 (WireGuard over IPv4 adds 60 bytes), or to 1280 if unsure. MSS clamp and Path MTU follow automatically. Set the same `MTU` on the server's `[Interface]` so return traffic fits too.
