# Konar MMS3 — ESP32-C6 Board

## Overview

The ESP32-C6 variant of the Konar MMS3 is an ESP32-C6-based development board. It supports both the High Performance (HP) core and the Low Power (LP) core.

There is also a **Basic** baseboard variant (HP core only), see [Basic variant](#basic-variant).

## Build Targets

### HP Core (High Performance Core)

```bash
west build -b konar_mms3/esp32c6/hpcore <application>
```

### LP Core (Low Power Core)

```bash
west build -b konar_mms3/esp32c6/lpcore <application>
```

### Basic variant (HP Core)

```bash
west build -b konar_mms3/esp32c6/hpcore/basic <application>
```

## Peripherals (HP Core)

| Peripheral | Instance | Pins | Notes |
|------------|----------|------|-------|
| Console / Shell | UART0 | GPIO16 (TX), GPIO17 (RX) | 115200 baud |
| UART1 | UART1 | GPIO5 (TX), GPIO4 (RX) | 115200 baud |
| I2C | I2C0 | GPIO6 (SDA), GPIO7 (SCL) | Fast mode, with PCA9555 GPIO expander at 0x25 |
| SPI | SPI2 | GPIO18 (SCK), GPIO19 (MOSI), GPIO20 (MISO) | — |

## LEDs (HP Core)

| Label | GPIO | Description |
|-------|------|-------------|
| UPSTREAM RJ45 RX LED | Baseboard expander 7 | — |
| UPSTREAM RJ45 TX LED | Baseboard expander 4 | — |
| DOWNSTREAM RJ45 RX LED | Baseboard expander 5 | — |
| DOWNSTREAM RJ45 TX LED | Baseboard expander 6 | — |
| FIX LED 1 | Baseboard expander 4 | — |
| FIX LED 2 | Baseboard expander 3 | — |
| FIX LED 4 | Baseboard expander 12 | — |

## Buttons (HP Core)

| Label | GPIO | Active |
|-------|------|--------|
| USER_BUTTON_0 | Baseboard expander 10 | Low |

## I2C Devices (HP Core)

| Device | Address | Description |
|--------|---------|-------------|
| PCA9555 GPIO Expander | 0x25 | Baseboard GPIO expansion |
| AT24 EEPROM | 0x50 | 32 KB EEPROM |

## Aliases

| Alias | Node |
|-------|------|
| chainbus-i2c | &i2c0 |
| chainbus-spi | &spi2 |
| chainbus-uart | &uart1 |

## Device Tree

- HP Core: `boards/konar/mms3/konar_mms3_esp32c6_hpcore.dts`
- LP Core: `boards/konar/mms3/konar_mms3_esp32c6_lpcore.dts`
- Basic variant: `boards/konar/mms3/konar_mms3_esp32c6_hpcore_basic.dts`
- Pin control: `boards/konar/mms3/konar_mms3_esp32c6-pinctrl.dtsi`
- Pin control (Basic variant): `boards/konar/mms3/konar_mms3_esp32c6_basic-pinctrl.dtsi`

## Kconfig Options

- `CONFIG_BOARD_KONAR_MMS3_ESP32C6_HPCORE` — Select ESP32-C6 HP core support
- `CONFIG_BOARD_KONAR_MMS3_ESP32C6_LPCORE` — Select ESP32-C6 LP core support
- `CONFIG_BOARD_KONAR_MMS3_ESP32C6_HPCORE_BASIC` — Select the Basic variant (HP core)

## Defconfig Highlights

**HP Core:**
- `CONFIG_SERIAL`, `CONFIG_CONSOLE`, `CONFIG_UART_CONSOLE` — serial console
- `CONFIG_PINCTRL`, `CONFIG_GPIO`, `CONFIG_I2C`, `CONFIG_SPI` — peripheral drivers
- Heap memory pool: 98304 bytes

**LP Core:**
- Heap memory pool: 98304 bytes

## Basic variant

Build target: `konar_mms3/esp32c6/hpcore/basic` (HP core only).

The Basic baseboard is a simpler MMS3 ESP32-C6 board. Compared to the standard board:

| | Standard (`hpcore`) | Basic (`hpcore/basic`) |
|---|---|---|
| Module | ESP32-C6 | ESP32-C6-WROOM-1 **N8** (8 MB flash) |
| Flash layout | `partitions_0x0_default.dtsi` | `partitions_0x0_default_8M.dtsi`, `CONFIG_ESPTOOLPY_FLASHSIZE_8MB=y` |
| Baseboard PCA9555 (0x25) | Yes | **No** |
| RJ45 / FIX LEDs, USER_BUTTON_0 | Yes (on the expander) | **No** |
| AT24 EEPROM (0x50) | Yes | **No** |

The same as the standard board: UART0 (console), UART1, I2C0, SPI2, the
`chainbus-*` aliases and the 8 HAT slot selects (`ESP32C6_SLOT_CS_GPIOS`:
GPIO0, 1, 2, 3, 11, 10, 9, 8). The pin control file is a copy of the standard
one, so the Basic board's pins can change without affecting the standard board.

Notes:

- Application overlay name: `<app>/boards/konar_mms3_esp32c6_hpcore_basic.overlay`.
  An unqualified `konar_mms3.overlay` applies to every target.
- `CONFIG_BOARD_KONAR_MMS3_ESP32C6_HPCORE` is **not** set on this variant. Code
  that should run on both HP core boards must check
  `CONFIG_BOARD_KONAR_MMS3_ESP32C6_HPCORE_BASIC` too (or `CONFIG_SOC_ESP32C6_HPCORE`).
- Known hardware issue: GPIO8 and GPIO9 (slot 7 and 6 selects) are ESP32-C6
  strapping pins. A HAT that pulls them low at reset can stop the chip from
  booting normally. They need pull-ups on the baseboard.
