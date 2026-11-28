# TeleKali

**Control a Kali Linux or compatible Linux host remotely through Telegram.**

TeleKali is a Python Telegram bot that combines authenticated command execution with a small file-transfer interface called the **Drop Zone**. It is designed for personal labs and authorized administration, not for unattended exposure on a public network.

## Overview

The bot restricts access to a single Telegram user and validates commands before starting a process. Only approved Linux and network commands are allowed. Commands run without a shell, private IPv4 targets are required for ping and nmap, and executions are subject to time and output limits.

The Drop Zone receives Telegram documents and photos, stores them on the host, lists them in a Telegram menu, and sends selected files back to the authorized chat. Files larger than 50 MB are compressed into a ZIP before transfer when compression makes them small enough.

## Features

### Remote command execution

- Single-user Telegram authentication
- Per-user command rate limiting
- Allowlisted Linux commands
- Argument validation for ping and nmap
- Private IPv4 targeting for network tools
- Subprocess execution without shell interpretation
- 45-second execution timeout
- 3,000-character process-output limit
- 4,000-character Telegram response limit
- Audit logging for accepted, rejected, timed-out, and failed executions

### Drop Zone

- Upload Telegram documents or the highest-resolution version of a photo
- Store uploads under `~/TeleKali/dropzone`
- Automatically rename duplicate files, such as `report.pdf`, `report(1).pdf`, and `report(2).pdf`
- List files newest-first through an inline Telegram menu
- Download files with buttons
- Automatically ZIP files over 49.5 MB
- Abort downloads that remain over the Telegram 50 MB limit after compression
- Show storage usage and configurable warning thresholds

### Telegram interface

- `/start` - verify the bot and show its welcome message
- `/help` - display supported commands and Drop Zone usage
- `/status` - report a basic online status
- `/cmd` - execute an approved command
- `/files` - open the Drop Zone file menu

## Supported commands

### Linux and system commands

| Telegram command | Result |
|---|---|
| `/cmd whoami` | Show the process user |
| `/cmd uname -a` | Show kernel and system information |
| `/cmd ip a` | Show network interfaces |
| `/cmd ip addr` | Show network interfaces |
| `/cmd ip address` | Show network interfaces |
| `/cmd ip route` | Show the routing table |
| `/cmd df -h` | Show disk usage |
| `/cmd free -h` | Show memory usage |

### Ping

```text
/cmd ping -c 2 192.168.100.5
```

The count must be between 1 and 4, and the target must be a private IPv4 address.

### Nmap

```text
/cmd nmap 192.168.100.5
/cmd nmap -F 192.168.100.5
/cmd nmap -sV 192.168.100.5
/cmd nmap -p 80,443 192.168.100.5
/cmd nmap -sT -sV -p 80,443 192.168.100.5
/cmd nmap --top-ports 100 192.168.100.5
```

Allowed nmap options:

- `-F`
- `-sT`
- `-sV`
- `-Pn`
- `-n`
- `--open`
- `--reason`
- `-T2`
- `-T3`
- `-p <ports>`
- `--top-ports <1-1000>`

Port specifications support comma-separated ports and ranges, with at most 1,000 total ports. The target must be a private IPv4 address. Duplicate options and incompatible combinations such as `-F` with `-p` or `--top-ports` are rejected.

## Requirements

- Kali Linux or a compatible Linux host
- Python 3.10 or later
- Telegram bot token
- Numeric Telegram user ID
- `ping`
- `nmap` for nmap commands

## Installation

### 1. Clone the project

```bash
git clone https://github.com/parathputhuvai/Telekali.git
cd Telekali
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Install nmap if it is not already available:

```bash
sudo apt update
sudo apt install nmap
```

### 4. Configure the environment

```bash
cp .env.example .env
nano .env
```

Example:

```env
TELEGRAM_BOT_TOKEN=your_bot_token
AUTHORIZED_USER_ID=123456789

# Optional Drop Zone settings
DROPZONE_LIMIT_MB=500
DROPZONE_WARN_MB=350
```

- `TELEGRAM_BOT_TOKEN` is required.
- `AUTHORIZED_USER_ID` is required and must be numeric.
- `DROPZONE_LIMIT_MB` defaults to `500`. It is currently shown in upload receipts and is not a hard upload-enforcement limit.
- `DROPZONE_WARN_MB` defaults to `350` and controls the warning threshold displayed after uploads.

Do not commit `.env` or expose the bot token.

### 5. Run TeleKali

```bash
python bot.py
```

Keep the process running in a terminal or use a service manager for persistent operation.

## Using the Drop Zone

Send a document or photo directly to the authorized Telegram chat:

- Documents are saved with their original filename.
- Photos are saved with a `photo_<message_id>.jpg` filename.
- Duplicate filenames are never overwritten; a numeric suffix is added.
- Send `/files` to open a newest-first inline file menu.
- Choose a file to send it back to Telegram.

The downloaded host file remains on disk after it is sent back.

## Configuration behavior

| Setting | Default | Purpose |
|---|---:|---|
| `TELEGRAM_BOT_TOKEN` | required | Authenticates the bot with Telegram |
| `AUTHORIZED_USER_ID` | required | Restricts bot commands, uploads, and downloads |
| `DROPZONE_LIMIT_MB` | `500` | Informational storage capacity shown in receipts |
| `DROPZONE_WARN_MB` | `350` | Storage warning threshold |

The command rate limit is currently fixed in code:

- 5 command requests
- 60-second sliding window
- Applies to `/cmd` requests per Telegram user

Execution and response limits are also fixed in `executor.py` and `bot.py`.

## Security model

TeleKali implements several application-level safeguards:

- Telegram numeric user-ID authorization
- User-ID checks for commands, files, and callback actions
- Shlex parsing and exact argument allowlists
- Private IPv4 validation for ping and nmap
- `asyncio.create_subprocess_exec` instead of a shell
- Process-group termination on timeout or output overflow
- 45-second command timeout
- Strict process-output and Telegram-response limits
- Per-user command rate limiting
- Execution audit logs in `logs/telekali.log`

These controls reduce accidental misuse but do not make the bot production-grade remote access software. Run it only on an isolated or trusted host, restrict firewall and SSH access, and only execute commands on systems you own or are authorized to test.

## Logging

Command attempts are written to:

```text
logs/telekali.log
```

Log entries include:

- Telegram user ID
- Command text
- Status
- Exit code where available

Statuses include `REJECTED`, `NOT_INSTALLED`, `TIMEOUT`, `OUTPUT_LIMIT`, `COMPLETED`, and `ERROR`.

## Testing

The virtual environment is recommended for tests because the Telegram dependency is not a standard-library package.

```bash
source venv/bin/activate
python -m unittest discover -s tests -v
```

Current tests cover:

- Approved Linux commands
- Approved nmap argument combinations
- Rejected shell injection and unsupported nmap usage
- Private-target restrictions
- Drop Zone duplicate filenames
- Drop Zone directory size calculation

Check syntax separately:

```bash
python -m py_compile bot.py config.py executor.py logger.py dropzone.py
```

## Project structure

```text
TeleKali/
├── bot.py                 # Telegram handlers and bot entry point
├── config.py              # Environment configuration
├── executor.py            # Validation and subprocess execution
├── logger.py              # Audit logging
├── dropzone.py            # Upload, listing, compression, and download handlers
├── tests/
│   ├── test_executor.py
│   └── test_dropzone.py
├── logs/
│   └── telekali.log
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Development status

- [x] Telegram bot integration
- [x] Single-user authentication
- [x] Linux command allowlisting
- [x] Ping validation
- [x] Nmap validation
- [x] Private IPv4 target restrictions
- [x] Execution timeout and output limits
- [x] Per-user command rate limiting
- [x] Execution audit logging
- [x] Drop Zone document and photo uploads
- [x] Interactive file download menu
- [x] Duplicate filename handling
- [x] Large-file ZIP compression
- [x] Automated validation tests
- [ ] Drop Zone hard storage-limit enforcement
- [ ] Stronger process sandboxing
- [ ] Additional automated integration tests
- [ ] Production service/deployment configuration

## Disclaimer

TeleKali is intended for educational use, personal lab administration, and authorized security testing. Use it only on systems you own or have explicit permission to access.

The developer is not responsible for misuse or for damage resulting from improper deployment.

## License

A license file is not currently included in this repository. Add a license before distributing or publishing the project if you want explicit reuse terms.
