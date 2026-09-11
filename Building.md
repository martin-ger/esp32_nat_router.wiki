# Building from Source

The following are the steps required to compile this project:

1. Download and setup the ESP-IDF (currently V5.5.x).

2. Select you target ESP32 chip.

```bash
idf.py set-target <YOUR_ESP_TYPE>

```

3. Build the project and flash it to the ESP32.

```bash
idf.py build
idf.py flash monitor
```

A detailed instruction on how to build, configure and flash a ESP-IDF project can also be found the official ESP-IDF guide.

## WT32-ETH01 (Ethernet Uplink) Build

The firmware supports the [WT32-ETH01](https://github.com/egnor/wt32-eth01) board, which uses a wired Ethernet (LAN8720) uplink instead of WiFi STA. In this mode the ESP32 receives its upstream connection via the RJ45 Ethernet port and provides a WiFi AP for clients.

To build the Ethernet variant, pass the additional sdkconfig defaults file:

```bash
idf.py -B build_eth -D 'SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.eth_common;sdkconfig.defaults.wt32_eth01' build
```

To flash:

```bash
idf.py -B build_eth -p /dev/ttyUSB0 flash monitor
```

**Differences from the standard WiFi build:**
- Upstream connection is wired Ethernet (DHCP or static IP) instead of WiFi STA
- The `set_sta`, `set_mac`, and `scan` CLI commands are not available
- The web interface omits the "Getting Started" and "WiFi Scan" pages

## Olimex ESP32-POE-ISO (Ethernet Uplink) Build

The firmware supports the [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/) board with wired Ethernet uplink and PoE. The build is identical in structure to the WT32-ETH01 variant but uses different GPIO assignments and requires the ESP32 to generate the RMII 50 MHz clock on GPIO 17.

To build:

```bash
idf.py -B build_poe_iso -D SDKCONFIG="sdkconfig.poe_iso" -D 'SDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.eth_common;sdkconfig.defaults.esp32_poe_iso' build
```

To flash and monitor:

```bash
idf.py -B build_poe_iso -p /dev/ttyUSB0 flash monitor
```

**Differences from the WT32-ETH01 build:**

| Parameter | WT32-ETH01 | ESP32-POE-ISO |
|-----------|-----------|---------------|
| PHY address | 1 | 0 |
| PHY power GPIO | 16 | 12 |
| RMII clock | Input from PHY | Output on GPIO 17 |

The settings shared by both Ethernet boards (uplink mode, EMAC driver, MDC/MDIO pins) live in `sdkconfig.defaults.eth_common`; each board file adds only its own PHY wiring. `sdkconfig.defaults.esp32_poe_iso` contains:

```
CONFIG_ETH_PHY_ADDR=0
CONFIG_ETH_PHY_POWER_GPIO=12
CONFIG_ETH_RMII_CLK_OUTPUT=y         # ESP32 generates the 50 MHz RMII clock ...
CONFIG_ETH_RMII_CLK_OUT_GPIO=17      # ... on GPIO 17 (ESP-IDF driver defaults)
```

All Ethernet GPIO assignments can also be changed interactively via `idf.py menuconfig` under **NAT Router Uplink**. That menu has its own `CONFIG_ETH_RMII_CLK_OUTPUT_GPIO` entry (`-1` = clock input from the PHY, WT32-ETH01 style; a GPIO number = clock output on that pin), which overrides the ESP-IDF driver default when set.

## Multi-Target Build Scripts

For automated building across multiple ESP32 targets with esp-idf, use the provided build scripts:

```bash
./build_all_targets.sh
```

Each target builds in its own directory with its own sdkconfig (`build_esp32`/`sdkconfig.esp32`, `build_esp32c3`/`sdkconfig.esp32c3`, ..., `build_eth`/`sdkconfig.eth`, `build_poe_iso`/`sdkconfig.poe_iso`), so a stale configuration from one target can never leak into the next. After each build the script prints how much of the 1536 KiB `ota_0` slot the image uses and warns above 95%.
