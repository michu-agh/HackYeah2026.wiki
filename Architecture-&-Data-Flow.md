# Architecture & Data Flow

CrisisMesh relies on a multi-tier model separating the user presentation layer from the physical radio frequency transmission.

---

## Component Topology
```
+------------------------+      HTTP / WS      +------------------------+
|                        |  -----------------> |                        |
|   Web Control Panel    |                     |   Node.js / Python     |
|   (Browser / UI)       | <------------------ |   Gateway Service      |
+------------------------+                     +------------------------+
|
UART / Serial
v
+------------------------+        2.4GHz /     +------------------------+
|  Remote Mesh Nodes     | <------------------ |   ESP32 Radio Node     |
|  (Recv / Relay)        |      RF Packet      |   (Master Gateway)     |
+------------------------+                     +------------------------+
```
---

## Packet Structure

Messages sent through the UI are parsed into standard binary or structured JSON frames before transmission over UART:

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Unique packet tracking identifier (`TX-XXXXX`) |
| `type` | String | Packet classification (`ALERT`, `INFO`, `COMMAND`, `SOS`) |
| `priority` | Integer | Severity level (`1` = Low, `2` = Medium, `3` = High) |
| `title` | String | Header / Sector Tag (Max 32 chars) |
| `message` | String | Encrypted text payload (Max 64 chars) |
| `timestamp` | Unix MS | Time of packet generation |

---

## Transmission Lifecycle

1. **Payload Composition:** The operator enters the payload in the Web UI.
2. **Payload Parsing:** The Web UI validates character constraints (<= 64 chars) and posts to `/api/messages`.
3. **Serial Pass-Through:** The backend gateway forwards the structured packet down the Serial interface to the connected ESP32.
4. **Radio Broadcast:** ESP32 encrypts the frame and transmits it over the mesh radio layer.
5. **Telemetry Feedback:** Received ACKs or raw serial signals are piped back to the browser via WebSockets in real time.