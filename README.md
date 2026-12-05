<div align="center">

```text
 ██████╗ ██╗   ██╗   █████╗ ██╗     ███████╗██████╗ ████████╗
 ██╔══██╗╚██╗ ██╔╝  ██╔══██╗██║     ██╔════╝██╔══██╗╚══██╔══╝
 ██████╔╝ ╚████╔╝   ███████║██║     █████╗  ██████╔╝   ██║
 ██╔═══╝   ╚██╔╝    ██╔══██║██║     ██╔══╝  ██╔══██╗   ██║
 ██║        ██║     ██║  ██║███████╗███████╗██║  ██║   ██║
 ╚═╝        ╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝   ╚═╝
```

### Python Error Alert System for Arduino

Detect Python script failures automatically and trigger a **physical servo sweep + DFPlayer Mini audio alert** on an Arduino UNO.

[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Linux-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-UNO%20R3-teal?style=for-the-badge)
![systemd](https://img.shields.io/badge/systemd-user%20service-orange?style=for-the-badge)

</div>

---

## Features

- Detects non-zero exit codes from `python` / `python3` / `pypy` commands in Bash and Zsh (ignoring Ctrl+C exit `130` and self-invocations)
- Sends an alert trigger over an owner-only Unix domain socket (`/tmp/pyalert.sock`, `0600`)
- Runs `trigger_alert.py` continuously as a `systemd --user` background service (`pyalert.service`) with 1-second monotonic debounce
- Drives an Arduino servo motor (`0° -> 180°` for 4 seconds `-> 0°`) and plays `0001.mp3` via DFPlayer Mini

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

Required Arduino IDE libraries: `Servo` (built-in), `SoftwareSerial` (built-in), and `DFRobotDFPlayerMini`.  
Place `0001.mp3` (recommended <= 4s) in the root of a FAT32 microSD card.

---

## Installation

Install `pyserial` for `python3`, flash `ino/error_alert/error_alert.ino` to your Arduino, then run:

```bash
python3 -m pip install --user pyserial
bash install.sh
```

Reload your shell configuration (`source ~/.bashrc` or `source ~/.zshrc`) and check the service:

```bash
systemctl --user status pyalert.service --no-pager
```

Quick test:

```bash
python3 -c "raise RuntimeError('PyAlert test')"
```

---

## Uninstallation

```bash
bash uninstall.sh
```

Removes shell hooks, disables/stops `pyalert.service`, removes `~/.local/bin/pyalert-{trigger,notify}` symlinks, and cleans `~/.error_alert`.

---

## Architecture & Repository Structure

```text
Python crash -> Shell preexec/prompt hook -> notify_error.py -> /tmp/pyalert.sock (0600)
             -> trigger_alert.py (systemd user daemon) -> Serial b"E" (9600 baud) -> Arduino
```

```text
PyAlert/
├── ino/error_alert/error_alert.ino   # Arduino UNO servo + DFPlayer firmware
├── trigger_alert.py                  # Unix-socket daemon forwarding alerts over serial
├── notify_error.py                   # Lightweight socket client invoked by shell hooks
├── install.sh                        # User service + Bash/Zsh hook installer
├── uninstall.sh                      # Clean uninstaller
├── README.md                         # Documentation
└── LICENSE                           # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
