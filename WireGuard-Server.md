# WireGuard Server

> **ESP32 VPN Gateway only:** the WireGuard server is part of the [ESP32 VPN Gateway](https://github.com/martin-ger/esp32_vpn_gateway) firmware (ESP32, ESP32-S3, WT32-ETH01 and ESP32-POE-ISO builds), not of the ESP32 NAT Router.

The router can also act as a WireGuard **server**: phones, laptops or other routers connect *in* to the ESP32 and reach the AP network and, through the router's uplink, the internet. This is the opposite direction of the [[WireGuard VPN|WireGuard-VPN]] client, where the ESP32 itself dials out to a VPN provider.

```
   Phone / Laptop                       ESP32 VPN Gateway
   (WireGuard app)                ┌─────────────────────────┐
         │                        │                         │
         │   UDP 51820            │  Uplink   wg      AP    │
         └──── Internet ─────────►│  (STA/ETH) 10.8.0.1     │◄────► AP clients
                (port forward)    │                         │       192.168.4.x
                                  └─────────────────────────┘
```

## Features

- **Up to 8 clients**, each with its own key pair and tunnel address
- **Key generation on the device**: the router can create a client's key pair and hand out a ready-to-use config file and QR code
- **Optional preshared key** per client (extra symmetric secret, as with `wg genpsk`)
- **Full or split tunnel** client configs
- **Access to the AP network**: tunnel clients reach AP clients directly (routed, no NAT), and AP clients reach tunnel clients the same way
- **Client to client**: VPN clients reach each other's tunnel addresses through the router (can be blocked with an ACL, see [Firewall](#firewall))
- **Internet via the uplink**: tunnel traffic to anywhere else leaves through the uplink, masqueraded behind the router's uplink address
- **Firewall**: two extra ACL lists, `to_wg` and `from_wg`, filter traffic on the tunnel
- **Configurable tunnel MTU** (1280–1420, default 1420), written into the client configs too, with **MSS clamping** to MTU − 40 on the tunnel in both directions, so TCP works without fragmentation
- **Path MTU** for replies from the uplink side: a host on the uplink LAN or the internet that answers a VPN client with a DF packet larger than the tunnel MTU gets ICMP Fragmentation Needed (reporting the tunnel MTU) from the router, so it lowers its packet size. Replies from the 16 most recently used remote endpoints are covered; TCP is handled by the MSS clamp anyway.
- **Uplink LAN access**: VPN clients reach hosts on the router's uplink network as well, masqueraded behind the uplink address (no route needed on the main router). Split tunnel configs include the uplink subnet. Use `to_wg` rules to restrict it.
- **Replay protection across reboots**: the newest handshake timestamp per client is saved to flash (every 10 minutes when it changed)
- **Status** on the index page ("VPN Server: Running (n clients)") and on the `/wgserver` page with per-client endpoint, last handshake and traffic

## Limitations

- Only in the ESP32 VPN Gateway firmware; the ESP32 NAT Router and its ESP32-C3, C5 and C6 builds don't have it.
- The server and the [[WireGuard VPN client|WireGuard-VPN]] are **mutually exclusive**. While the VPN client is enabled, the server doesn't start (the index page shows "Blocked by VPN client"), and the server can't be enabled while the client is.
- IPv4 only.
- The router must be reachable from the internet on the UDP listen port. An uplink behind carrier-grade NAT (many LTE and some fibre/cable connections) can't receive incoming connections; in that case the server only works from inside the uplink network.

## Quick Start

1. **Enable the server** on the `/wgserver` page (the **🔐 VPN Server** button on the index page) or on the console:
   ```
   wg_server enable
   ```
   The server key pair is created on first enable. Restart the router to start the server.

2. **Make it reachable.** On your upstream router (the one with the public address), forward **UDP 51820** to the ESP32's uplink IP. Then set the public address clients should dial, a DNS name (e.g. a dynamic DNS host) or a fixed IP:
   ```
   wg_server host myhome.example.org
   ```
   Without a public host, client configs contain the router's current uplink address, which only works inside the uplink network.

3. **Add a client**, letting the router generate its keys and a preshared key:
   ```
   wg_server peer add phone -p
   ```
   On the web page: enter a name, set **Preshared Key** to *Generate*, and click **Add Client**. The router shows the client config and a QR code.

4. **Import the config** in the WireGuard app: scan the QR code (*Add tunnel → Scan from QR code*) or download the `.conf` file. Save it now: **the client's private key is shown only once** and is not stored on the router.

5. **Connect** and check the state:
   ```
   wg_server status
   ```

## Settings

| Setting | Console | Web field | Default | Applies |
|---------|---------|-----------|---------|---------|
| Enabled | `wg_server enable` / `disable` | Enabled | off | after restart |
| Listen port | `wg_server port <port>` | Listen Port | 51820 | after restart |
| Tunnel MTU | `wg_server mtu <1280-1420>` | MTU | 1420 | after restart |
| Tunnel address | `wg_server subnet <ip> [netmask]` | Tunnel IP, Netmask | 10.8.0.1 / 255.255.255.0 | after restart |
| Public host | `wg_server host <name\|ip>` (`-` clears it) | Public Host | empty (uplink address) | immediately |
| Server key | `wg_server genkey` | – | generated on first enable | after restart |

On the web page, **Save & Reboot** stores the settings and restarts the router if Enabled, Listen Port, MTU or Tunnel IP changed; a changed public host alone applies without a reboot.

**Tunnel subnet**: the server's own tunnel address; clients get the following free addresses (10.8.0.2, 10.8.0.3, …). The prefix must be between /16 and /30 and must not overlap the AP network. It can only be changed while no clients exist, since every client config already handed out contains its address. The router also warns in the log if the subnet overlaps the uplink network.

**MTU**: the tunnel MTU of the server. TCP connections through the tunnel are clamped to an MSS of MTU − 40 (1380 by default), and every generated client config contains the same `MTU` line, so both ends agree. WireGuard adds 60 bytes per packet, so the default of 1420 needs a path MTU of 1480 between client and router. Many mobile networks, DSL/PPPoE connections and some foreign WiFis have less; then the outer packets get fragmented, and the router drops fragmented packets. Lower the MTU (1280 always works) and re-export the client configs, which carry the old value until then.

**Server key**: `wg_server genkey` replaces the server key. Every client then needs a new config (`wg_server peer conf`), because its `PublicKey` line changes.

## Clients

| Action | Console | Web |
|--------|---------|-----|
| Add, keys generated on the router | `wg_server peer add <name>` | Add Client with an empty Public Key |
| Add with the client's own key | `wg_server peer add <name> -k <pubkey>` | Add Client with Public Key filled in |
| Fixed tunnel address | `... -i <ip>` | Tunnel IP |
| Generate a preshared key | `... -p` | Preshared Key: *Generate* |
| Use a given preshared key | `... -P <psk>` | Preshared Key: *Enter key* |
| Split tunnel config | `... -s` | Client Routes: *Split tunnel* |
| Show config again | `wg_server peer conf <name> [-s]` | **Config** button |
| Remove | `wg_server peer del <name>` | **Delete** button |

Client names are 1–15 characters: letters, digits, `-` and `_`. Adding and removing clients takes effect immediately, without a restart; a removed client's session ends at once.

### Keys

- **Generated on the router** (no `-k`): the router creates the key pair and prints the complete config including the private key, plus a QR code on the web page. The private key is **not stored** and can't be shown again. If it is lost, delete the client and add it again.
- **Client's own key** (`-k`): create the key pair on the client (`wg genkey | tee client.key | wg pubkey`, or *Generate keypair* in the app) and give the router only the public key. The config the router prints then has a placeholder in the `PrivateKey` line, and no QR code is shown.
- **Preshared key** (optional): an additional secret shared by the router and one client, mixed into the handshake. It is stored on the router and included in every config of that client, also in later `peer conf` output. A preshared key can only be set when a client is added; to add or change one, delete the client and add it again (with `-k` it keeps its key pair).

`wg_server peer conf` and the **Config** button always print the config **without** the private key, since the router doesn't have it.

### Full and split tunnel

| Mode | `AllowedIPs` in the client config | Effect |
|------|-----------------------------------|--------|
| Full tunnel (default) | `0.0.0.0/0` | All client traffic goes through the router; the config also sets `DNS` to the DNS server the router hands to its AP clients |
| Split tunnel (`-s`) | tunnel subnet, AP network, uplink network | Only traffic for the router's networks goes through the tunnel; the client's internet traffic stays local |

Every config contains `PersistentKeepalive = 25`, which keeps the client's NAT mapping open so the router can reach it between packets.

Example of a generated full-tunnel config:

```
[Interface]
PrivateKey = <generated private key>
Address = 10.8.0.2/32
MTU = 1420
DNS = 192.168.1.1

[Peer]
PublicKey = <server public key>
PresharedKey = <generated preshared key>
Endpoint = myhome.example.org:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

## Status

`wg_server status` shows the settings and one line per client:

```
Enabled: yes
Running: yes
Listen Port: 51820
MTU: 1420 (MSS clamp 1380)
Tunnel Address: 10.8.0.1/24
Public Key: <server public key>
Public Host: myhome.example.org
Rejected Handshakes: 0 unknown peer, 0 invalid
Peers: 1/8
Name             Tunnel IP        State  Endpoint               Handshake  RX        TX        PSK
---------------  ---------------  -----  ---------------------  ---------  --------  --------  ---
phone            10.8.0.2         up     203.0.113.7:41523      37s ago    1.2 MB    8.4 MB    yes
```

*State* is `up` while the client has a valid session. *Endpoint* is the address the client last sent from. *RX/TX* count the traffic inside the tunnel since the last restart.

*Rejected Handshakes* (only while running) counts handshakes since the last restart that were addressed to the server's key but not accepted:
- *unknown peer*: the sender's key isn't a configured client. Usually a deleted client that keeps retrying, or a client added with the wrong public key. The log shows `handshake from unknown peer <key>` (warning level, at most once every 10 s, with the number suppressed in between), so you can compare the key with the client list.
- *invalid*: forged or corrupt handshakes. Nothing to fix in the configuration; a rising count means someone who knows the server's public key is sending garbage.

The `/wgserver` page shows the same table. The index page has a **VPN Server** row while the server is enabled:

| Index page | Meaning |
|------------|---------|
| Running (n clients) | Server is up; n clients currently have a session |
| Waiting for uplink | Enabled, but the uplink has no address yet |
| Blocked by VPN client | The WireGuard client is enabled, so the server doesn't start |

## Firewall

The server adds two ACL lists for the tunnel interface (see [[Firewall]]):

| ACL | Direction |
|-----|-----------|
| **to_wg** | VPN clients → ESP32 (traffic arriving on the tunnel) |
| **from_wg** | ESP32 → VPN clients (traffic leaving on the tunnel) |

Examples:

```
# VPN clients may only use the web servers in the AP network
acl to_wg TCP any * 192.168.4.0/24 80 allow
acl to_wg TCP any * 192.168.4.0/24 443 allow
acl to_wg IP any 192.168.4.0/24 deny

# Keep one client (10.8.0.3) off the internet
acl to_wg IP 10.8.0.3 192.168.4.0/24 allow
acl to_wg IP 10.8.0.3 any deny
```

Rules are checked in order; the first match decides. Ports are only given for TCP and UDP (`*` for any).

### Traffic between VPN clients

Clients can reach each other's tunnel addresses (e.g. 10.8.0.3 → 10.8.0.4). The router turns such packets around on the tunnel without NAT, so the receiving client sees the sender's tunnel address. They pass `to_wg` on the way in and `from_wg` on the way out. To isolate the clients from each other while keeping the router's own tunnel address reachable:

```
acl to_wg IP any 10.8.0.1 allow
acl to_wg IP any 10.8.0.0/24 deny
```

Add rules for the AP network and the internet after these two as needed (if `to_wg` should otherwise allow everything, nothing more is required: packets that match no rule are allowed).

Both lists are also available in the **Add ACL Rule** form on the `/firewall` page.

## Packet Capture

Tunnel traffic can be recorded with [[Packet Capture|Packet-Capture]]: decrypted, with the clients' tunnel addresses, for all destinations (AP network, uplink network, internet). `pcap mode promisc` records all of it; in `pcap mode acl`, `allow_monitor` / `deny_monitor` rules on `to_wg` and `from_wg` select what is recorded. See [[Packet Capture|Packet-Capture#wireguard-server-tunnel]] for the synthetic Ethernet header and its MAC addresses.

## Managing the Router through the Tunnel

The web interface and the [[Remote Console|Remote-Console]] count connections from tunnel clients to the server's tunnel address (10.8.0.1 by default) as **VPN** connections. With the interface binding set to VPN (`web_ui bind vpn`, `remote_console bind vpn`, or the checkboxes on the `/config` page), the router can be administered from a connected client at `http://10.8.0.1` while the uplink side stays closed. See [[Security]] for interface binding.

## Configuration Backup

The server private key (`wgs_privkey`) and the client table (`wgs_peers`, which contains the preshared keys) are left out of plain-text config exports. Only an encrypted export (with passphrase) includes them. After restoring a plain export, enable the server again (a new key is generated) and add the clients again. See [[Web Interface|Web-Interface]] for backup and restore.

## Troubleshooting

- **No handshake** (*State* stays `down`, *Endpoint* `-`): the client's packets don't reach the router. Check the port forward on the upstream router (UDP, not TCP), the public host / IP in the client config, and whether the uplink is behind carrier-grade NAT. From inside the uplink network, set the `Endpoint` to the router's uplink IP to test without the port forward.
- **Small things work, large transfers stall** (web pages load partly, downloads hang): the path MTU is too small for the tunnel. Set `wg_server mtu 1280`, restart, and import the client config again.
- **Handshake works, but no traffic**: in a full-tunnel config, check that the `DNS` line points to a reachable resolver. Check the `to_wg` / `from_wg` ACLs with `show acl`.
- **Client gets no handshake, *unknown peer* count rises**: the client's public key doesn't match any client on the router. Check the log for the key it uses; delete and re-add the client, or import a fresh config on the device.
- **Client connected before a server key change**: after `wg_server genkey` every client needs a new config.
- **Tunnel subnet can't be changed**: delete all clients first.
- **"Peer table full"**: at most 8 clients; delete one that is no longer used.
