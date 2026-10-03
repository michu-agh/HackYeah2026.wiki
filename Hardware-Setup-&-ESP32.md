# Hardware Setup & ESP32 Integration

This page details the physical wiring and firmware configuration required to connect the ESP32 radio module to the gateway.

---

## Required Hardware

* **Master Gateway Node:** ESP32-WROOM-32 or ESP32-S3 development board.
* **Host Gateway:** Raspberry Pi 4/5 or standard x86 Linux server.
* **USB Cable:** Data-capable USB-A to USB-C / Micro-USB cable.

---

## Wiring & Serial Interface

The default communication channel operates over USB Serial (UART0) at a baud rate of **115200**: