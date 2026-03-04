# Building from Source

## Method 1 - ESP-IDF

The following are the steps required to compile this project:

1. Download and setup the ESP-IDF.

2. In the project directory run `make menuconfig` (or `idf.py menuconfig` for cmake).
    1. *Component config -> LWIP > [x] Enable copy between Layer2 and Layer3 packets.
    2. *Component config -> LWIP > [x] Enable IP forwarding.
    3. *Component config -> LWIP > [x] Enable NAT (new/experimental).
3. Build the project and flash it to the ESP32.

A detailed instruction on how to build, configure and flash a ESP-IDF project can also be found the official ESP-IDF guide.

## Method 2 - Platformio

The following are the steps required to compile this project:

1. Download Visual Studio Code, and the Platform IO extension.
2. In Platformio, install the ESP-IDF framework.
3. Build the project and flash it to the ESP32.

## WT32-ETH01 (Ethernet Uplink) Build

The firmware supports the [WT32-ETH01](https://github.com/egnor/wt32-eth01) board, which uses a wired Ethernet (LAN8720) uplink instead of WiFi STA. In this mode the ESP32 receives its upstream connection via the RJ45 Ethernet port and provides a WiFi AP for clients.

To build the Ethernet variant, pass the additional sdkconfig defaults file:

```bash
idf.py -B build_eth -D 'SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.wt32_eth01' build
```

To flash:

```bash
idf.py -B build_eth -p /dev/ttyUSB0 flash monitor
```

**Differences from the standard WiFi build:**
- Upstream connection is wired Ethernet (DHCP or static IP) instead of WiFi STA
- The `set_sta`, `set_mac`, and `scan` CLI commands are not available
- The web interface omits the "Getting Started" and "WiFi Scan" pages

## Multi-Target Build Scripts

For automated building across multiple ESP32 targets with esp-idf, use the provided build scripts:

```bash
./build_all_targets.sh
```
