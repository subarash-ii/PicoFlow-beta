<div align="center">

# PicoFlow — beta

**A pocket-sized script launcher and USB HID tool for the Raspberry Pi Pico, written in MicroPython.**

[![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?logo=micropython&logoColor=white)](https://micropython.org)
[![Raspberry Pi Pico](https://img.shields.io/badge/Raspberry_Pi_Pico-A22846?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/products/raspberry-pi-pico/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENCE)

[About](#about) · [Installation](#-installation) · [Writing scripts](#-writing-scripts) · [Wiring](#-wiring)

</div>

---

## About

PicoFlow-beta is the MicroPython prototype of **PicoFlow** — a portable "swiss army knife" for the Raspberry Pi Pico. It boots into a scrollable menu on an SSD1306 OLED display and launches user scripts straight from the device's flash drive. Two of the bundled scripts turn the Pico into a USB HID keyboard that can type credentials or shutdown commands on the connected host at the press of a button.

> [!NOTE]
> This repository is the **beta, MicroPython implementation**.
> The full production version, rewritten in C, lives at **[subarash-ii/PicoFlow](https://github.com/subarash-ii/PicoFlow)**.

## 📦 Installation

### Method 1 — Flash and copy (recommended)

1. Install [MicroPython](https://micropython.org/download/RPI_PICO/) firmware on the Raspberry Pi Pico (hold **BOOTSEL**, plug in USB, copy the `.uf2` file).
2. Clone this repository:

```bash
git clone https://github.com/subarash-ii/PicoFlow-beta.git
```

3. Copy all project files (`main.py`, `pins.py`, `ssd1306.py`, `lib/`, `utils/`, `scripts/`) to the Pico's `CIRCUITPY`/flash drive that appears over USB.
4. Eject the drive — `main.py` runs automatically on boot and shows the menu.

That's it — the device works out of the box. The HID example scripts additionally read credentials from a `.env` file; see [Usage](#-usage) for their setup.

## 🚀 Usage

| Control | Action |
|---|---|
| **UP / DOWN** (GP16 / GP17) | Navigate the script list |
| **SELECT** (GP18) | Run the selected script |
| **SELECT** (held while a script runs) | Exit the script and reboot to the menu |
| **UP** (in HID scripts) | Fire the keyboard payload (e.g. type the login sequence) |

The repo ships with a few example scripts to show what the device can do:

- **`blink`** — a minimal demo that blinks the onboard LED (`GP25`) until you exit. No configuration needed.
- **`login_server`** — an HID automation example: on an UP press it types the username, Enter, then the password, Enter — one button for a full server login.
- **`off_server`** — an HID automation example: on an UP press it types `sudo shutdown now`, Enter, then the password.

The two HID examples need a `.env` file in the project root:

```env
SERVER_USERNAME=your_username
SERVER_PASSWORD=your_password
```

`login_server` uses both variables; `off_server` only needs `SERVER_PASSWORD`.

> [!WARNING]
> The `.env` file stores credentials in plain text on the device.

## 📝 Writing scripts

Any module in `scripts/` that exposes a `main()` function is auto-discovered and listed in the menu:

```python
import time
from machine import Pin
from ssd1306 import SSD1306_I2C
from utils.menu_utils import draw_script_running_menu
from utils.check_button import check_button

def main(display: SSD1306_I2C, button_exit: Pin, options: list[str], name: str):
    draw_script_running_menu(display, name)

    _thread.start_new_thread(check_button, (button_exit,))

    while True:
        time.sleep_ms(100)
```

> [!TIP]
> Start the `check_button` watcher thread in a background thread (`_thread`), as the bundled scripts do — it monitors the Select button and soft-resets the device when it is held down.

Note that scripts are imported when selected, so module-level code (e.g. USB keyboard initialization in `login_server.py` and `off_server.py`) executes at that moment; those scripts block until the host opens the HID interface before `main()` is reachable.

## 🔌 Wiring

| Signal | GPIO |
|---|---|
| Button UP | GP16 |
| Button DOWN | GP17 |
| Button SELECT | GP18 |
| OLED SDA (I2C0) | GP0 |
| OLED SCL (I2C0) | GP1 |

Buttons are wired to **GND** and use internal pull-ups (active-low). The display is a standard 128×64 SSD1306 I2C module running at 400 kHz. All pins are defined in `pins.py`.

## 🗂 Project structure

```
PicoFlow-beta/
├── main.py            # Boot entry point: menu loop and script launching
├── pins.py            # GPIO pin definitions (buttons + I2C)
├── ssd1306.py         # SSD1306 OLED driver
├── lib/
│   └── usb/device/    # USB device stack: core, HID, keyboard interfaces
├── scripts/           # User scripts, each exposing main() — auto-listed in the menu
│   ├── blink.py
│   ├── login_server.py
│   └── off_server.py
└── utils/             # Menu rendering, .env loading, file listing,
                       # keyboard typing helpers and exit-button watcher
```

## License

Distributed under the [MIT](./LICENCE) license.
