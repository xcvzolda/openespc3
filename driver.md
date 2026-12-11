# ESP32-C3 Pure C Bare-Metal Drivers Reference

This reference documents the pure C hardware drivers and startup files for the **ESP32-C3** (`RV32IMC` RISC-V) when all files live together in one flat working directory without a `Makefile` or the Arduino IDE.

Every example below matches the exact types, constants, headers, and function signatures so you do not hit missing-header, wrong-flag, or signature-mismatch compile errors.

> **Hardware & TRM Note:** Drivers write directly to memory-mapped I/O registers (`volatile uint32_t *`). Confirm exact register offsets, bit indices, and GPIO Matrix signal IDs against your **ESP32-C3 Technical Reference Manual (TRM)** and board schematic before flashing.

---

## Exact Compile & Flash Commands (No Guesswork)

### Required Compiler Flags
* **Architecture & ABI:** `-march=rv32imc_zicsr_zifencei -mabi=ilp32` matches the ESP32-C3 `RV32IMC` core and enables CSR / fence instructions required by bare-metal RISC-V code.
* **Freestanding runtime:** `-ffreestanding -fno-builtin -fno-common -nostdlib` prevents GCC from assuming `libc` or injecting builtin calls that fail to link without a C library.
* **Include path & linker script:** `-I.` resolves local headers from the flat directory; `-T esp32c3_baremetal.ld` sets memory regions (`iram_seg`, `dram_seg`), entry point `_start`, and section symbols.
* **Strict warnings:** `-Wall -Wextra -Werror` is clean when unused parameters are cast with `(void)param;` and every header needed for a type/function is explicitly `#include`d.

```sh
riscv32-esp-elf-gcc \
  -march=rv32imc_zicsr_zifencei \
  -mabi=ilp32 \
  -O2 \
  -Wall -Wextra -Werror \
  -ffreestanding \
  -fno-builtin \
  -fno-common \
  -fdata-sections \
  -ffunction-sections \
  -I. \
  -nostdlib \
  -Wl,--gc-sections \
  -T esp32c3_baremetal.ld \
  startup_c3.c \
  main.c \
  wdt_c3.c \
  gpio_c3.c \
  timer_c3.c \
  pin_mux_c3.c \
  uart0_c3.c \
  usb_jtag_c3.c \
  spi2_c3.c \
  i2c0_c3.c \
  network_c3.c \
  -o firmware.elf

esptool --chip esp32c3 elf2image \
  --flash-mode dio \
  --flash-freq 80m \
  --flash-size 4MB \
  -o firmware.bin \
  firmware.elf

esptool --chip esp32c3 --port /dev/ttyACM0 --baud 921600 \
  write-flash 0x10000 firmware.bin

```

---

## Startup & Linker (`esp32c3_baremetal.ld` & `startup_c3.c`)

### How It Works

* `esp32c3_baremetal.ld` defines `iram_seg` and `dram_seg`, places code in `.text`, LMA-to-VMA initialized data in `.data`, zero-initialized globals in `.bss`, and stack space in `.stack`.
* `startup_c3.c` defines `_start` in `.text.entry` (no standard C prologue/epilogue): loads `__global_pointer$` into `gp`, sets `sp` to `_stack_top` aligned to 16 bytes, calls `c3_runtime_init()`, calls `main()`, and executes `wfi` in a loop if `main()` ever returns.
* `c3_runtime_init()` copies bytes from `_data_load_start` to `_data_start` (`_data_end - _data_start` bytes) and zeroes `_bss_start` (`_bss_end - _bss_start` bytes).
* **Rule:** Declare linker symbols as arrays (`extern uint8_t _stack_top[];`), not scalar variables, and take `(uintptr_t)_stack_top` so the compiler does not dereference the symbol address as a pointer.

```c
#include <stdint.h>

extern uint8_t _stack_top[];
extern uint8_t _heap_start[];

void startup_symbols_example(void) {
    uintptr_t top  = (uintptr_t)_stack_top;
    uintptr_t heap = (uintptr_t)_heap_start;
    (void)top;
    (void)heap;
}

```

---

## Watchdogs (`wdt_c3.h` & `wdt_c3.c`)

### How It Works

* Protects both `RTC_CNTL` (`RTC_WDT`) and `TIMG0` (`MWDT0`) behind write-protection unlock key `0x50D83AA1u` before changing enable/config/feed registers, then clears the unlock key afterward.
* **Rule:** Call `wdt_c3_disable_all()` first in `main()` before long loops or delays; call `*_feed()` periodically once `*_enable_reset(uint32_t stage0_ticks)` is active.

```c
#include <stdint.h>
#include "wdt_c3.h"

void wdt_example(void) {
    wdt_c3_disable_all();

    rtc_wdt_c3_enable_reset(1000000u);
    mwdt0_c3_enable_reset(1000000u);

    rtc_wdt_c3_feed();
    mwdt0_c3_feed();
}

```

---

## GPIO (`gpio_c3.h` & `gpio_c3.c`)

### How It Works

* Handles pins `0`..`21` (`uint32_t pin`) using `gpio_c3_mode_t` (`GPIO_MODE_DISABLE`, `GPIO_MODE_INPUT`, `GPIO_MODE_OUTPUT`, `GPIO_MODE_OUTPUT_OD`, `GPIO_MODE_INPUT_OUTPUT`, `GPIO_MODE_INPUT_OUTPUT_OD`), `gpio_c3_pull_t` (`GPIO_PULL_NONE`, `GPIO_PULL_UP`, `GPIO_PULL_DOWN`, `GPIO_PULL_UP_DOWN`), and `gpio_c3_intr_t` (`GPIO_INTR_DISABLE`, `GPIO_INTR_POSEDGE`, `GPIO_INTR_NEGEDGE`, `GPIO_INTR_ANYEDGE`, `GPIO_INTR_LOW_LEVEL`, `GPIO_INTR_HIGH_LEVEL`).
* `gpio_c3_write()` and `gpio_c3_toggle()` use atomic set/clear registers (`W1TS` / `W1TC`), avoiding read-modify-write races on output registers.
* `gpio_c3_set_intr(uint32_t pin, gpio_c3_intr_t intr_type, gpio_c3_isr_fn cb, void *arg)` registers a `void (*gpio_c3_isr_fn)(uint32_t pin, void *arg)` callback; your RISC-V interrupt handler must call `gpio_c3_irq_handler()` to dispatch and clear pending pin status.

```c
#include <stdbool.h>
#include <stdint.h>
#include "gpio_c3.h"

static void on_button_edge(uint32_t pin, void *arg) {
    (void)pin;
    (void)arg;
    gpio_c3_toggle(3u);
}

void gpio_example(void) {
    gpio_c3_config(3u, GPIO_MODE_OUTPUT, GPIO_PULL_NONE);
    gpio_c3_write(3u, true);

    gpio_c3_config(9u, GPIO_MODE_INPUT, GPIO_PULL_UP);
    gpio_c3_set_intr(9u, GPIO_INTR_NEGEDGE, on_button_edge, 0);

    bool level = gpio_c3_read(9u);
    uint32_t mask = gpio_c3_read_mask();
    gpio_c3_write_mask(1u << 3u, 0u);
    (void)level;
    (void)mask;
}

```

---

## Hardware Timer (`timer_c3.h` & `timer_c3.c`)

### How It Works

* `timer0_c3_init_us(uint32_t src_clk_hz)` sets up `TIMG0` timer 0 with a divider derived from `src_clk_hz` so each tick equals `1 us`.
* `timer0_c3_read_raw()` triggers an atomic counter latch before reading low and high 32-bit halves so the 54-bit counter does not tear mid-read.
* `timer0_c3_micros()` and `timer0_c3_millis()` return `uint64_t`; `delay_us(uint64_t us)` and `delay_ms(uint32_t ms)` poll elapsed `timer0_c3_micros()` until the target interval completes.
* **Rule:** Always call `timer0_c3_init_us(...)` before calling `timer0_c3_micros()`, `timer0_c3_millis()`, `delay_us()`, or `delay_ms()`.

```c
#include <stdint.h>
#include "timer_c3.h"

void timer_example(void) {
    timer0_c3_init_us(80000000u);

    uint64_t t0 = timer0_c3_micros();
    delay_us(250u);
    delay_ms(100u);

    uint64_t elapsed_us = timer0_c3_micros() - t0;
    uint64_t now_ms     = timer0_c3_millis();
    (void)elapsed_us;
    (void)now_ms;
}

```

---

## Pin Mux & GPIO Matrix (`pin_mux_c3.h` & `pin_mux_c3.c`)

### How It Works

* Configures `IO_MUX` function selection, pull resistors, and input/output enable bits alongside GPIO Matrix input/output signal routing (`c3_matrix_sig_t`).
* Pass `PIN_MUX_C3_NONE` for optional pins you do not route through the matrix (such as `cs0_pin` when toggling chip select via `gpio_c3_write()`).
* **Rule:** Avoid routing user signals onto pins reserved by your module's flash/PSRAM (`GPIO12`–`GPIO17`), and keep strapping pins (`GPIO2`, `GPIO8`, `GPIO9`) in valid boot states during reset.

```c
#include "pin_mux_c3.h"

void pin_mux_example(void) {
    c3_i2c0_pins_t i2c_pins = {
        .sda_pin = 4u,
        .scl_pin = 5u,
        .pull_up = true
    };
    pin_mux_c3_config_i2c0(&i2c_pins);

    c3_spi2_pins_t spi_pins = {
        .sclk_pin     = 6u,
        .mosi_pin     = 7u,
        .miso_pin     = 2u,
        .cs0_pin      = PIN_MUX_C3_NONE,
        .pull_up_miso = false
    };
    pin_mux_c3_config_spi2(&spi_pins);
}

```

---

## UART0 & USB Serial/JTAG (`uart0_c3.h`/`c` & `usb_jtag_c3.h`/`c`)

### How It Works

* `uart0_c3_init(uint32_t src_clk_hz, uint32_t baud)` programs the integer and fractional baud divider for `UART0`; `uart0_c3_putc(char c)`, `uart0_c3_write(const void *data, size_t len)`, and `uart0_c3_puts(const char *s)` push to the TX FIFO; `uart0_c3_enable_rx_irq(bool enable)` and `uart0_c3_irq_handler()` move RX FIFO bytes into a software ring buffer read via `uart0_c3_rx_available()`, `uart0_c3_getc()`, and `uart0_c3_read(void *dst, size_t max_len)`.
* `usb_jtag_c3_init()` initializes the native USB Serial/JTAG peripheral (`GPIO18`/`GPIO19`).
* **Rule for `usb_jtag_c3`:** `usb_jtag_c3_puts()` flushes automatically, but `usb_jtag_c3_putc()` and `usb_jtag_c3_write()` fill the TX endpoint buffer and require `usb_jtag_c3_flush()` (`WR_DONE`) to commit the packet to the host.

```c
#include <stdint.h>
#include <stddef.h>
#include "uart0_c3.h"
#include "usb_jtag_c3.h"

void console_example(void) {
    uart0_c3_init(80000000u, 115200u);
    uart0_c3_puts("UART0 online\r\n");
    uart0_c3_enable_rx_irq(true);

    usb_jtag_c3_init();
    usb_jtag_c3_puts("USB Serial/JTAG online\r\n");
    usb_jtag_c3_putc('#');
    usb_jtag_c3_flush();

    uint8_t buf[16];
    if (uart0_c3_rx_available() > 0u) {
        size_t n = uart0_c3_read(buf, sizeof(buf));
        uart0_c3_write(buf, n);
    }
}

```

---

## SPI2 Master & I2C0 Master (`spi2_c3.h`/`c` & `i2c0_c3.h`/`c`)

### How It Works

* **SPI2 (`spi2_c3.h`):** `spi2_c3_init(const spi2_c3_config_t *cfg)` configures clock divider (`apb_clk_hz`, `sclk_hz`), `spi2_c3_mode_t` (`SPI2_MODE_0`..`SPI2_MODE_3`), and bit order (`lsb_first`). `spi2_c3_transfer(const uint8_t *tx, uint8_t *rx, size_t len)` accepts `NULL` (`0`) for `tx` (sends `0xFF`/`0x00` dummy bytes) or `rx` (discards incoming bytes) and automatically splits transfers larger than the 64-byte hardware FIFO into chunks. Chip select (`CS`) is toggled via `gpio_c3_write()` around `spi2_c3_transfer()`.
* **I2C0 (`i2c0_c3.h`):** `i2c0_c3_init(const i2c0_c3_config_t *cfg)` sets SCL timing and timeout (`timeout_sp`). `i2c0_c3_write`, `i2c0_c3_read`, and `i2c0_c3_write_read` build command sequences in `COMD0..7` (START, 7-bit address + R/W bit, data bytes with `ACK` on intermediate reads and `NACK` on the final read byte, and STOP) and return `0` (`I2C0_OK`) or a negative `i2c0_status_t` error code (`I2C0_ERR_ARG`, `I2C0_ERR_NACK`, `I2C0_ERR_TIMEOUT`, `I2C0_ERR_BUF_SIZE`).

```c
#include <stdint.h>
#include "spi2_c3.h"
#include "i2c0_c3.h"
#include "gpio_c3.h"

void bus_example(void) {
    gpio_c3_config(10u, GPIO_MODE_OUTPUT, GPIO_PULL_NONE);
    gpio_c3_write(10u, true);

    spi2_c3_config_t spi_cfg = {
        .apb_clk_hz = 80000000u,
        .sclk_hz    = 1000000u,
        .mode       = SPI2_MODE_0,
        .lsb_first  = false
    };
    spi2_c3_init(&spi_cfg);

    const uint8_t tx[2] = { 0x9Fu, 0x00u };
    uint8_t rx[2] = { 0u };
    gpio_c3_write(10u, false);
    spi2_c3_transfer(tx, rx, sizeof(tx));
    gpio_c3_write(10u, true);

    i2c0_c3_config_t i2c_cfg = {
        .src_clk_hz = 40000000u,
        .scl_hz     = 100000u,
        .timeout_sp = 0x1FFFFu
    };
    i2c0_c3_init(&i2c_cfg);

    uint8_t reg = 0x75u;
    uint8_t val = 0u;
    int rc = i2c0_c3_write_read(0x68u, &reg, 1u, &val, 1u, 1000000u);
    (void)rx;
    (void)val;
    (void)rc;
}

```

---

## Network Layer (`network_c3.h` & `network_c3.c`)

### How It Works

* **Wi-Fi side:** `net_c3_init(mac, backends)` programs the 6-byte MAC address into the Wi-Fi MAC registers and binds optional `net_c3_backends_t` callbacks (`wifi_tx_fn`, `hci_tx_fn`). `net_c3_wifi_set_power(bool powered_up)` toggles Wi-Fi MAC power state (`NET_WIFI_STATE_DOWN` <-> `NET_WIFI_STATE_STANDBY`), `net_c3_wifi_set_rx_dma()` sets the RX descriptor ring head, and `net_c3_wifi_send_desc()` dispatches a `net_wifi_dma_desc_t` via `wifi_tx_fn` if provided or triggers the TX DMA register directly. Because full 802.11 RF calibration, PHY tables, and WPA/association state machines are not implemented in bare MMIO alone, bind a real MAC/PHY/RF backend for live RF traffic.
* **BLE HCI side:** `net_c3_ble_queue_cmd()` and `net_c3_ble_queue_acl()` push `net_hci_frame_t` items into the outbound ring (`16` slots). `net_c3_poll()` clears pending Wi-Fi MAC IRQ status and encodes queued outbound HCI frames into H4 wire format (`0x01` CMD, `0x02` ACL, `0x04` EVT) via `net_c3_ble_encode_h4()`, passing them to `hci_tx_fn(h4_bytes, h4_len, hci_tx_arg)`. Feed incoming controller bytes one at a time via `net_c3_ble_feed_rx_byte(uint8_t byte)` and drain parsed event frames with `net_c3_ble_pop_event(&evt)`.

```c
#include <stdint.h>
#include <stddef.h>
#include "network_c3.h"
#include "usb_jtag_c3.h"

static int hci_tx_hook(const uint8_t *h4_bytes, size_t h4_len, void *arg) {
    (void)arg;
    usb_jtag_c3_write(h4_bytes, h4_len);
    usb_jtag_c3_flush();
    return (int)h4_len;
}

static void wifi_rx_hook(const uint8_t *frame, size_t len, void *arg) {
    (void)frame;
    (void)len;
    (void)arg;
}

void network_example(void) {
    const uint8_t mac[NET_C3_MAC_LEN] = { 0x02u, 0x00u, 0x00u, 0x11u, 0x22u, 0x33u };
    net_c3_backends_t backends = {
        .wifi_tx_fn  = 0,
        .wifi_tx_arg = 0,
        .hci_tx_fn   = hci_tx_hook,
        .hci_tx_arg  = 0
    };

    net_c3_init(mac, &backends);
    net_c3_wifi_set_power(true);
    net_c3_ble_queue_cmd(0x0C03u, 0, 0u);
    net_c3_poll(wifi_rx_hook, 0);

    net_hci_frame_t evt;
    while (net_c3_ble_pop_event(&evt)) {
        (void)evt;
    }
}

```

```


```
