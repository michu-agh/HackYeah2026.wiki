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
```
+-------------------+                   +-------------------+
|   Raspberry Pi    |                   |   ESP32 Gateway   |
|   (Host System)   |                   |   (Radio Node)    |
|                   |                   |                   |
| USB Port (/dev/..)| <===============> | USB-C / Micro USB |
+-------------------+    Serial Cable   +-------------------+
```
### Serial Port Parameters

| Parameter | Operational Value |
| :--- | :--- |
| **Baud Rate** | 115200 bps |
| **Data Bits** | 8 |
| **Parity** | None |
| **Stop Bits** | 1 |
| **Flow Control** | None |
| **Default Port (Linux)** | `/dev/ttyUSB0` or `/dev/ttyACM0` |

---

## ESP32 Firmware Protocol

The ESP32 communicates with the backend gateway using newline-delimited JSON messages (`\n`).

### 1. Outbound Frame (Host Gateway -> ESP32)

Sent from the Web UI through the backend to the ESP32 for RF transmission:

```json
{
  "type": "ALERT",
  "priority": 3,
  "title": "SECTOR_4",
  "message": "EVACUATE AREA IMMEDIATELY"
}
