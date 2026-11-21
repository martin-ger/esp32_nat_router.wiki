# Remote Console

The router provides a network-accessible CLI over **SSH**, allowing remote configuration without physical serial access. Plain TCP/telnet access is not available.

## Features

- **SSH**: Encrypted connection on port 22 (configurable); works with OpenSSH, PuTTY, asyncssh, etc.
- **Password Protected**: Uses the router password (same as the web interface). Logins are refused while no password is set.
- **Full CLI Access**: All serial console commands available, interactively or as one-shot commands (`ssh router show status`)
- **Single Session**: Only one remote session at a time, with one shell or command running in it. Clients that run several commands over one connection in sequence (OpenSSH `ControlMaster`, paramiko, asyncssh) are supported.
- **Idle Timeout**: Automatic disconnect after inactivity (default: 5 minutes)
- **Disabled by Default**: Must be explicitly enabled for security
- **No Forwarding**: Port forwarding, agent/X11 forwarding and SFTP/SCP are refused

### Algorithms

| | |
|---|---|
| Key exchange | `curve25519-sha256` (strict kex / Terrapin-safe) |
| Host key | `ecdsa-sha2-nistp256`, generated on first start and stored in NVS (`rc_hostkey`) |
| Cipher | `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com` |
| Authentication | `password` |
| Version string | `SSH-2.0-SSH` (generic, so scanners are not told what the device is) |

These are in the default set of every current OpenSSH client; no extra options are needed.

## Enabling Remote Console

First, set a router password (required):
```
set_router_password mypassword
```

Then enable the remote console:
```
remote_console enable
```

## Connecting

From any computer on the network (any user name is accepted):
```bash
ssh admin@192.168.4.1
```

Run a single command and exit (the exit code is the command's result):
```bash
ssh admin@192.168.4.1 show status
```

If you changed the port (e.g. kept `2323` from an older firmware):
```bash
ssh -p 2323 admin@192.168.4.1
```

### Verifying the Host Key

On the first connection, ssh shows the host key fingerprint. Compare it with the one printed by `remote_console status` on the serial console, or shown on the web UI's Configuration page (Remote Console section):

```
Host key:       ecdsa-sha2-nistp256 SHA256:ch3IG1NeXsi9hv4xKnPRZPde4NjosxVozm74zG3w7qA
```

The host key is excluded from plain-text configuration exports, so a restored or new device generates its own key and ssh will warn about a changed host key.

## Console Commands

```
remote_console status              # Show status, connection info and host key fingerprint
remote_console enable              # Enable remote console (SSH)
remote_console disable             # Disable remote console
remote_console port <port>         # Set SSH port (default: 22)
remote_console bind <ap,sta,vpn>   # Set interface binding (comma-separated)
remote_console timeout <seconds>   # Set idle timeout (0 = no timeout)
remote_console kick                # Disconnect current session
```

## Configuration Options

| Setting | Default | Description |
|---------|---------|-------------|
| Port | 22 | TCP port of the SSH server |
| Bind | AP only | Which interface(s) to listen on (AP, STA, VPN) |
| Timeout | 300 sec | Idle timeout before disconnect |
| Enabled | No | Service must be explicitly enabled |

Devices upgraded from older firmware keep their stored port (usually `2323`), which now speaks SSH.

## Login Protection

- **Backoff after wrong passwords:** after each failed login the next password check waits 1 second. The wait doubles every 3 consecutive failures, up to 30 seconds (1, 1, 1, 2, 2, 2, 4, … s). It resets after a successful login or after 15 minutes without failures. A correct password is accepted at once when no backoff is running.
- **Shared with the web UI:** SSH and the [[web interface|Web-Interface]] use the same router password and the same failure counter. Guessing on one slows down the other, so the web UI cannot be used to get around the SSH backoff.
- **Per connection:** 3 wrong passwords close the connection; the next connection is accepted after at least 5 seconds.
- **Login deadline:** the handshake and login must complete within 60 seconds. Keep-alive or ignore messages do not extend it, and at most one key re-exchange is allowed before login.
- **One session at a time:** a client that holds the session without logging in is disconnected at the 60 second deadline.

Because the failure counter is shared and global, someone repeatedly sending wrong passwords also delays your own logins (by at most 30 seconds at a time). Sessions that are already open and the serial console are not affected. Restricting who can reach the port (see [[Security]]) avoids this.

## Usage Tips

- Use `quit` or `exit` to disconnect gracefully
- Press Ctrl+C to cancel current input
- Press Ctrl+D on an empty line to disconnect
- All command output appears on the remote console
