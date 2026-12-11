# ESP32-C3 Pure C Bare-Metal Drivers Guide

This guide explains how to use the pure C hardware drivers and bare-metal bring-up files built for the **ESP32-C3** (`RV32IMC` RISC-V) without the Arduino IDE, assuming the driver files live in an `openespc3/` directory.

> **Note:** Register offsets, bit positions, and GPIO Matrix signal indices are written in freestanding C (`volatile uint32_t *` MMIO). Always verify exact register bitfields and signal numbers against your **ESP32-C3 Technical Reference Manual (TRM)** and board schematic before flashing.

---

## 1. Driver Inventory (`openespc3/`)

| Module | Files | Role |
| :--- | :--- | :--- |
| **Watchdogs** | `openespc3/wdt_c3.h`, `wdt_c3.c` | Disable or feed `RTC_WDT` and `TIMG0` `MWDT0` to prevent reset loops |
| **GPIO** | `openespc3/gpio_c3.h`, `gpio_c3.c` | Pin mode, pull-up/down, open-drain, atomic write/toggle/read, masks, and pin IRQs |
| **Hardware Timer** | `openespc3/timer_c3.h`, `timer_c3.c` | `TIMG0` counter, `micros()` / `millis()`, and `delay_us()` / `delay_ms()` |
| **Pin Mux / Matrix** | `openespc3/pin_mux_c3.h`, `pin_mux_c3.c` | Route peripheral inputs/outputs and configure `I2C0` and `SPI2` pins |
| **UART0** | `openespc3/uart0_c3.h`, `uart0_c3.c` | Baud divider setup (`CLKDIV` + fractional), TX FIFO writes, and polled/IRQ RX ring |
| **USB Serial/JTAG** | `openespc3/usb_jtag_c3.h`, `usb_jtag_c3.c` | Native USB console (`GPIO18`/`GPIO19`) with `WR_DONE` flush and optional RX IRQ |
| **SPI2 Master** | `openespc3/spi2_c3.h`, `spi2_c3.c` | Clock divider, SPI modes `0`–`3` (`CPOL`/`CPHA`), bit order, and `W0..W15` transfers |
| **I2C0 Master** | `openespc3/i2c0_c3.h`, `i2c0_c3.c` | SCL/SDA timing, `COMD0..7` command queue, ACK/NACK, and write/read transfers |
| **Network Layer** | `openespc3/network_c3.h`, `network_c3.c` | Wi-Fi MAC/DMA register & state wrapper + BLE HCI H4 encoder, parser, and rings |
| **Startup & Linker** | `openespc3/startup_c3.c`, `esp32c3_baremetal.ld` | `_start` stack/GP init, `.data` copy, `.bss` zeroing, and linker layout |

---

## 2. Bundling `openespc3/` Into a Project (Without a Makefile)

Because the repository does not include a `Makefile`, bundle `openespc3/` into your project by placing the folder alongside your application sources and compiling the `.c` files directly with `-Iopenespc3` and `-T openespc3/esp32c3_baremetal.ld`.
