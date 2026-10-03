# API & WebSocket Reference

Specification for REST endpoints and WebSocket telemetry streams exposed by the CrisisMesh backend gateway.

---

## REST API Endpoints

### 1. Send Transmission Packet
* **URL:** `/api/messages`
* **Method:** `POST`
* **Headers:** `Content-Type: application/json`

#### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | String | Yes | Classification: `ALERT`, `INFO`, `COMMAND`, `SOS` |
| `priority` | Integer | Yes | Level: `1` (Low), `2` (Medium), `3` (Critical) |
| `title` | String | No | Sector tag or title header (Max 32 chars) |
| `message` | String | Yes | Encryption payload text (Max 64 chars) |

```json
{
  "type": "ALERT",
  "priority": 3,
  "title": "SECTOR_12",
  "message": "Grid power offline. Deploy generator."
}
```
{
  "ok": true,
  "id": "TX-94812",
  "status": "QUEUED"
}
```
```
{
  "ok": false,
  "error": "Message payload exceeds 64 characters limit"
}

```
### 2. Get Gateway Status
* **URL:** `/api/status`
* **Method:** `GET`

#### Response (200 OK)
```json
{
  "serialConnected": true,
  "serialDevice": "/dev/ttyUSB0",
  "baudRate": 115200,
  "activeNodes": 4,
  "uptime": 86400
}
```
---

## WebSocket Telemetry Feed

* **URL:** `ws://<gateway-ip>:<port>/ws`
* **Protocol:** Standard WebSockets

Upon connecting to the gateway, the backend streams raw UART serial signals and radio ACK telemetry events in real time.

### Inbound Stream Event Schemas

#### Event A: Hardware Packet ACK
Received when a remote mesh node confirms packet delivery:

```json
{
  "type": "ACK",
  "packetId": "TX-94812",
  "nodeId": "NODE_02",
  "rssi": -72,
  "receivedAt": 1718000120000
}
```

#### Event B: Raw Telemetry Line
Received when unparsed serial output is emitted by the ESP32:

```json
{
  "type": "RAW_SERIAL",
  "line": "[RF_MESH] Node 03 linked on 2.4GHz channel 6",
  "receivedAt": 1718000125000
}
```