# Technical Documentation: MCP Server Infrastructure Setup

**Document Version:** 1.0
**Last Updated:** 2025-11-14
**Author:** System Administrator
**Environment:** Ubuntu Linux 20.04+ with Claude Desktop (macOS Client)

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Linux MCP Server Setup](#linux-mcp-server-setup)
4. [Junos MCP Server Setup](#junos-mcp-server-setup)
5. [Claude Desktop Client Configuration](#claude-desktop-client-configuration)
6. [Security Considerations](#security-considerations)
7. [Troubleshooting](#troubleshooting)
8. [References](#references)

---

## Overview

### What is MCP (Model Context Protocol)?

The Model Context Protocol (MCP) is an open protocol that standardizes how applications provide context to Large Language Models (LLMs). MCP enables secure, controlled interactions between AI assistants and external systems, tools, and data sources.

### Infrastructure Summary

This documentation covers the deployment of two MCP servers on an Ubuntu Linux host (192.168.1.127):

1. **Linux MCP Server** - Provides remote Linux command execution capabilities
2. **Junos MCP Server** - Enables management and configuration of Juniper Networks devices

Both servers are accessed remotely from Claude Desktop running on a macOS client via SSH-tunneled stdio transport.

### Key Components

- **MCP Servers:** Backend services running on Ubuntu Linux (192.168.1.127)
- **MCP Client:** Claude Desktop application running on macOS
- **Transport:** SSH with stdio protocol
- **Authentication:** SSH key-based authentication
- **Target Devices:**
  - Linux host itself (192.168.1.127)
  - Juniper vSRX firewall (192.168.122.11)

---

## Architecture

### Network Topology

```
┌─────────────────────────────────────────────────────────────────┐
│                        macOS Workstation                        │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │              Claude Desktop (MCP Client)                  │ │
│  │                                                           │ │
│  │  Configuration:                                           │ │
│  │  ~/Library/Application Support/Claude/                    │ │
│  │      claude_desktop_config.json                           │ │
│  └───────────────┬───────────────────────┬───────────────────┘ │
│                  │                       │                     │
│                  │ SSH                   │ SSH                 │
│                  │ Port 22               │ Port 22             │
└──────────────────┼───────────────────────┼─────────────────────┘
                   │                       │
                   │                       │
                   ▼                       ▼
┌──────────────────────────────────────────────────────────────────┐
│           Ubuntu Linux Server (192.168.1.127)                    │
│                                                                  │
│  ┌────────────────────────┐    ┌─────────────────────────────┐  │
│  │  Linux MCP Server      │    │  Junos MCP Server           │  │
│  │                        │    │                             │  │
│  │  Location:             │    │  Location:                  │  │
│  │  /home/fahad/          │    │  /home/fahad/               │  │
│  │    linux-mcp-server/   │    │    junos-mcp-server/        │  │
│  │                        │    │                             │  │
│  │  Script:               │    │  Script:                    │  │
│  │  linux-mcp-server.py   │    │  jmcp.py                    │  │
│  │                        │    │                             │  │
│  │  Target: localhost     │    │  Target: devices.json       │  │
│  │  Auth: SSH key         │    │                             │  │
│  └────────────────────────┘    └───────────┬─────────────────┘  │
│                                             │                    │
└─────────────────────────────────────────────┼────────────────────┘
                                              │
                                              │ SSH
                                              │ Port 22
                                              ▼
                                  ┌───────────────────────┐
                                  │  Juniper vSRX         │
                                  │  192.168.122.11       │
                                  │  Username: root       │
                                  │  Auth: Password       │
                                  └───────────────────────┘
```

### Communication Flow

1. **Claude Desktop → Ubuntu Server:** SSH tunnel established using key-based authentication
2. **SSH → MCP Server:** Commands executed via stdio transport over SSH
3. **MCP Server → Target System:**
   - Linux MCP: Executes commands on local system via paramiko
   - Junos MCP: Connects to vSRX via SSH/NETCONF

---

## Linux MCP Server Setup

### Purpose

The Linux MCP Server enables Claude Desktop to execute Linux commands remotely on the Ubuntu host. This provides capabilities for:

- System administration tasks
- File operations (read, write, append)
- Directory listing and navigation
- System information gathering
- Process management

### Prerequisites

- Ubuntu Linux 20.04 or later
- Python 3.10+
- SSH server (OpenSSH) running
- Root or sudo access

### Installation Steps

#### 1. Repository Setup

```bash
# Navigate to installation directory
cd /home/fahad

# Clone or create the linux-mcp-server directory
# In this case, files were already present
cd linux-mcp-server

# Verify directory structure
ls -la
# Expected files:
# - linux-mcp-server.py (main server script)
# - requirements.txt (Python dependencies)
# - .env (environment configuration)
# - README.md (documentation)
```

#### 2. Python Environment Setup

```bash
# Verify Python version (3.10+ required)
python3 --version
# Output: Python 3.10.12

# Locate Python executable
which python3
# Output: /usr/bin/python3
```

#### 3. Install Dependencies

```bash
# Install required Python packages
pip3 install -r requirements.txt

# Key dependencies installed:
# - mcp==1.13.1 (Model Context Protocol library)
# - paramiko==4.0.0 (SSH client library)
# - python-dotenv==1.1.1 (environment variable management)
# - pydantic==2.11.7 (data validation)
# - Additional supporting libraries
```

#### 4. Environment Configuration

Create and configure the `.env` file:

```bash
# File location: /home/fahad/linux-mcp-server/.env

# Required settings
LINUX_HOST=192.168.1.127
LINUX_USERNAME=root

# Authentication: SSH key (recommended)
LINUX_SSH_KEY_PATH=/root/.ssh/id_rsa

# Optional: Password authentication (less secure)
LINUX_PASSWORD=root1234

# Connection settings
LINUX_TIMEOUT=30
LOG_LEVEL=INFO

# Safety settings
LINUX_ENABLE_WARNINGS=true
LINUX_BLOCK_CRITICAL=false
LINUX_REQUIRE_CONFIRMATION=true
```

**Configuration Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `LINUX_HOST` | string | required | Target host IP or hostname |
| `LINUX_USERNAME` | string | required | SSH username |
| `LINUX_SSH_KEY_PATH` | string | optional | Path to SSH private key (recommended) |
| `LINUX_PASSWORD` | string | optional | SSH password (use for testing only) |
| `LINUX_PORT` | integer | 22 | SSH port |
| `LINUX_TIMEOUT` | integer | 30 | Command timeout in seconds |
| `LOG_LEVEL` | string | INFO | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `LINUX_ENABLE_WARNINGS` | boolean | true | Show command safety warnings |
| `LINUX_BLOCK_CRITICAL` | boolean | false | Completely block critical commands |
| `LINUX_REQUIRE_CONFIRMATION` | boolean | true | Require confirmation for dangerous commands |

#### 5. SSH Key Setup

```bash
# Check if SSH key exists
ls -la /root/.ssh/id_rsa

# If key exists, add public key to authorized_keys
cat /root/.ssh/id_rsa.pub >> /root/.ssh/authorized_keys

# Set correct permissions
chmod 600 /root/.ssh/authorized_keys
chmod 700 /root/.ssh

# Test SSH connectivity
ssh -i /root/.ssh/id_rsa root@192.168.1.127 "echo 'SSH test successful'"
```

#### 6. Verify SSH Server

```bash
# Check if SSH server is running
systemctl status sshd

# Check SSH port binding
ss -tlnp | grep :22
# Expected output:
# LISTEN 0  128  0.0.0.0:22  0.0.0.0:*  users:(("sshd",pid=1116,fd=4))
```

#### 7. Test Server Startup

```bash
# Test the server starts without errors
cd /home/fahad/linux-mcp-server
timeout 3 python3 linux-mcp-server.py

# No errors = successful startup
# Server runs in stdio mode, waiting for MCP client input
```

### Available Tools

The Linux MCP Server exposes four main tools:

#### 1. execute_command

Execute arbitrary Linux commands on the remote host.

**Parameters:**
- `command` (string, required): The Linux command to execute
- `timeout` (integer, optional): Command timeout in seconds

**Example:**
```json
{
  "command": "ls -la /home",
  "timeout": 30
}
```

#### 2. get_system_info

Retrieve comprehensive system information.

**Parameters:** None

**Returns:**
- Hostname
- Operating system details
- Kernel version
- Memory usage
- Disk usage
- CPU information
- Uptime

#### 3. list_directory

List contents of a directory with optional detailed output.

**Parameters:**
- `path` (string, optional): Directory path (default: current directory)
- `detailed` (boolean, optional): Show detailed listing with permissions

**Example:**
```json
{
  "path": "/var/log",
  "detailed": true
}
```

#### 4. file_operations

Perform file read/write operations.

**Parameters:**
- `operation` (string, required): "read", "write", or "append"
- `file_path` (string, required): Path to the file
- `content` (string, required for write/append): Content to write

**Example:**
```json
{
  "operation": "read",
  "file_path": "/etc/hostname"
}
```

### Safety Features

The Linux MCP Server implements a comprehensive safety system:

#### Command Risk Levels

**Critical Commands (Blocked by default if LINUX_BLOCK_CRITICAL=true):**
- `rm -rf /` - Recursive deletion from root
- `dd of=/dev/` - Direct disk writes
- `mkfs` - Filesystem creation
- `fdisk`, `format`, `shred`, `wipefs` - Disk operations

**High-Risk Commands (Require confirmation):**
- `shutdown`, `reboot`, `halt`, `poweroff` - System power commands
- `kill`, `killall`, `pkill` - Process termination
- `systemctl stop` - Service management

**Medium-Risk Commands (Show warnings):**
- `chmod`, `chown` - Permission changes
- `passwd`, `usermod` - User management
- `iptables`, `ufw` - Firewall rules
- `docker` - Container operations

### Server Architecture

**Main Components:**

1. **CommandSafetyChecker:** Analyzes commands for potential risks
2. **LinuxSSHConnector:** Manages SSH connections using paramiko
3. **LinuxMCPServer:** MCP protocol implementation using mcp library
4. **stdio_server:** Communication handler for stdio transport

**Process Flow:**

```
Client Request → SSH Transport → stdio_server → LinuxMCPServer
                                                       ↓
                                                CommandSafetyChecker
                                                       ↓
                                                LinuxSSHConnector
                                                       ↓
                                                Execute Command
                                                       ↓
                                                Return Result
```

---

## Junos MCP Server Setup

### Purpose

The Junos MCP Server enables Claude Desktop to interact with Juniper Networks devices, providing capabilities for:

- Configuration management (view, edit, commit, rollback)
- Operational command execution
- System information gathering
- Routing protocol management
- Security policy configuration
- Device inventory management

### Prerequisites

- Ubuntu Linux 20.04 or later
- Python 3.10+
- Network connectivity to Juniper devices
- Valid credentials for target devices

### Installation Steps

#### 1. Repository Setup

```bash
# Navigate to installation directory
cd /home/fahad/junos-mcp-server

# Verify directory structure
ls -la
# Expected files:
# - jmcp.py (main server script)
# - devices.json (device inventory)
# - requirements.txt (Python dependencies)
# - venv/ (virtual environment)
# - README.md (documentation)
```

#### 2. Python Environment

The server can run with system Python or in a virtual environment:

```bash
# Option 1: System Python
which python3
# Output: /usr/bin/python3

# Option 2: Virtual Environment (if exists)
ls -la venv/bin/python3
# Output: lrwxrwxrwx 1 root root 16 Aug 25 13:17 venv/bin/python3 -> /usr/bin/python3
```

#### 3. Install Dependencies

```bash
# Install required packages
pip3 install -r requirements.txt

# Key dependencies:
# - junos-eznc (PyEZ library for Junos interaction)
# - mcp (Model Context Protocol library)
# - paramiko (SSH library)
# - ncclient (NETCONF client)
```

#### 4. Device Configuration

Configure target Juniper devices in `devices.json`:

```json
{
    "vSRX1": {
        "ip": "192.168.122.11",
        "port": 22,
        "username": "root",
        "auth": {
            "type": "password",
            "password": "root123"
        }
    }
}
```

**Device Configuration Schema:**

```json
{
    "DEVICE_NAME": {
        "ip": "string",           // IP address or hostname
        "port": "integer",        // SSH port (default: 22)
        "username": "string",     // SSH username
        "auth": {
            "type": "string",     // "password" or "ssh_key"
            "password": "string", // For password auth
            "key_path": "string"  // For SSH key auth
        }
    }
}
```

**Multiple Device Example:**

```json
{
    "vSRX1": {
        "ip": "192.168.122.11",
        "port": 22,
        "username": "root",
        "auth": {
            "type": "password",
            "password": "root123"
        }
    },
    "vSRX2": {
        "ip": "192.168.122.12",
        "port": 22,
        "username": "admin",
        "auth": {
            "type": "ssh_key",
            "key_path": "/root/.ssh/junos_key"
        }
    },
    "MX-Router": {
        "ip": "10.0.0.1",
        "port": 22,
        "username": "netadmin",
        "auth": {
            "type": "ssh_key",
            "key_path": "/root/.ssh/mx_key"
        }
    }
}
```

#### 5. Test Server Startup

```bash
# Test with stdio transport
cd /home/fahad/junos-mcp-server
python3 jmcp.py -f devices.json -t stdio

# Test with HTTP transport (for debugging)
python3 jmcp.py -f devices.json -t streamable-http -H 127.0.0.1 -p 8000
```

### Command Line Arguments

```bash
python3 jmcp.py --help

# Options:
#   -h, --help                          Show help message
#   -f, --device-mapping FILE           Device configuration JSON file
#   -H, --host HOST                     Server host (for HTTP transport)
#   -t, --transport {stdio,streamable-http}  Transport protocol
#   -p, --port PORT                     Server port (for HTTP transport)
```

**Transport Modes:**

- **stdio:** Standard input/output (used with Claude Desktop)
- **streamable-http:** HTTP server mode (used with VSCode/Copilot)

### Available Tools

The Junos MCP Server provides extensive tools for device management:

#### Configuration Management Tools

1. **get_config** - Retrieve device configuration
2. **load_config** - Load configuration changes
3. **commit_config** - Commit configuration changes
4. **rollback_config** - Rollback to previous configuration
5. **compare_config** - Compare candidate vs running config

#### Operational Tools

6. **execute_rpc** - Execute Junos RPC commands
7. **get_facts** - Get device facts (model, version, serial)
8. **get_interfaces** - List all interfaces with status
9. **get_route_table** - Display routing table
10. **get_bgp_summary** - BGP neighbor status

#### Device Management Tools

11. **get_router_list** - List all configured devices
12. **add_device** - Dynamically add new device to inventory

### Server Architecture

**Main Components:**

1. **DeviceManager:** Manages device connections and inventory
2. **PyEZ Integration:** Uses junos-eznc for device communication
3. **MCP Server:** Implements Model Context Protocol
4. **Tool Handlers:** Individual functions for each MCP tool

**Connection Flow:**

```
Client Request → Transport (SSH/HTTP) → MCP Server
                                             ↓
                                      Device Manager
                                             ↓
                                      PyEZ Connection
                                             ↓
                                      Junos Device (NETCONF/SSH)
                                             ↓
                                      Return Result
```

---

## Claude Desktop Client Configuration

### Overview

Claude Desktop is the MCP client that connects to both Linux and Junos MCP servers running on the Ubuntu host. The connection is established via SSH-tunneled stdio transport.

### Configuration File Location

**macOS:**
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows:**
```
%APPDATA%\Claude\claude_desktop_config.json
```

**Linux:**
```
~/.config/Claude/claude_desktop_config.json
```

### SSH Key Setup (macOS Client)

Before configuring Claude Desktop, set up SSH key authentication:

```bash
# On macOS, generate SSH key pair
ssh-keygen -t rsa -b 4096 -f ~/.ssh/linux_mcp_key

# When prompted:
# Enter file in which to save the key: [Press Enter]
# Enter passphrase (empty for no passphrase): [Press Enter or set passphrase]

# Copy public key to Ubuntu server
ssh-copy-id -i ~/.ssh/linux_mcp_key.pub root@192.168.1.127

# Test SSH connection
ssh -i ~/.ssh/linux_mcp_key root@192.168.1.127 "echo 'Connection successful'"

# Expected output:
# Connection successful
```

### Claude Desktop Configuration

Edit the configuration file:

```bash
# On macOS
code ~/Library/Application\ Support/Claude/claude_desktop_config.json

# Or use any text editor
nano ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

#### Complete Configuration (Recommended)

```json
{
  "mcpServers": {
    "linux-mcp-ubuntu": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "/usr/bin/python3 /home/fahad/linux-mcp-server/linux-mcp-server.py"
      ]
    },
    "junos-mcp-server": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "cd /home/fahad/junos-mcp-server && /usr/bin/python3 jmcp.py -f devices.json -t stdio"
      ]
    }
  }
}
```

#### Alternative Configuration (Using Virtual Environment)

```json
{
  "mcpServers": {
    "linux-mcp-ubuntu": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "/usr/bin/python3 /home/fahad/linux-mcp-server/linux-mcp-server.py"
      ]
    },
    "junos-mcp-server": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "cd /home/fahad/junos-mcp-server && ./venv/bin/python3 jmcp.py -f devices.json -t stdio"
      ]
    }
  }
}
```

#### Alternative Configuration (Using uv)

```json
{
  "mcpServers": {
    "linux-mcp-ubuntu": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "/usr/bin/python3 /home/fahad/linux-mcp-server/linux-mcp-server.py"
      ]
    },
    "junos-mcp-server": {
      "command": "ssh",
      "args": [
        "-i",
        "~/.ssh/linux_mcp_key",
        "root@192.168.1.127",
        "cd /home/fahad/junos-mcp-server && /snap/bin/uv run python jmcp.py -f devices.json -t stdio"
      ]
    }
  }
}
```

### Configuration Parameters Explained

#### Server Entry Structure

```json
{
  "mcpServers": {
    "SERVER_NAME": {
      "command": "EXECUTABLE",
      "args": ["ARG1", "ARG2", ...]
    }
  }
}
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `SERVER_NAME` | string | Unique identifier for the MCP server |
| `command` | string | Command to execute (e.g., "ssh", "python3") |
| `args` | array | Arguments passed to the command |

#### SSH Command Breakdown

For Linux MCP Server:
```bash
ssh -i ~/.ssh/linux_mcp_key root@192.168.1.127 \
    /usr/bin/python3 /home/fahad/linux-mcp-server/linux-mcp-server.py
```

**Components:**
- `ssh` - SSH client command
- `-i ~/.ssh/linux_mcp_key` - SSH private key path
- `root@192.168.1.127` - Username and host
- `/usr/bin/python3` - Python interpreter on remote host
- `/home/fahad/linux-mcp-server/linux-mcp-server.py` - Script path

For Junos MCP Server:
```bash
ssh -i ~/.ssh/linux_mcp_key root@192.168.1.127 \
    "cd /home/fahad/junos-mcp-server && \
     /usr/bin/python3 jmcp.py -f devices.json -t stdio"
```

**Components:**
- `cd /home/fahad/junos-mcp-server` - Change to server directory
- `&&` - Execute next command only if previous succeeds
- `/usr/bin/python3 jmcp.py` - Run Junos MCP server script
- `-f devices.json` - Device configuration file
- `-t stdio` - Use stdio transport

### Restart Claude Desktop

After saving the configuration:

1. **Quit Claude Desktop completely** (Cmd+Q on macOS)
2. **Reopen Claude Desktop**
3. **Verify MCP servers are loaded:**
   - Look for MCP server indicators in the UI
   - Check that tools are available in conversations

### Verification

Test the MCP servers by asking Claude:

**Test Linux MCP:**
```
Can you run 'hostname' on the Linux server?
```

**Test Junos MCP:**
```
Can you show me the list of available Junos devices?
```

**Expected Results:**
- Commands execute successfully
- Results are displayed in the conversation
- No connection errors

---

## Security Considerations

### SSH Security

#### Key-Based Authentication

**Best Practices:**
- Use 4096-bit RSA keys minimum
- Protect private keys with strong passphrases
- Store keys in secure locations with proper permissions
- Never share private keys

```bash
# Generate secure SSH key
ssh-keygen -t rsa -b 4096 -f ~/.ssh/linux_mcp_key

# Set correct permissions
chmod 600 ~/.ssh/linux_mcp_key
chmod 644 ~/.ssh/linux_mcp_key.pub
```

#### SSH Server Hardening

Edit `/etc/ssh/sshd_config` on Ubuntu server:

```bash
# Disable root password login
PermitRootLogin prohibit-password

# Disable password authentication (key-only)
PasswordAuthentication no

# Enable public key authentication
PubkeyAuthentication yes

# Restrict SSH protocol version
Protocol 2

# Change default SSH port (optional)
Port 2222

# Limit authentication attempts
MaxAuthTries 3

# Enable strict mode
StrictModes yes
```

Restart SSH service:
```bash
systemctl restart sshd
```

### Network Security

#### Firewall Configuration

```bash
# Ubuntu (ufw)
ufw allow from 192.168.1.0/24 to any port 22
ufw enable

# Or iptables
iptables -A INPUT -s 192.168.1.0/24 -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j DROP
```

#### Network Segmentation

- Place MCP servers on management network
- Use VLANs to isolate device management traffic
- Implement VPN for remote access
- Consider jump host/bastion architecture for production

### Linux MCP Server Security

#### Safety Configuration

Configure maximum safety in `.env`:

```bash
# Enable all warnings
LINUX_ENABLE_WARNINGS=true

# Block critical commands entirely
LINUX_BLOCK_CRITICAL=true

# Require confirmation for dangerous operations
LINUX_REQUIRE_CONFIRMATION=true
```

#### User Permissions

Create dedicated service account instead of using root:

```bash
# Create MCP service user
useradd -r -s /bin/bash -m -d /opt/mcp mcpuser

# Grant specific sudo permissions
echo "mcpuser ALL=(ALL) NOPASSWD: /usr/bin/systemctl status" >> /etc/sudoers.d/mcpuser

# Set ownership
chown -R mcpuser:mcpuser /home/fahad/linux-mcp-server
```

### Junos MCP Server Security

#### Device Credentials

**Recommendations:**
- Use SSH key authentication instead of passwords
- Create dedicated user accounts on Junos devices
- Implement RADIUS/TACACS+ for centralized authentication
- Rotate credentials regularly

**Junos Device Configuration:**

```junos
# Create dedicated MCP user with limited permissions
set system login user mcp-automation uid 2001
set system login user mcp-automation class read-only
set system login user mcp-automation authentication ssh-rsa "ssh-rsa AAAA..."

# For configuration changes, create custom permission class
set system login class mcp-operator permissions configure
set system login class mcp-operator permissions view
set system login class mcp-operator allow-commands "show|configure"
```

#### Secure Device Storage

```bash
# Encrypt devices.json (if storing passwords)
# Option 1: Use encrypted filesystem
ecryptfs-setup-private

# Option 2: Encrypt specific files
gpg -c devices.json

# Option 3: Use HashiCorp Vault or similar secret management
```

### Data Privacy

#### Logging and Audit

Enable comprehensive logging:

```bash
# Linux MCP Server logs
LOG_LEVEL=DEBUG

# Redirect logs to file
python3 linux-mcp-server.py 2>&1 | tee -a /var/log/mcp/linux-mcp.log

# Junos MCP Server logs
python3 jmcp.py -f devices.json -t stdio 2>&1 | tee -a /var/log/mcp/junos-mcp.log
```

#### Sensitive Data

**Considerations:**
- Device configurations may contain sensitive information
- Credentials are transmitted to Claude AI services
- Ensure compliance with organizational security policies
- Consider on-premises LLM deployment for sensitive environments

### Compliance Considerations

**Before Deployment:**

1. **Review Corporate Policies:**
   - Data transmission to third-party AI services
   - Network device configuration via automation
   - Remote access to production systems

2. **Legal Compliance:**
   - GDPR (data privacy in EU)
   - HIPAA (healthcare data in US)
   - PCI DSS (payment card industry)
   - Industry-specific regulations

3. **Change Management:**
   - Document MCP server deployment
   - Obtain necessary approvals
   - Create rollback procedures
   - Test in non-production environment first

---

## Troubleshooting

### Connection Issues

#### SSH Connection Fails

**Problem:** Claude Desktop cannot connect to MCP servers

**Diagnosis:**
```bash
# Test SSH from macOS terminal
ssh -i ~/.ssh/linux_mcp_key root@192.168.1.127 "echo 'test'"

# Check SSH logs on server
sudo tail -f /var/log/auth.log

# Verify SSH key permissions
ls -la ~/.ssh/linux_mcp_key
# Should show: -rw------- (600)
```

**Solutions:**
- Verify SSH key exists and has correct permissions
- Ensure public key is in server's `authorized_keys`
- Check firewall rules allow SSH (port 22)
- Verify SSH service is running: `systemctl status sshd`

#### Python Not Found

**Problem:** `/usr/bin/python3: No such file or directory`

**Diagnosis:**
```bash
# Find Python location on server
which python3
whereis python3

# Check if Python is installed
python3 --version
```

**Solutions:**
- Update path in Claude config to actual Python location
- Install Python if missing: `apt-get install python3`
- Use absolute path from `which python3` output

#### Script Not Found

**Problem:** `linux-mcp-server.py: No such file or directory`

**Diagnosis:**
```bash
# Verify script exists
ls -la /home/fahad/linux-mcp-server/linux-mcp-server.py

# Check file permissions
ls -la /home/fahad/linux-mcp-server/
```

**Solutions:**
- Verify correct path in Claude config
- Check script exists at specified location
- Ensure execute permissions: `chmod +x linux-mcp-server.py`

### Linux MCP Server Issues

#### Authentication Failures

**Problem:** "Permission denied" or authentication errors

**Diagnosis:**
```bash
# Test SSH connectivity
ssh -i /root/.ssh/id_rsa root@192.168.1.127 "hostname"

# Check .env configuration
cat /home/fahad/linux-mcp-server/.env | grep -E "HOST|USERNAME|KEY_PATH"

# Verify key exists
ls -la /root/.ssh/id_rsa
```

**Solutions:**
- Verify credentials in `.env` file
- Test SSH key authentication manually
- Check authorized_keys contains public key
- Verify LINUX_HOST IP address is correct

#### Command Execution Errors

**Problem:** Commands fail to execute or return errors

**Diagnosis:**
```bash
# Check server logs
tail -f /var/log/mcp/linux-mcp.log

# Test command manually
ssh root@192.168.1.127 "ls -la /tmp"

# Verify user permissions
ssh root@192.168.1.127 "whoami"
```

**Solutions:**
- Verify target command syntax is correct
- Check user has permissions for command
- Increase timeout for long-running commands
- Review command safety settings in `.env`

### Junos MCP Server Issues

#### Device Connection Failures

**Problem:** Cannot connect to Junos devices

**Diagnosis:**
```bash
# Test SSH to Junos device manually
ssh root@192.168.122.11

# Verify device configuration
cat /home/fahad/junos-mcp-server/devices.json

# Test PyEZ connection
cd /home/fahad/junos-mcp-server
python3 test_junos_cli.py
```

**Solutions:**
- Verify device IP address is correct and reachable
- Check credentials in `devices.json`
- Ensure NETCONF is enabled on Junos device
- Verify firewall rules allow SSH to device

#### NETCONF Issues

**Problem:** PyEZ connection fails or hangs

**Enable NETCONF on Junos Device:**
```junos
# Login to Junos device
configure

# Enable NETCONF over SSH
set system services netconf ssh

# Optional: Increase connection limit
set system services netconf connection-limit 10

# Commit changes
commit and-quit
```

**Diagnosis:**
```bash
# Test NETCONF connectivity
ssh -s root@192.168.122.11 netconf

# Check Junos NETCONF service
show system services
```

#### devices.json Syntax Errors

**Problem:** "JSON decode error" or invalid configuration

**Validation:**
```bash
# Validate JSON syntax
python3 -m json.tool devices.json

# Check file permissions
ls -la devices.json
```

**Common Syntax Errors:**
- Missing commas between entries
- Incorrect quotes (use double quotes)
- Trailing commas in last entry
- Mismatched brackets

### Claude Desktop Issues

#### MCP Servers Not Loading

**Problem:** Servers don't appear in Claude Desktop

**Diagnosis:**
```bash
# Check Claude Desktop logs (macOS)
tail -f ~/Library/Logs/Claude/mcp*.log

# Verify config file syntax
python3 -m json.tool ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Solutions:**
- Validate JSON syntax in config file
- Ensure absolute paths are used
- Restart Claude Desktop completely
- Check SSH keys are accessible from Claude Desktop

#### Tools Not Available

**Problem:** MCP server connected but tools not appearing

**Diagnosis:**
- Check server logs for errors
- Verify transport type is "stdio"
- Test server startup manually
- Review MCP protocol compatibility

**Solutions:**
- Update MCP library to latest version
- Verify server implements MCP protocol correctly
- Check for Python dependency conflicts
- Review server startup logs for errors

### Performance Issues

#### Slow Response Times

**Problem:** Commands take too long to execute

**Diagnosis:**
```bash
# Test SSH latency
time ssh root@192.168.1.127 "echo 'test'"

# Check network connectivity
ping -c 5 192.168.1.127

# Monitor server resources
ssh root@192.168.1.127 "top -bn1 | head -20"
```

**Solutions:**
- Reduce LINUX_TIMEOUT for faster failures
- Check network latency and bandwidth
- Optimize complex commands
- Monitor server CPU/memory usage

#### Connection Timeouts

**Problem:** Operations timeout before completion

**Solutions:**
- Increase timeout values in configuration
- Break complex operations into smaller steps
- Check for network instability
- Verify server resources are adequate

### Logging and Debugging

#### Enable Debug Logging

**Linux MCP Server:**
```bash
# Edit .env
LOG_LEVEL=DEBUG

# Or run with verbose output
python3 linux-mcp-server.py 2>&1 | tee debug.log
```

**Junos MCP Server:**
```bash
# Add logging to jmcp.py startup
python3 jmcp.py -f devices.json -t stdio 2>&1 | tee junos-debug.log
```

#### Common Log Locations

```bash
# Claude Desktop logs (macOS)
~/Library/Logs/Claude/

# System authentication logs (Ubuntu)
/var/log/auth.log

# SSH daemon logs
/var/log/sshd.log

# Custom MCP logs
/var/log/mcp/
```

---

## References

### Official Documentation

- **Model Context Protocol (MCP):**
  - Specification: https://modelcontextprotocol.io/
  - Python SDK: https://github.com/modelcontextprotocol/python-sdk

- **Linux MCP Server:**
  - Repository: https://github.com/JNPRAutomate/linux-mcp-server

- **Junos MCP Server:**
  - Repository: https://github.com/Juniper/junos-mcp-server

- **Claude Desktop:**
  - Documentation: https://docs.anthropic.com/claude/

### Python Libraries

- **Paramiko:** SSH implementation for Python
  - Docs: https://docs.paramiko.org/

- **PyEZ:** Juniper Junos Python library
  - Docs: https://www.juniper.net/documentation/us/en/software/junos-pyez/

- **Pydantic:** Data validation using Python type annotations
  - Docs: https://docs.pydantic.dev/

### Related Technologies

- **OpenSSH:** Secure shell protocol
  - Website: https://www.openssh.com/

- **NETCONF:** Network configuration protocol
  - RFC 6241: https://datatracker.ietf.org/doc/html/rfc6241

- **JSON:** JavaScript Object Notation
  - Specification: https://www.json.org/

### Best Practices

- **SSH Hardening Guide:**
  - Mozilla: https://infosec.mozilla.org/guidelines/openssh

- **Python Security:**
  - Python Security: https://python.readthedocs.io/en/stable/library/security_warnings.html

- **Network Automation Security:**
  - NIST Guidelines: https://www.nist.gov/

---

## Appendix

### Server Specifications

#### Ubuntu Linux Server

- **Hostname:** k8s-master
- **IP Address:** 192.168.1.127
- **OS:** Ubuntu Linux (kernel 6.8.0-87-generic)
- **Python Version:** 3.10.12
- **SSH Port:** 22

#### Juniper vSRX Device

- **Device Name:** vSRX1
- **IP Address:** 192.168.122.11
- **SSH Port:** 22
- **Username:** root
- **Platform:** Juniper vSRX Virtual Firewall

### File Locations

#### Linux MCP Server

```
/home/fahad/linux-mcp-server/
├── linux-mcp-server.py    # Main server script
├── requirements.txt        # Python dependencies
├── .env                    # Environment configuration
└── README.md              # Documentation
```

#### Junos MCP Server

```
/home/fahad/junos-mcp-server/
├── jmcp.py                 # Main server script
├── devices.json            # Device inventory
├── requirements.txt        # Python dependencies
├── venv/                   # Virtual environment
│   └── bin/
│       └── python3        # Python executable
└── README.md              # Documentation
```

### Quick Reference Commands

#### Start Servers Manually

```bash
# Linux MCP Server
cd /home/fahad/linux-mcp-server
python3 linux-mcp-server.py

# Junos MCP Server
cd /home/fahad/junos-mcp-server
python3 jmcp.py -f devices.json -t stdio
```

#### Test Connectivity

```bash
# SSH to Ubuntu server
ssh -i ~/.ssh/linux_mcp_key root@192.168.1.127

# SSH to Junos device
ssh root@192.168.122.11

# Test NETCONF
ssh -s root@192.168.122.11 netconf
```

#### View Logs

```bash
# SSH auth logs
tail -f /var/log/auth.log

# Claude Desktop logs (macOS)
tail -f ~/Library/Logs/Claude/mcp*.log
```

### Support and Community

For issues, questions, or contributions:

- Linux MCP Server: https://github.com/JNPRAutomate/linux-mcp-server/issues
- Junos MCP Server: https://github.com/Juniper/junos-mcp-server/issues
- MCP Protocol: https://github.com/modelcontextprotocol/specification/issues

---

**Document End**

*Last Updated: 2025-11-14*
*Version: 1.0*
