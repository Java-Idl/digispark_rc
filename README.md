# Digispark RC — VAPT Lab Simulation

> **Educational & authorized lab use only.** Built for a 6th-semester Vulnerability Assessment and Penetration Testing (VAPT) capstone to study unauthorized USB peripheral risks, staging, persistence, and HTTP exfiltration in a controlled environment. Do not run on systems without explicit written permission.

## Overview

A three-stage lab simulation demonstrating the post-insertion data exfiltration lifecycle against a Windows test machine:

```mermaid
flowchart LR
    T[Windows Lab Host] -->|1. GET /client.exe| S[receiver.py<br/>Python HTTP C2]
    S -->|Serves binary + creates Scheduled Task| T
    T -->|2. In-memory zip of test .ssh dir| T
    T -->|3. HTTP POST archive| S
```

## Components

| File | Role |
|---|---|
| `receiver.py` | Python HTTP server that serves `client.exe` on `GET`, accepts uploaded archives on `POST`, and formats terminal logs with `rich`. |
| `payload.ps1` | Initial PowerShell stager with retry logic; downloads `client.exe`, executes it, and registers a Windows Scheduled Task for persistence. |
| `reverse_shell.c` | Source for `client.exe` (acts as an exfiltration client rather than an interactive shell). Locates `.ssh`, compresses its contents in memory, and uploads the ZIP over HTTP POST. |
| `test.ps1` | Minimal helper script showing the expected server response format. |

## Lab Setup

### Prerequisites
- Python 3.x and `rich` (`pip install rich`) on the lab controller
- GCC / MinGW on Windows (or cross-compiler) to build `client.exe`
- Isolated Windows test VM with host-only networking

### 1. Build the Client
Update `DEFAULT_IP` in `reverse_shell.c` to your isolated lab controller IP, then compile:

```bash
gcc reverse_shell.c -o client.exe
```

### 2. Start the Lab Receiver
Place `client.exe` alongside `receiver.py` and start the HTTP listener (default port `8080`):

```bash
python receiver.py
```

### 3. Run in the Isolated Test VM
Update `$clientUrl` in `payload.ps1` to match your controller address and execute in the lab VM to observe the staging, persistence task creation, and HTTP upload logs.

## Defensive Takeaways (Blue-Team Relevance)

Studying this chain maps directly to practical Windows detection and hardening controls:
- **USB / Device Control:** Restrict unauthorized HID devices (e.g., BadUSB/ATtiny85) via endpoint policy or physical port controls.
- **PowerShell Visibility:** Enable Script Block Logging (Event ID `4104`) and Constrained Language Mode to catch stagers and in-memory archiving.
- **Persistence Monitoring:** Alert on unexpected `schtasks` / Scheduled Task creation (Event ID `4698`).
- **Egress Filtering:** Monitor anomalous outbound HTTP POST uploads of archive files from user endpoints to unapproved internal/external hosts.

## Security Note

- Plaintext HTTP is used strictly inside an isolated lab network for packet-inspection learning.
- Prebuilt test artifacts (`client.exe`, `test.exe`) exist in the repository from the academic submission; compile from source yourself before any lab testing.
