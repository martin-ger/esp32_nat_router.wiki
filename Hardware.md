# Hardware

## LED Status Indicator

The on-board LED provides visual feedback about connection and traffic status:
- **LED off**: ESP32 is not connected to upstream AP
- **LED on (steady)**: ESP32 is connected to upstream, no traffic
- **LED flickering**: ESP32 is connected, traffic is flowing through the router. The flickering intensity is proportional to the traffic volume — heavier traffic produces more intense flickering

### Configuring the LED GPIO

By default, the LED is **disabled**. To enable it, configure the GPIO pin for your board:

```
set_led_gpio 2          # Set LED to GPIO 2
set_led_gpio none       # Disable LED (default)
set_led_gpio            # Show current setting
```

Changes take effect after restart.

### Common LED GPIO Pins by Board

| Board / Chip | Default LED GPIO |
|--------------|------------------|
| ESP32 DevKit v1 / WROOM | GPIO 2 |
| ESP32-S2 | GPIO 2 (varies) |
| ESP32-S3 DevKitC | GPIO 48 (RGB) |
| ESP32-C3 DevKitM / SuperMini | GPIO 8 |
| ESP32-C6 DevKitC | GPIO 8 |
| NodeMCU-32S | GPIO 2 |
| Lolin D32 | GPIO 5 |
| Lolin32 Lite | GPIO 22 |

**Note**: Some boards have active-low LEDs. ESP32-S3 often uses GPIO 48 for an addressable RGB LED (WS2812) which may require different handling.

## Addressable LED Strip (WS2812 / SK6812)

Instead of a plain on/off LED, you can use a single addressable LED (WS2812, SK6812, or compatible) to show router status via color:

| Color | Meaning |
|-------|---------|
| Red pulse | Not connected to upstream AP (breathing effect, 2s cycle) |
| Yellow pulse | Connecting to upstream AP |
| Green | Connected (brightness increases with number of connected clients) |
| Cyan flash | Traffic burst detected |
| Red/blue alternation | Factory reset in progress (BOOT button held) |

The addressable LED and the plain GPIO LED are mutually exclusive — configure one or the other, not both.

### Configuration

The LED strip is **disabled** by default. To enable it, set the data GPIO pin:

```
set_led_strip 27         # Set LED strip data pin to GPIO 27
set_led_strip none       # Disable LED strip (default)
set_led_strip            # Show current setting
```

Changes take effect after restart. The setting is stored in NVS under key `ls_gpio`.

### Wiring

Connect a single WS2812 or SK6812 LED:

| LED Pin | Connection |
|---------|------------|
| DIN | GPIO pin (set via `set_led_strip`) |
| VDD | +5V |
| GND | GND |

**Note**: Most WS2812 LEDs require 5V power but accept 3.3V logic on DIN. If the LED is unreliable, add a level shifter or power the LED from 3.3V (reduced brightness but more reliable signaling).

## OLED Display (ESP32-C3 and ESP32-S3 only)

The firmware supports SSD1306 OLED displays over I2C (address 0x3C):
- **ESP32-C3**: 72x40 pixel (0.42") display as found on certain ESP32-C3 mini boards.
- **ESP32-S3**: 128x64 pixel display as on the Heltec WiFi LoRa 32 V3 board (when the OLED is enabled, GPIO 36 is driven low for Vext power and GPIO 21 pulses the OLED reset; keep those pins free on other S3 boards).

Other display sizes or drivers are not supported.

The display shows:
- AP SSID
- STA connection status and RSSI
- STA IP address
- Number of connected clients
- Sent/received traffic in MB

<img src="https://raw.githubusercontent.com/martin-ger/esp32_nat_router/master/ESP32-C3-OLED.png">

### Configuration

The OLED display is disabled by default. Enable and configure it via the serial console:

```
set_oled                     # Show current status and I2C pins
set_oled enable              # Enable OLED display (requires reboot)
set_oled disable             # Disable OLED display (requires reboot)
set_oled_gpio                # Show current I2C pins
set_oled_gpio <sda> <scl>    # Set I2C pins (requires reboot)
```

Default I2C pins:
- ESP32-C3: SDA=5, SCL=6 — matches the typical wiring on ESP32-C3 mini boards with built-in OLED.
- ESP32-S3: SDA=17, SCL=18 — matches the Heltec V3 board.

## Antenna Switch (on-board / external antenna)

Boards that carry both an on-board antenna and an IPEX/u.FL connector route the
RF path through a switch driven by a GPIO. The control pin is configuration, not
a compile-time constant, so any such board can be driven with `set_antenna` or
from the web UI (Configuration -> Antenna Switch):

```
set_antenna                 # Show the current configuration
set_antenna <gpio> <0|1>    # Control pin and antenna: 0 = on-board, 1 = external
set_antenna <gpio> <0|1> <enable_gpio>   # Boards with a separate enable pin
set_antenna 1               # Switch antenna using the pin already configured
set_antenna off             # Disable switching, release the pins
```

Antenna switching is disabled by default — no pin is driven until a control GPIO
is set. The setting is applied immediately, saved to NVS and re-applied on every
boot.

| Board | Command | Wiring |
|-------|---------|--------|
| Waveshare ESP32-C5-Zero | `set_antenna 26 1` | GPIO26 low = on-board, high = external (IPEX-1). No enable pin. |
| XIAO ESP32-C6 | `set_antenna 14 1 3` | GPIO14 selects (low = built-in ceramic, high = external), GPIO3 enables the RF switch. |

On the XIAO ESP32-C6 the older command still works and is a shorthand for the
same thing:

```
set_rf_switch_XIAO 0    # Built-in ceramic antenna (default)
set_rf_switch_XIAO 1    # External antenna
```

Existing installations that only have the legacy `rf_switch` NVS key keep
working: it is used at boot when no `ant_gpio` is configured.

## Olimex ESP32-POE-ISO (Ethernet Uplink)

The firmware supports the [Olimex ESP32-POE-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/) board, which uses a wired Ethernet (LAN8720) uplink with Power-over-Ethernet support. In this mode the ESP32 receives its upstream connection via the RJ45 Ethernet port and provides a WiFi AP for clients.

| Component | Details |
|-----------|---------|
| Chip | ESP32-WROOM-32E with integrated Ethernet MAC (EMAC) |
| PHY | LAN8720 Ethernet PHY |
| PHY Address | 0 |
| PHY Power | GPIO 12 (active high) |
| MDC | GPIO 23 |
| MDIO | GPIO 18 |
| RMII Clock | Output on GPIO 17 (ESP32 generates the 50 MHz clock) |

The key hardware difference from the WT32-ETH01 is the RMII clock direction: the ESP32-POE-ISO requires the ESP32 to *generate* the 50 MHz reference clock on GPIO 17 rather than receiving it from the PHY chip.

**Note:** GPIO 0 is not used by the Ethernet clock on this board, so the BOOT button factory reset is available.

## Factory Reset via BOOT Button

You can factory reset the ESP32 NAT Router by holding the **BOOT button** for 5 seconds. This erases all settings stored in NVS (WiFi credentials, port mappings, DHCP reservations, ACL rules, passwords, etc.) and restarts the device with default configuration.

The BOOT button GPIO is selected automatically at compile time based on the chip:

| Chip | BOOT Button GPIO |
|------|-----------------|
| ESP32, ESP32-S2, ESP32-S3 | GPIO 0 |
| ESP32-C3, ESP32-C2, ESP32-C6 | GPIO 9 |
| ESP32-C5 | GPIO 28 |

### How to Use

1. Press and hold the BOOT button on your ESP32 board
2. If an LED is configured, it will rapidly blink to indicate the button press is being detected
3. Continue holding for 5 seconds
4. The device will erase all settings and restart automatically

After reset, the ESP32 will boot with default settings (open AP with SSID "ESP32_NAT_Router").

### Other Reset Methods

- **Serial console**: Use the `factory_reset` command
- **Full flash erase**: `esptool.py -p /dev/ttyUSB0 erase_flash` (also erases firmware)
