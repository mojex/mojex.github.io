---
layout: post
title: "Building a Headless Linux Hardware Monitor with ESP32-C3 and OLED"
date: 2026-12-22 12:00:00 +0330
categories: [Linux, Embedded Systems]
tags: [linux, ubuntu, debian, esp32, esp32-c3, oled, ssd1306, arduino, uart, hardware-monitoring, homelab]
description: "A compact standalone Linux hardware monitor built with an ESP32-C3 and SSD1306 OLED, using a serial TTY connection to collect system metrics without installing monitoring agents."
---

## Introduction

Monitoring a Linux server usually involves installing additional software such as Netdata, Prometheus exporters, Telegraf, or other monitoring agents.

But what if you only need a small display that shows the most important system metrics without installing another service on your Linux machine?

That was the idea behind this project.

I built a compact, standalone hardware monitoring display using an **ESP32-C3 Super Mini** and a **0.96-inch SSD1306 OLED display**. Instead of running a monitoring agent on the Linux host, the ESP32 connects to the host through a serial TTY interface, logs in automatically, executes lightweight shell commands, and displays the collected metrics.

The result is a small physical monitoring dashboard suitable for Linux servers, home labs, and headless systems.

![The completed ESP32-C3 Linux hardware monitor](/assets/img/posts/esp32-linux-monitor/Final.jpg)
_Figure 1: The completed hardware monitor._

## Project Overview

The project consists of two main components:

- **Linux host:** Provides system information through standard Linux interfaces and command-line utilities.
- **ESP32-C3:** Establishes the serial session, collects the returned telemetry, calculates usage and throughput values, and updates the OLED display.

One of the main design goals was to avoid installing additional monitoring software on the Linux host.

The host only needs to expose a serial login prompt. The ESP32 handles the monitoring workflow independently.

### Main Features

- Automatic serial login and shell-session handling.
- Two-page OLED monitoring interface.
- CPU usage calculation.
- Memory usage monitoring.
- CPU temperature monitoring through Linux thermal interfaces.
- System uptime monitoring.
- Disk read/write throughput.
- Network upload/download throughput.
- No dedicated monitoring agent required on the Linux host.

## Hardware Components

The hardware is intentionally simple.

| Component | Description |
| --- | --- |
| Microcontroller | ESP32-C3 Super Mini |
| Display | 0.96-inch SSD1306 OLED |
| Resolution | 128 × 64 pixels |
| Display interface | I2C |
| Communication with host | UART / Serial |
| Firmware | Arduino framework |

The ESP32-C3 is responsible for all display rendering and telemetry calculations. The OLED is connected through I2C, while the Linux host communicates with the microcontroller over a serial connection.

## Wiring and Circuit Design

<center><img src="/assets/img/posts/esp32-linux-monitor/Wiring.png" alt="Wiring Diagram" width="500  "></center>

The SSD1306 display uses the I2C interface.

The current firmware configuration uses the following connections:

| ESP32-C3 | SSD1306 OLED | Function |
| --- | --- | --- |
| GPIO 8 | SDA | I2C Data |
| GPIO 9 | SCL | I2C Clock |
| 3.3V | VCC | Power |
| GND | GND | Ground |


> **Note:** The OLED wiring and the host UART connection are separate parts of the system. The UART pins and routing depend on the ESP32 board configuration and the selected serial interface.

## How It Works

The communication between the ESP32 and Linux host is based on a serial terminal session.

The ESP32 does not use SSH, an HTTP API, or a dedicated monitoring protocol. Instead, it interacts with the host through a serial login prompt.

The overall workflow is:

1. ESP32 waits for the Linux login prompt.
2. It detects the `login:` message and sends the configured username.
3. It detects the `Password:` prompt and sends the configured password.
4. It waits until a shell prompt is available.
5. It disables terminal echo using `stty -echo`.
6. It periodically executes shell commands to retrieve system metrics.
7. It parses the returned data and updates the OLED display.

The firmware uses a state-machine approach to manage the login process and the transition into the monitoring session.

This avoids relying on fixed delays alone when handling the login sequence.

## Collecting System Metrics from Linux

One of the interesting aspects of this project is that most of the required telemetry is already available through standard Linux pseudo-filesystems.

There is no need to install additional monitoring packages just to read these values.

### CPU Usage

CPU statistics are collected from:

```text
/proc/stat
```

The ESP32 reads the CPU counters and calculates the difference between consecutive samples.

CPU usage is calculated from the change in total CPU time and idle time:

```text
CPU Usage (%) =
    (1 - Delta Idle / Delta Total) × 100
```

Using counter differences makes it possible to calculate CPU utilization over the polling interval rather than relying on a single cumulative counter.

### Memory Usage

Memory information is collected from:

```text
/proc/meminfo
```

The calculation uses `MemTotal` and `MemAvailable` to estimate used memory:

```text
Used Memory = MemTotal - MemAvailable
```

This provides a more useful estimate of available system memory than simply subtracting `MemFree` from `MemTotal`.

### CPU Temperature

Temperature information is read from Linux thermal interfaces:

```text
/sys/class/hwmon/
/sys/class/thermal/
```

The firmware retrieves a readable numeric sensor value and converts it into a temperature.

**Important:** The first readable sensor is not necessarily the CPU temperature sensor. Depending on the hardware and kernel drivers, the correct sensor may need to be selected explicitly.

### System Uptime

System uptime is obtained from:

```text
/proc/uptime
```

The value is converted into a human-readable uptime representation for the OLED display.

### Disk Throughput

Disk statistics are collected from:

```text
/proc/diskstats
```

The ESP32 compares consecutive read and write sector counters to calculate throughput.

The implementation assumes 512-byte sectors when converting sector counts into bytes.

The monitored block device is configurable. For example:

```cpp
const char* DISK_DEV = "nvme0n1";
```

This can be changed to match the storage device on the target Linux host.

### Network Throughput

Network statistics are collected from:

```text
/proc/net/dev
```

The firmware reads the received and transmitted byte counters for the configured network interface.

By comparing consecutive samples, it calculates download and upload rates.

The interface name is configurable:

```cpp
const char* NET_IFACE = "wlan0";
```

Replace this value with the actual interface name on the target host, such as `eth0`, `enp3s0`, or `wlan0`.

## OLED Display Interface

The display is organized into two monitoring pages.

### Page 1: System Information

The first page focuses on the general operating state of the Linux host:

- CPU usage.
- CPU temperature.
- Memory usage.
- System uptime.

### Page 2: Disk and Network I/O

The second page focuses on storage and network activity:

- Disk read throughput.
- Disk write throughput.
- Network download speed.
- Network upload speed.

The firmware polls the host approximately every 1.5 seconds and switches between the display pages periodically.

This provides a compact overview without requiring a keyboard, mouse, browser, or remote monitoring dashboard.

## Linux Host Configuration

The Linux host does not need a dedicated monitoring agent, but it must expose a serial login prompt.

First, identify the available serial devices:

```bash
ls -l /dev/ttyS* /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

For example, the host may use `/dev/ttyS0` or a USB-to-serial adapter such as `/dev/ttyUSB0`.

Enable the serial login service using systemd:

```bash
sudo systemctl enable --now serial-getty@ttyS0.service
```

Replace `ttyS0` with the actual device name.

Verify the service:

```bash
systemctl status serial-getty@ttyS0.service
```

The serial configuration on the host and ESP32 must use compatible settings, including the baud rate.

The firmware uses a serial communication speed of **115200 baud**.

### UART Electrical Considerations

Use compatible 3.3 V TTL UART signals.

The connections must be crossed:

- Host TX → ESP32 RX
- Host RX → ESP32 TX
- Host GND → ESP32 GND

Do not connect a standard RS-232 voltage-level interface directly to the ESP32. Use a suitable level converter or USB-to-UART adapter where necessary.

Also note that enabling `serial-getty` on the Linux host does not automatically configure the ESP32's UART pins or serial peripheral.

## Firmware Configuration

Before flashing the firmware, update the Linux credentials and hardware identifiers to match the target system.

The configuration includes:

```cpp
const char* LINUX_USER = "your_username";
const char* LINUX_PASS = "your_password";

const char* DISK_DEV  = "nvme0n1";
const char* NET_IFACE = "wlan0";
```

The ESP32 communicates with the Linux host through the configured serial interface.

The OLED uses the following I2C configuration:

```cpp
SDA = GPIO 8
SCL = GPIO 9
Address = 0x3C
```

The display is driven using the Adafruit SSD1306 and Adafruit GFX libraries.

## Security Considerations

There is an important security consideration in this design: the ESP32 automatically logs into the Linux host using stored credentials.

Because the credentials are embedded in the firmware, anyone who can access or extract the firmware may potentially recover them.

For this reason:

- Do not use the root account.
- Create a dedicated, unprivileged monitoring account.
- Use a strong password that is not reused elsewhere.
- Restrict physical access to the UART connection.
- Avoid exposing the serial login interface to untrusted environments.

The firmware also disables terminal echo after login. This helps prevent command text from being echoed back into the serial session, but it should not be considered a replacement for proper credential protection.

## Limitations and Possible Improvements

This is a practical hardware monitoring project, but there are several areas that could be improved.

Some possible future improvements include:

- Explicit CPU temperature sensor selection.
- Support for multiple disk devices.
- Support for multiple network interfaces.
- More flexible display layouts.
- Configurable polling intervals.
- Improved UART session recovery.
- Moving the firmware from the Arduino framework to ESP-IDF.
- Better credential management.

The current implementation is intentionally lightweight and focuses on providing essential monitoring information through a small physical display.

## Conclusion

This project demonstrates how a small ESP32-C3 and OLED display can provide useful Linux system monitoring without installing a dedicated monitoring agent on the host.

By combining standard Linux interfaces such as `/proc` and `/sys` with a serial TTY connection, the microcontroller can collect system telemetry, calculate usage values, and present them on a compact display.

It is a simple approach, but a useful one for headless Linux machines and home lab environments where having a quick physical overview of system activity can be convenient.

Sometimes, a small OLED display is all you need to know whether your server is having a quiet day or quietly preparing to become a space heater.

---

**License:** GNU General Public License v3.0 (GPL-3.0).

**Project:** [Source code and project files](https://github.com/mojex/esp32-linux-monitor)


