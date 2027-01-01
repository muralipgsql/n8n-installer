# n8n Installer for Ubuntu 24.04

Automated installation script for self-hosted n8n workflow automation on Ubuntu 24.04 LTS.

This script installs n8n using Node.js 22 and npm, configures a dedicated Linux service account, creates a systemd service and verifies that n8n is running.

It supports custom n8n versions and listening ports. Re-running the installer allows in-place upgrades and port changes while preserving existing workflow data and the encryption key.

## Features

- Automated n8n installation using npm.
- Node.js 22 installation when required.
- Latest or specific n8n version selection.
- Custom HTTP listening port.
- Dedicated Linux system user (`n8n`).
- Automatic encryption key generation.
- Persistent configuration and encryption key.
- systemd service creation.
- Automatic service startup on boot.
- Automatic service restart on failure.
- Installation health verification.
- Asia/Kolkata timezone configuration.
- Supports installation upgrades and reconfiguration.

## Requirements

| Component | Requirement |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Node.js | 22.x |
| npm | Installed with Node.js |
| Permissions | Root / sudo |
| Internet | Required |
| Default Port | 5678 |

## Repository Structure

```text
n8n-installer/
├── README.md
├── install-n8n.sh
└── LICENSE
```

## 1. Installation

Download the installation script:

```bash
wget https://raw.githubusercontent.com/YOUR_USERNAME/n8n-installer/main/install-n8n.sh
```

Run the installer:

```bash
sudo bash install-n8n.sh
```

The installer automatically:

1. Checks root permissions and operating system.
2. Validates the listening port.
3. Checks APT/DPKG health.
4. Installs required dependencies.
5. Installs Node.js 22 if required.
6. Resolves the requested n8n version.
7. Installs n8n globally using npm.
8. Creates a dedicated Linux user.
9. Creates the n8n data directory.
10. Generates an encryption key if one does not already exist.
11. Creates the environment configuration.
12. Creates and enables the systemd service.
13. Starts n8n.
14. Verifies the health endpoint.

## 2. Installation Options

### Install Latest Version

```bash
sudo bash install-n8n.sh
```

### Install Specific Version

```bash
sudo bash install-n8n.sh --version 1.76.1
```

Short option:

```bash
sudo bash install-n8n.sh -v 1.76.1
```

### Change Default Port

```bash
sudo bash install-n8n.sh --port 5679
```

Short option:

```bash
sudo bash install-n8n.sh -p 5679
```

### Specify Version and Port

```bash
sudo bash install-n8n.sh --version 1.76.1 --port 5679
```

### Environment Variables

You can also specify the version and port using environment variables:

```bash
sudo N8N_INSTALL_VERSION=1.76.1 N8N_INSTALL_PORT=5678 bash install-n8n.sh
```

### Help

```bash
sudo bash install-n8n.sh --help
```

## 3. Access n8n

Default URL:

```text
http://SERVER-IP:5678
```

On the first visit, create your n8n owner account through the web interface.

## 4. Installation Paths

| Path | Description |
|---|---|
| `/var/lib/n8n/` | n8n home directory |
| `/var/lib/n8n/.n8n/` | n8n application data |
| `/etc/n8n.env` | Environment configuration |
| `/etc/systemd/system/n8n.service` | systemd service |

## 5. Service Management

Check service status:

```bash
systemctl status n8n
```

Start:

```bash
systemctl start n8n
```

Stop:

```bash
systemctl stop n8n
```

Restart:

```bash
systemctl restart n8n
```

Enable automatic startup:

```bash
systemctl enable n8n
```

View live logs:

```bash
journalctl -u n8n -f
```

View recent logs:

```bash
journalctl -u n8n -n 100 --no-pager
```

## 6. Configuration

Environment configuration:

```bash
vim /etc/n8n.env
```

Default configuration:

```ini
N8N_PORT=5678
N8N_HOST=0.0.0.0
N8N_ENCRYPTION_KEY=YOUR_GENERATED_KEY
N8N_SECURE_COOKIE=false
N8N_DIAGNOSTICS_ENABLED=false
N8N_RUNNERS_ENABLED=true
GENERIC_TIMEZONE=Asia/Kolkata
TZ=Asia/Kolkata
```

After changing configuration:

```bash
systemctl restart n8n
```

**Important:** Back up `/etc/n8n.env` securely. The encryption key is essential for decrypting stored credentials.

## 7. Upgrade n8n

Run the installer again with the required version:

```bash
sudo bash install-n8n.sh --version 2.x.x
```

The installer stops the service, installs the selected npm version and restarts n8n.

Existing data and the encryption key are retained.

Always take a backup before upgrading production installations.

## 8. HTTPS and Reverse Proxy

For production deployment, configure HTTPS using Nginx, Apache or another reverse proxy.

Set the appropriate environment variables in `/etc/n8n.env`:

```ini
N8N_PROTOCOL=https
N8N_SECURE_COOKIE=true
WEBHOOK_URL=https://your-domain/
```

For reverse-proxy deployments, configure the trusted proxy settings appropriately.

Restart:

```bash
systemctl restart n8n
```

Do not expose the HTTP service directly to the public internet without appropriate security controls.

## 9. Security Recommendations

- Use HTTPS in production.
- Protect the n8n owner account.
- Keep the encryption key backed up securely.
- Restrict access to port 5678.
- Use a reverse proxy for public access.
- Back up the n8n data directory.
- Test upgrades before production deployment.
- Monitor service logs.
- Use supported n8n and Node.js versions.

## 10. Disclaimer

This script automates the initial installation and systemd configuration of n8n.

It does not automatically configure HTTPS, a reverse proxy, firewall rules, external databases, high availability or production backup scheduling.

Review the script before using it on production servers.

## License

MIT License (if distributed under the MIT License).

---

**Project:** n8n Installer

**Platform:** Ubuntu 24.04 LTS

**Installation Method:** Node.js + npm + systemd

**Purpose:** Self-hosted workflow automation
