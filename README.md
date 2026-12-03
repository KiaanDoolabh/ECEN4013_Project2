# ECEN 4013 Project 2 – Group 8: Pico 2 GPS/IMU Data Logger

A portable data logger built on a Raspberry Pi Pico 2. It reads position from a GPS
module and orientation and motion from a 9-DOF IMU. It records everything to CSV files
on a micro SD card and sends live readings to a laptop over USB or Bluetooth. A desktop
GUI shows the live data.

- **GPS:** latitude, longitude, elevation, speed, satellites, UTC time
- **IMU:** acceleration, angular velocity, magnetic field, and yaw/pitch/roll from the sensor's own fusion
- **SD card:** recording starts and stops on command, with a new `LOGnnn.CSV` file for each recording
- **Wired or wireless:** USB serial, HC-06 Bluetooth, or both, switchable while running
- **Battery powered:** runs from a 5 V LiPo boost; with no USB attached, everything goes over Bluetooth
- **Desktop GUI:** live GPS and IMU fields, SD card status, and Start/Stop Recording ([gui/README.md](gui/README.md))

---

## Hardware

| Part | Purpose | Interface |
|---|---|---|
| Raspberry Pi Pico 2 (RP2350) | Microcontroller | – |
| Adafruit Mini GPS PA1010D | GPS position and time | I2C, address `0x10` |
| Adafruit BNO085 9-DOF IMU | Orientation and motion | I2C, address `0x4A` (`0x4B` if DI is bridged) |
| HC-06 Bluetooth module | Wireless serial link | UART, 9600 baud |
| Adafruit Micro SD SPI/SDIO breakout | Data logging | SPI, with card detect |
| 5 V LiPo USB boost board + 1-cell LiPo | Portable power | VSYS |

## Wiring

All GP numbers are Pico GPIO numbers; the physical pin is in brackets.

| Device pin | Pico 2 pin |
|---|---|
| **GPS** VIN / GND | 3V3(OUT) [36] / GND |
| **GPS** SDA / SCL | GP4 [6] / GP5 [7] |
| **IMU** VIN / GND | 3V3(OUT) [36] / GND |
| **IMU** SDA / SCL | GP4 [6] / GP5 [7] (shared with the GPS) |
| **HC-06** VCC / GND | VSYS [39] / GND |
| **HC-06** TXD → | GP1 [2] (UART0 RX) |
| **HC-06** RXD ← | GP0 [1] (UART0 TX) |
| **SD** 3V / GND | 3V3(OUT) [36] / GND |
| **SD** CLK | GP18 [24] |
| **SD** SI | GP19 [25] |
| **SD** SO | GP16 [21] |
| **SD** CS | GP17 [22] |
| **SD** DET (card detect) | GP22 [29] |
| **Boost** 5V / GND | VSYS [39] / GND |

Notes:
- The GPS and IMU share one I2C bus. Both breakouts have pull-up resistors, and they can be daisy-chained with STEMMA QT cables.
- Leave the BNO085's P0, P1, INT and RST unconnected. P0 and P1 low select I2C mode.
- The HC-06 needs 3.6–6 V on VCC, so it's powered from VSYS, not 3V3.
- **The SD card is 3.3 V only.** Never connect it to VSYS or VBUS.
- **VSYS accepts at most 5.5 V.** Use a regulated 5 V source; 4× AA alkaline (about 6 V when new) is too much.
- If the boost board and USB will be connected at the same time, put a Schottky diode (e.g. 1N5817) between the boost's 5V and VSYS, or unplug the boost while programming.

## Repository layout

| Path | Contents |
|---|---|
| `Senior_Design_1.cpp` | Main program: startup, commands, LED patterns, logging and streaming |
| `gps.hpp` / `gps.cpp` | PA1010D driver and NMEA parser (RMC, GGA, GSV) |
| `imu.hpp` / `imu.cpp` | BNO085 driver (SHTP over I2C): rotation vector, accelerometer, gyroscope, magnetometer |
| `console.hpp` / `console.cpp` | USB / Bluetooth output routing and command input |
| `logger.hpp` / `logger.cpp` | SD card CSV logger: card detect, file numbering, start/stop |
| `hw_config.c` | SD card pin configuration for the FatFs library |
| `lib/sd_fatfs/` | [no-OS-FatFS-SD-SDIO-SPI-RPi-Pico](https://github.com/carlk3/no-OS-FatFS-SD-SDIO-SPI-RPi-Pico) v3.6.2 (git submodule) |
| `gui/` | Desktop GUI in Python + PySide6 (see [gui/README.md](gui/README.md)) |

## Getting the code

The SD card library is a git submodule, so clone with `--recurse-submodules`:

```
git clone --recurse-submodules https://github.com/KiaanDoolabh/ECEN4013_Project2.git
```

If you already cloned without it, run this inside the folder:

```
git submodule update --init
```

## Building and flashing the firmware

The project uses the **Raspberry Pi Pico** extension for VS Code (Pico SDK 2.3.1, board `pico2`).

1. Open the folder in VS Code and let the Pico extension configure it.
2. Build with the extension's **Compile** button. The firmware is written to `build/Senior_Design_1.uf2`.
3. Flash it, either way:
   - hold **BOOTSEL** while plugging in the USB cable, then copy the `.uf2` file onto the **RP2350** drive that appears; or
   - click **Run** in the Pico extension.

If you have a **Pico 2 W**, change `PICO_BOARD` in `CMakeLists.txt` to `pico2_w` and delete the `build` folder before rebuilding.

## Using the device

### Serial connection

- **USB:** open the Pico's COM port in a serial monitor (VS Code Serial Monitor, PuTTY, ...). On USB power, the Pico waits up to 3 s at boot for a monitor to connect.
- **Bluetooth:** pair with **HC-06** (PIN `1234` or `0000`). Open the port Windows lists as **Outgoing** under *More Bluetooth settings → COM Ports*, at 9600 baud.

The startup message lists what was found: the I2C devices on the bus, the GPS, the IMU, the SD card state and the power source. Type `s` to show it again, for example after connecting over Bluetooth.

### Commands

Type a single letter on either connection:

| Key | Action |
|---|---|
| `r` | Start recording to the SD card (a new file) |
| `t` | Stop recording and close the file (safe to remove the card) |
| `u` / `b` / `a` | Send output over USB only / Bluetooth only / both (default: both) |
| `s` | Show the startup information again |
| `g` / `x` | Start / stop the machine-readable data stream used by the GUI |

"USB only" falls back to Bluetooth when no USB serial monitor is connected, for example on battery.

### LED

| Pattern | Meaning |
|---|---|
| Short blink every 2 s | Standby, not recording |
| Heartbeat (or the pattern picked with BOOTSEL) | Recording |
| Triple flash, then a pause | Recording is on but nothing can be written: no card or a card error |

Pressing **BOOTSEL** while the program runs cycles the recording pattern (heartbeat, Morse "GROUP 8", strobe).

### Recording

- Nothing is written until recording is started, with `r` or the GUI's **Start Recording** button.
- Each recording creates the next unused file name: `LOG000.CSV`, `LOG001.CSV`, … up to `LOG999.CSV`.
- If the card is pulled out during a recording, putting a card back in starts a new file automatically.
- Rows are written 4 times a second, and the file is saved to the card once a second, so pulling the card loses at most the last second.
- The card can be FAT32 or exFAT. At 4 rows/s a file grows by about 2 MB per hour.
- Once the GPS has a fix, the Pico's clock is set from it, so files created after that get the correct date on a computer.

## CSV format

One row per reading. Position columns are left blank while the GPS has no fix.

| Column | Unit / meaning |
|---|---|
| `uptime_ms` | Milliseconds since the Pico started |
| `utc_date`, `utc_time` | GPS date and time (UTC), `YYYY-MM-DD` and `HH:MM:SS` |
| `gps_fix` | 1 = position fix, 0 = searching |
| `latitude`, `longitude` | Decimal degrees (south/west negative) |
| `altitude_m` | Elevation above mean sea level, m |
| `satellites`, `sats_in_view` | Satellites used in the fix / visible |
| `hdop` | Horizontal dilution of precision (lower is better) |
| `speed_knots`, `course_deg` | Ground speed (1 kn = 1.852 km/h) and direction of travel |
| `yaw_deg`, `pitch_deg`, `roll_deg` | Orientation in degrees (see below) |
| `heading_accuracy` | IMU's confidence in yaw: 0 unreliable, 1 low, 2 medium, 3 high |
| `accel_x`, `accel_y`, `accel_z` | Acceleration, m/s², including gravity |
| `gyro_x`, `gyro_y`, `gyro_z` | Angular velocity, rad/s |
| `mag_x`, `mag_y`, `mag_z` | Magnetic field, µT (calibrated) |
| `temp_c` | Pico chip temperature, °C |

**Orientation:** the axes are the X/Y arrows printed on the BNO085 board. Pitch and roll are
relative to level. Yaw is relative to **magnetic** north in an East-North-Up frame:
0° when the X arrow points east, +90° when it points north, increasing counterclockwise
as seen from above. The compass heading of the X arrow is `90° − yaw`. Yaw is only
trustworthy once `heading_accuracy` reaches 2 or 3. To calibrate, move the board slowly
through all orientations (a figure-8 works) away from metal, magnets and laptops.

## Desktop GUI

See [gui/README.md](gui/README.md) for details. In short, with Python 3.10+ installed:

```
.\gui\run.bat
```

The first run sets up a Python environment and installs PySide6 and pyserial. Choose the
Pico's port and press **Start Display**. Close any serial monitor using that port first.

## Branches

- **`main`:** the finished, working version described in this README.
- **`experiments`:** extra GUI features being tried out: a 3D orientation viewer, a
  satellites tab (sky plot and globe), a live street/satellite map with an *Open in Google
  Maps* button, and times shown in US Central. It needs its own firmware build; flash
  `main` again before a demo.

## Troubleshooting

| Problem | Fix |
|---|---|
| `IMU : NOT FOUND` or `GPS : NOT FOUND` | Check the `I2C bus` line in the startup message. A missing address means a wiring problem: check power, swapped SDA/SCL, breadboard rows, unsoldered header pins. |
| GPS shows `0 sats in view` | GPS doesn't work indoors. Go outside with the antenna (the square ceramic patch) facing up; the first fix takes 30 s to a few minutes. |
| Yaw is wrong or drifts | Calibrate (see *Orientation* above) and keep the IMU away from metal and electronics. |
| `SD card: can't start logging (...)` | `FR_NOT_READY` means a wiring problem or loose card. `FR_NO_FILESYSTEM` means the card needs formatting (FAT32/exFAT). |
| GUI says it can't open the port | Another program (usually the Serial Monitor) has it open. Close it and try again. |
| `.\run.bat` is not recognized | The terminal isn't in the `gui` folder. Use `.\gui\run.bat` from the project folder. |
| `activate` blocked by PowerShell | Don't activate; use `run.bat` or `.venv\Scripts\python main.py`. |
| Pico won't power up from the boost | The boost board needs a LiPo cell connected, and its micro-USB port is a charging input, not an output. |
| Bluetooth connects but shows nothing | Use the **Outgoing** COM port. The HC-06 LED should be on steadily, not blinking. |
