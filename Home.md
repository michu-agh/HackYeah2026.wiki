# CrisisMesh — Tactical Mesh Radio System

Welcome to the official documentation for **CrisisMesh**, a low-power, resilient emergency communication system designed to relay tactical messages over decentralized mesh networks (ESP32 / LoRa / 2.4GHz) when traditional infrastructure fails.

---

## System Overview

CrisisMesh acts as an emergency gateway bridging a web-based tactical control dashboard with local mesh nodes over Serial/UART connections.

### Key Features
* **Zero-Infrastructure Messaging:** Relays packets over encrypted radio mesh channels.
* **Tactical Control Panel:** High-contrast, dark-mode Glassmorphism web UI built for operational visibility.
* **Hardware Telemetry:** Real-time monitoring of Serial port state, packet TX counts, and ACK receipts via WebSockets.
* **Strict Frame Limits:** Designed for low-bandwidth environments with automated character limit counters (64 bytes/payload).
* **Hardware Security:** Built-in hardware abstraction for AES-128-GCM encrypted broadcasts.

---

## Quick Links

* [[Architecture & Data Flow]] — Technical breakdown of the gateway and packet structure.
* [[Hardware Setup & ESP32]] — Flashing instructions and pinout configuration.
* [[API & WebSocket Reference]] — REST endpoints and real-time event schemas.
* [[Deployment Guide]] — Running CrisisMesh on Raspberry Pi and Linux gateways.