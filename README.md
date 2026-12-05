<div align="center">

```text
 ██████╗ ██╗   ██╗   █████╗ ██╗     ███████╗██████╗ ████████╗
 ██╔══██╗╚██╗ ██╔╝  ██╔══██╗██║     ██╔════╝██╔══██╗╚══██╔══╝
 ██████╔╝ ╚████╔╝   ███████║██║     █████╗  ██████╔╝   ██║
 ██╔═══╝   ╚██╔╝    ██╔══██║██║     ██╔══╝  ██╔══██╗   ██║
 ██║        ██║     ██║  ██║███████╗███████╗██║  ██║   ██║
 ╚═╝        ╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝   ╚═╝
```

# PyAlert — Python Error Alert System for Arduino

*Turn failed Python runs in your terminal into an instant **physical servo sweep + DFPlayer Mini audio alarm**.*

[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Linux-blue?style=for-the-badge&logo=linux&logoColor=white)](install.sh)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](trigger_alert.py)
[![Arduino](https://img.shields.io/badge/Arduino-UNO%20R3-00979D?style=for-the-badge&logo=arduino&logoColor=white)](ino/error_alert/error_alert.ino)
[![systemd](https://img.shields.io/badge/systemd-user%20service-orange?style=for-the-badge)](#installation)

[TL;DR](#tldr) • [Features](#features) • [Architecture](#architecture) • [Arduino Wiring](#arduino-pinout--wiring) • [Installation](#installation) • [Troubleshooting](#troubleshooting) • [License](#license)

</div>

---

## TL;DR

**PyAlert** watches `python`, `python3`, and `pypy` commands inside Bash or Zsh, forwards non-zero crashes over an owner-only Unix socket (`/tmp/pyalert.sock`), and drives an Arduino UNO + DFPlayer Mini alarm on your desk.

- **Non-intrusive shell hooks**: Ignores Ctrl+C interrupts (`130`) and PyAlert helper commands while catching real unhandled errors automatically.
- **Hardened local IPC**: Daemon runs via `systemd --user` with `umask(0177)` socket creation (`0600`) and `1.0s` `time.monotonic()` debounce.
- **Physical feedback**: Sends `b"E"` over `9600` baud serial to play `0001.mp3` and sweep the warning servo (`0° -> 180°` for `4s` `-> 0°`).

---

## Features

- Works transparently in both **Bash** and **Zsh** via prompt/preexec hook integration
- Owner-only Unix domain socket (`/tmp/pyalert.sock`, `0600` permissions) — no open network ports
- Background `systemd --user` daemon (`pyalert.service`) with clean shutdown and monotonic debounce updated only on confirmed serial writes
- Portable symlinks installed under `~/.local/bin/pyalert-{trigger,notify}` (no hardcoded usernames)
- Clean one-command uninstaller (`uninstall.sh`) that strips hooks without leaving `.bak` artifacts

---

## Architecture

```mermaid
flowchart LR
    Cmd["python3 script.py (Exit != 0, != 130)"] --> Hook["Bash / Zsh Prompt Hook"]
    Hook --> Client["notify_error.py"]
    Client --> Sock["/tmp/pyalert.sock (0600)"]
    Sock --> Daemon["trigger_alert.py (pyalert.service, 1s debounce)"]
    Daemon -->|"Serial b'E' @ 9600 baud"| UNO["Arduino UNO (error_alert.ino)"]
    UNO --> Servo["Servo D9: 0 deg -> 180 deg (4s) -> 0 deg"]
    UNO --> Audio["DFPlayer Mini D10/D11 -> Play 0001.mp3"]
```

---

## Arduino Pinout & Wiring

```text
                     Arduino UNO R3
                    +---------------+
Servo Signal -----> | D9            |
DFPlayer TX  -----> | D10 (RX)      |
DFPlayer RX  <----- | D11 (TX via 1kΩ resistor)
5V           <----> | 5V            |
GND          <----> | GND           |
                    +---------------+
                           |
                    [DFPlayer Mini] ---> Speaker
```

| Requirement | Value / Note |
| :--- | :--- |
| Arduino Libraries | `Servo` (built-in), `SoftwareSerial` (built-in), `DFRobotDFPlayerMini` |
| SD Card Audio | `0001.mp3` (recommended `<= 4s`) in root directory of a FAT32 microSD card |
| Serial Parameters | Auto-scans `/dev/ttyACM*` & `/dev/ttyUSB*` at `9600` baud |

---

## Installation

1. Flash [`ino/error_alert/error_alert.ino`](ino/error_alert/error_alert.ino) onto your Arduino UNO R3.
2. Install `pyserial` and run the user-level installer:

```bash
git clone https://github.com/Vikalp-Sharma/PyAlert.git
cd PyAlert
python3 -m pip install --user pyserial
bash install.sh
```

3. Reload your shell and verify the daemon is running:

```bash
source ~/.bashrc   # or source ~/.zshrc
systemctl --user status pyalert.service --no-pager
python3 -c "raise RuntimeError('PyAlert test')"
```

### Uninstallation

```bash
bash uninstall.sh
```

Cleanly removes shell hooks, disables `pyalert.service`, and deletes symlinks and `~/.error_alert`.

---

## Troubleshooting

- **Permission denied on `/dev/ttyACM0` or `/dev/ttyUSB0`**: Add your user to `dialout` (Debian/Ubuntu/Fedora) or `uucp` (Arch) and re-login: `sudo usermod -aG dialout "$USER"`.
- **`pyserial is missing`**: Ensure `pyserial` is installed in the same `python3` binary used by `pyalert.service` (`python3 -m pip install --user pyserial`).
- **DFPlayer loud buzz / serial noise**: Confirm the `1kΩ` series resistor is wired between Arduino `D11` (TX) and DFPlayer `RX`.

---

## Repository Structure

```text
PyAlert/
├── ino/error_alert/error_alert.ino   # Arduino UNO servo + DFPlayer firmware
├── trigger_alert.py                  # Unix-socket daemon forwarding alerts over serial
├── notify_error.py                   # Lightweight socket client invoked by shell hooks
├── install.sh                        # systemd user service + Bash/Zsh hook installer
├── uninstall.sh                      # Clean uninstaller
├── README.md                         # Documentation
└── LICENSE                           # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
