# Security

This page gives an overview of the attack surface of the ESP32 NAT Router and recommends hardening measures for each deployment scenario.

## Attack Surface Overview

The router exposes several management interfaces over the network. Understanding where each listens and what access it grants is the starting point for any hardening effort.

| Interface | Protocol | Default port | Auth | Encryption | Default state |
|-----------|----------|-------------|------|------------|---------------|
| Web UI | HTTP/TCP | 80 | Optional password | **None (plaintext)** | Enabled |
| Remote Console | SSH | 22 | Router password (required) | SSH (curve25519, AES-GCM) | Disabled |
| PCAP stream | TCP | 19000 | None | **None (plaintext)** | Off |

The two management interfaces differ fundamentally:

- The **Remote Console** is only reachable over [[SSH|Remote-Console]]. Traffic and password are encrypted, the router authenticates itself with its host key, and logins are refused until a router password is set. It is the recommended way to manage the router over any network you do not fully trust.
- The **Web UI** carries the password and the full configuration in plaintext. Anyone who can see the traffic can capture the password, and anyone who can reach the port without a password set can take over the device. TLS is not implemented due to memory restrictions and certificate handling.

**Both use the same router password.** A password captured from a web UI session on an untrusted link also opens the SSH console. The encryption of SSH therefore only protects you if the web UI is never used where it can be sniffed — on untrusted networks restrict or disable the web UI, not just the console. Failed logins on either interface count against one shared backoff, so password guessing over the web UI is throttled exactly like guessing over SSH.

The [[MCP Bridge|MCP-Bridge]] is not a router interface: it runs on your computer and talks to the router through the SSH remote console. If you start it with an HTTP transport, its own MCP endpoint on your computer has no authentication — keep it on `localhost` or a trusted network.

## Network Topology and Interface Exposure

By default, the web UI listens on **all active interfaces** (AP, STA/ETH, VPN), while the remote console listens on the AP interface only. Both can be changed with their `bind` settings. The interfaces have very different trust levels:

```
Internet ──────── STA/ETH (untrusted uplink)
                       │
                  ESP32 Router
                       │
AP clients ─────── AP (internal, semi-trusted)
                       │
VPN tunnel ──────── VPN (trusted, encrypted)
```

The AP interface is under your control and its clients are known devices. The STA/ETH uplink connects to infrastructure you do not own. The VPN tunnel is encrypted by WireGuard before traffic even reaches the router.

## Recommendations by Scenario

### Minimum: Set a Strong Password

With no password set, the web interface is completely open to anyone who can reach it (the SSH console refuses all logins in that state). Always set a password before exposing the router on a shared network:

```
set_router_password <strong-password>
```

This protects both the web UI and the remote console with the same credential. Use a strong, unique password:

- Over the **web UI** it travels in plaintext, so a reused password is exposed wherever else you use it.
- Both interfaces are open to online guessing by anyone who can reach them. After each wrong password the router waits before checking the next one — 1 second at first, doubling every 3 consecutive failures up to 30 seconds — and this backoff is shared by the web UI and SSH. A sustained attack therefore gets about 2 guesses per minute in total. That stops guessing a strong password but not a short or common one. See [[Login Protection|Remote-Console#login-protection]] for the details.

### Home Network (Trusted Uplink)

Even on a home network the STA/ETH interface connects to equipment you do not fully control. Restrict the web UI to the AP interface (by default it also listens on STA/ETH and VPN):

```
web_ui bind ap
```

If you want to manage the router from the home network behind the uplink, use the SSH console for that instead of opening the web UI there:

```
remote_console bind ap,sta
remote_console enable
```

### Semi-Trusted Environment (Office, Shared WiFi)

Here the uplink network may be watched by others. Never use the web UI over it:

- Keep `web_ui bind ap` and use the web UI only from AP clients you trust.
- Manage the router from the uplink side only via SSH (`remote_console bind ap,sta`), and verify the host key on the first connection.
- Disable the remote console if you do not need it: `remote_console disable`.

If the AP itself serves untrusted clients (e.g. IoT devices or guests), the web UI is exposed to them in plaintext as well. Use SSH only and disable the web UI after setup (see below), or restrict the web UI to VPN.

### Untrusted / Public Network

In hostile environments (public WiFi, hotel networks, conference networks) the plaintext web UI must not be reachable from those networks:

```
web_ui bind vpn          # or: web_ui disable
```

For the remote console you have two options:

- **SSH on the uplink**: `remote_console bind sta` — encrypted and authenticated, but the port is visible to everyone on that network and open to password guessing. Only with a strong password.
- **SSH over WireGuard only**: `remote_console bind vpn` — the port is invisible from the uplink; an attacker needs a valid WireGuard key before they can even try a password. This is the strongest setup.

### Maximum Hardening: Disable the Web UI

For deployments where you configure once and then leave the device running, disable the web interface after initial setup and manage the router over SSH:

```
remote_console enable
web_ui disable
```

This removes the only plaintext management channel. All parameters can still be changed via the serial console or SSH. Re-enable the web UI when needed with:

```
web_ui enable
```

Note: the SSH console does not support port forwarding, so the web UI cannot be tunnelled through it. Use WireGuard for encrypted web UI access.

## Verifying the SSH Host Key

On the first connection, ssh asks you to confirm the router's host key. Compare the fingerprint with the one printed by `remote_console status` on the serial console (or shown in the Remote Console section of the web UI's configuration page — but read it there only over a trusted link):

```
Host key:       ecdsa-sha2-nistp256 SHA256:...
```

Once accepted, ssh warns if the key ever changes. A changed key is expected after an NVS erase or when a configuration is restored onto a different device (the host key is not part of plain-text exports); otherwise treat it as a possible man-in-the-middle and do not log in.

For the MCP bridge, pin the fingerprint with `ESP_NAT_FINGERPRINT` or add the key to `~/.ssh/known_hosts` first.

## Using the Firewall to Protect Management Ports

The ACL firewall can add a second layer of protection independent of the interface-bind settings. The `to_ap` ACL controls traffic arriving from AP clients toward the router itself, and `to_esp` controls traffic arriving from the uplink.

**Block web UI access from AP clients (port 80):**
```
acl to_ap TCP any * 192.168.4.1 80 deny
```

**Block the SSH console from the uplink:**
```
acl to_esp TCP any * any 22 deny
```

**Allow SSH from the uplink only from your admin machine:**
```
acl to_esp TCP 192.168.1.50 * any 22 allow
acl to_esp TCP any * any 22 deny
```

**Allow web UI only from a specific trusted AP client:**
```
acl to_ap TCP 192.168.4.100 * 192.168.4.1 80 allow
acl to_ap TCP any * 192.168.4.1 80 deny
```

ACL rules are evaluated in order; the first match wins. A `deny` rule without a preceding `allow` drops all matching traffic regardless of the interface-bind settings — the two mechanisms are independent and complementary. Restricting who can reach the SSH port is the most effective protection against password guessing.

See [[Firewall]] for the full ACL reference.

## WireGuard as a Secure Management Channel

Binding management interfaces to the VPN interface and routing your admin machine through the same VPN server gives you:

- **Encrypted transport for the web UI**: WireGuard uses ChaCha20-Poly1305; the otherwise plaintext web traffic is not readable in transit.
- **Authentication at the transport layer**: Only peers with a valid key pair can establish the tunnel, so the management ports cannot even be probed without a key.
- **No open ports on the uplink**: From the perspective of the public network the only visible traffic is WireGuard UDP (port 51820 by default).

Setup steps:
1. [[Configure WireGuard|WireGuard-VPN]] with your VPN server as the peer.
2. Connect your admin machine to the same VPN server.
3. Set `web_ui bind vpn` and `remote_console bind vpn`.
4. Access the router at its VPN tunnel IP (e.g. `http://10.0.0.2` or `ssh admin@10.0.0.2`).

See [[WireGuard VPN|WireGuard-VPN]] for detailed VPN configuration.

## Config Export Security

The config export (`/api/config-export`) downloads a JSON file containing all router settings including WiFi passwords and WireGuard keys.

### Encrypted Export (recommended)

Enter a passphrase in the **Passphrase** field before clicking **Write Config**. The file is then an opaque JSON envelope — the payload is encrypted with XChaCha20-Poly1305 and the key is derived from your passphrase using PBKDF2-HMAC-SHA256 with 10 000 iterations and a random 16-byte salt. A different salt and nonce are generated for every export, so two exports of the same config with the same passphrase produce different files.

The Poly1305 authentication tag means any tampering with the file is detected on import: a wrong passphrase or a modified ciphertext causes the import to be rejected before any settings are written.

Encrypted exports include all secrets (WireGuard keys, SSH host key, password hash), making them suitable as a complete backup — restoring one onto a replacement device keeps the same SSH host key. Encrypted files are safe to store in cloud storage or send over untrusted channels. The passphrase is never stored on the device.

Note that the export itself is downloaded through the web UI. Over an untrusted link, the file is protected by its encryption, but the web UI password you log in with is not.

### Plain Export

If no passphrase is entered the file is plain JSON. The following secrets are intentionally **omitted** from plain exports: STA WiFi password, AP WiFi password, WireGuard private key and PSK, router password hash, MQTT password, and the SSH host key. The remaining settings (SSIDs, IPs, ACL rules, port maps, etc.) are exported in cleartext. Treat the file like sensitive configuration material:

- Do not store it in shared drives, cloud storage, or version control.
- Delete it after use.
- Transmit only over encrypted channels (e.g. through a WireGuard-protected connection to the router).

The export endpoint is protected by the web UI password (if set) and subject to the same interface-bind restrictions as all other management operations.

## PCAP Stream

The PCAP stream (port 19000/TCP) carries raw packet data with no authentication or encryption. It is only active when explicitly enabled and always disabled after reboot. Once enabled, disable it when not used any more:

```
pcap off
```

## Credential Storage

The router password is stored as a salted SHA-256 hash in NVS. WiFi credentials, WireGuard keys and the SSH host private key are stored unencrypted in NVS. Physical access to the device (serial console or flash read) grants access to these stored credentials — someone who reads the SSH host key can impersonate the router. For high-security deployments, use ESP32's flash encryption and secure boot.

NVS is **not** erased by re-flashing the firmware. To wipe all stored credentials (this also creates a new SSH host key on the next start):

```bash
esptool.py -p /dev/ttyUSB0 erase_flash
```

## Summary Checklist

| Step | Command / Action |
|------|-----------------|
| Set a strong, unique password | `set_router_password <password>` |
| Never use the web UI over an untrusted link | `web_ui bind ap` (home) or `web_ui bind vpn` (untrusted) |
| Manage remotely over SSH, not the web UI | `remote_console enable` + `remote_console bind ...` |
| Verify the SSH host key on first connect | Compare with `remote_console status` |
| Limit who can reach the SSH port | `remote_console bind vpn`, or ACL `allow` for your admin IP + `deny` |
| Disable the web UI after initial config | `web_ui disable` |
| Disable remote console if not needed | `remote_console disable` |
| Encrypt config exports | Enter a passphrase in the Web UI before exporting |
| Disable PCAP when not in use (default off) | `pcap off` |
| Keep the MCP bridge's HTTP endpoint local | Use stdio mode or bind to `localhost` |
| Erase NVS before decommissioning | `esptool.py erase_flash` |
