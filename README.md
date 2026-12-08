# ArdOS v1.0.0

> A distributed operating system prototype for AVR microcontrollers.

![Status](https://img.shields.io/badge/Status-Active-success)
![Release](https://img.shields.io/github/v/release/AjayCSE29/ArdOS?label=Release)
![Platform](https://img.shields.io/badge/Platform-Arduino_Uno_&_Nano-blue)
![Language](https://img.shields.io/badge/Language-C++-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

ArdOS is a distributed operating system prototype built from scratch for AVR microcontrollers.

Unlike traditional Arduino projects, ArdOS explores real operating system concepts including:

- Kernel Design
- Command Line Interface (CLI)
- Virtual Memory
- Paging
- Swapping
- Distributed Processing
- Inter-Processor Communication (IPC)
- A remote, worker-hosted filesystem

The primary objective of this project is educational—to understand how modern operating systems work by implementing their core concepts on resource-constrained hardware.

---

## Features

### Implemented

- Interactive Shell
- Modular Kernel
- CPU Manager
- IPC over I²C
- Virtual Memory
- Paging
- EEPROM-backed Swapping
- Distributed Multi-Processor Support
- Remote Filesystem (in worker RAM)
- Memory Statistics
- Boot System

### Planned

- Persistent Filesystem
- Process Scheduler
- Multitasking
- AntiC Runtime
- Networking
- Graphics Processor
- Device Drivers

---

## System Architecture

                    User
                      │
                 Shell (CLI)
                      │
                 ArdOS Kernel
       ┌──────────┬──────────┬──────────┐
       │ CPU Mgr  │ IPC Mgr  │ VM Mgr   │
       └──────────┴──────────┴──────────┘
                      │
                   I²C Bus
                      │
          ┌───────────┴───────────┐
          │                       │
     Worker CPU             Future Services
     (filesystem)

---

## Hardware

| Component | Purpose |
|-----------|----------|
| Arduino Uno | Kernel Processor |
| Arduino Nano | Worker Processor |
| EEPROM | Swap Storage |
| I²C | Inter-Processor Communication |

### Wiring

Connect the Uno and Nano over I²C and share a common ground:

| Signal | Arduino Uno | Arduino Nano |
|--------|-------------|--------------|
| SDA | A4 | A4 |
| SCL | A5 | A5 |
| GND | GND | GND |

The worker listens on I²C address `0x08`.

---

## Implemented Operating System Concepts

- Kernel
- Shell
- Memory Management
- Virtual Memory
- Paging
- Swapping
- IPC
- Distributed Processing
- CPU Management
- Remote Filesystem

---

## Commands

| Command | Description |
|----------|-------------|
| `info` | Show the boot/info screen |
| `help` | List commands |
| `cpu` | Display CPU information |
| `ping` | Test IPC with worker CPUs |
| `vm` | Display virtual memory and paging state |
| `echo <text>` | Print text |
| `clear` | Clear the terminal |
| `touch <file>` | Create a file on the worker |
| `ls` | List files on the worker |
| `cat <file>` | Print a file's contents |
| `write <file> <text>` | Write text to a file |
| `rm <file>` | Delete a file |
| `exists <file>` | Check whether a file exists |

Files live in the worker's RAM, so they are **volatile** and are lost on reset.

---

## Project Structure

```text
master/Kernel/     Kernel (Uno): shell, commands, CPU manager, IPC,
                   virtual memory, pager, EEPROM swap, filesystem client
slave/Worker/      Worker (Nano): I2C server and in-RAM filesystem
LICENSE
README.md
```

---

## Serial Output (PuTTY)

ArdOS communicates with you over the Uno's serial port. The recommended way to view
the boot log and interact with the `ArdOS > ` shell is **[PuTTY](https://www.putty.org/)**.

1. Download PuTTY from the official site: <https://www.putty.org/>.
2. Connect the Arduino Uno to your computer over USB.
3. Open PuTTY and select **Connection type: Serial**.
4. Set:
   - **Serial line**: your port (e.g. `COM5` on Windows, `/dev/ttyACM0` or
     `/dev/ttyUSB0` on Linux/macOS)
   - **Speed**: `115200`
   - **Data bits**: `8`, **Stop bits**: `1`, **Parity**: `None`, **Flow control**: `None`
5. Click **Open**. You should see the ArdOS boot log followed by the `ArdOS > ` prompt.
6. Type commands (e.g. `help`, `cpu`, `ls`) and press Enter.

The Arduino IDE **Serial Monitor** at `115200` baud works as an alternative.

> PuTTY is an external dependency and is not bundled with this repository.

---

## Building

### Requirements

- Arduino Uno
- Arduino Nano
- I²C wiring between the two boards (see [Wiring](#wiring))
- [Arduino IDE](https://www.arduino.cc/en/software) **or** [`arduino-cli`](https://arduino.github.io/arduino-cli/)
- The `Wire` library (bundled with the AVR core)

### Using arduino-cli

```bash
arduino-cli core install arduino:avr

# Kernel -> Arduino Uno
arduino-cli compile --fqbn arduino:avr:uno master/Kernel
arduino-cli upload  -p <UNO_PORT> --fqbn arduino:avr:uno master/Kernel

# Worker -> Arduino Nano
arduino-cli compile --fqbn arduino:avr:nano slave/Worker
arduino-cli upload  -p <NANO_PORT> --fqbn arduino:avr:nano slave/Worker
```

If you have a Nano clone with the old bootloader, add `--board-options cpu=atmega328old`.

### Using the Arduino IDE

1. Open `master/Kernel/Kernel.ino`, select **Arduino Uno**, and upload.
2. Open `slave/Worker/Worker.ino`, select **Arduino Nano**, and upload.

Upload the kernel firmware to the Uno and the worker firmware to the Nano, then
open the serial connection described in [Serial Output (PuTTY)](#serial-output-putty).

---

## Known Limitations

- The filesystem is stored in the worker's RAM and is **not persistent** (reset clears it).
- There is no process scheduler or multitasking yet.
- Networking, graphics, and device drivers are not implemented.
- Virtual memory, paging, and swapping are small, educational models sized for the AVR SRAM.
- A single worker I²C address (`0x08`) is active by default.

---

## Roadmap

- [x] Kernel
- [x] Shell
- [x] IPC
- [x] Virtual Memory
- [x] Paging
- [x] Swapping
- [x] Remote Filesystem (in-RAM)
- [ ] Persistent Filesystem
- [ ] Process Scheduler
- [ ] Multitasking
- [ ] AntiC Runtime
- [ ] Networking
- [ ] Graphics Processor
- [ ] Device Drivers

---

## License

This project is released under the MIT License. See [LICENSE](LICENSE).

---

## Author

**Ajay B**

Computer Science Engineering Student

Building operating systems from scratch for fun.
