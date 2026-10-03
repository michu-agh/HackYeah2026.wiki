# Deployment Guide

This guide covers the deployment of the CrisisMesh gateway software on Linux system environments, such as Raspberry Pi OS or Ubuntu Server, including systemd service configurations for production resilience.

---

## Prerequisites

Ensure the target system meets the following minimal requirements:

* **OS:** Raspberry Pi OS (64-bit), Debian 12, or Ubuntu 22.04 LTS
* **Runtime:** Node.js v18.x or higher
* **Permissions:** User must have access to dialout / USB serial interfaces (`/dev/ttyUSB*` or `/dev/ttyACM*`)

---

## 1. System Preparation & Dependencies

Update the host system packages and install required tools:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git build-essential curl
Ensure Node.js LTS is installed:
```
curl -fsSL [https://deb.nodesource.com/setup_20.x](https://deb.nodesource.com/setup_20.x) | sudo -E bash -
sudo apt install -y nodejs
```
Verify installation:
```
node -v
npm -v
```
## 2. Serial Port Permissions

Add the execution user (e.g., `pi`) to the `dialout` group to allow serial access without root privileges:

```bash
sudo usermod -a -G dialout $USER
```

*Note: You must log out and log back in for group membership changes to take effect.*

---

## 3. Application Installation

Clone the repository and install dependencies:

```bash
git clone [https://github.com/YourUsername/CrisisMesh.git](https://github.com/YourUsername/CrisisMesh.git)
cd CrisisMesh
npm install --production
```

Test manually before creating a daemon service:

```bash
npm start
```

---

## 4. Production Daemon Setup (systemd)

To ensure CrisisMesh starts automatically on system boot and restarts on failure, configure a `systemd` service.

Create the service unit file:

```bash
sudo nano /etc/systemd/system/crisismesh.service
```

Paste the following configuration (adjust paths and user as necessary):

```ini
[Unit]
Description=CrisisMesh Gateway Daemon
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/CrisisMesh
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production
Environment=PORT=80

# Security Sandboxing
ProtectSystem=full
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

---

## 5. Service Activation & Operations

Reload `systemd` to pick up the new unit configuration:

```bash
sudo systemctl daemon-reload
```

Enable auto-start on system boot:

```bash
sudo systemctl enable crisismesh
```

Start the service:

```bash
sudo systemctl start crisismesh
```

### Operational Commands

| Action | Command |
| :--- | :--- |
| **Check Status** | `sudo systemctl status crisismesh` |
| **Stop Daemon** | `sudo systemctl stop crisismesh` |
| **Restart Daemon** | `sudo systemctl restart crisismesh` |
| **View Real-Time Logs** | `sudo journalctl -u crisismesh -f` |