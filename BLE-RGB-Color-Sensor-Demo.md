## Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Hardware Wiring](#hardware-wiring)
- [ESP32 Firmware](#esp32-firmware)
- [PC Program (Python)](#pc-program-python)
- [Running the Demo](#running-the-demo)
- [Using a Different Sensor](#using-a-different-sensor)
- [Troubleshooting](#troubleshooting)

---

## Overview

This demo builds a complete, working BLE data-acquisition pipeline using an ESP32 and a **TCS34725 RGB color sensor**: the ESP32 reads real color data over I2C and streams it to a PC over BLE Notify, and a Python program on the PC scans, connects, receives, and plots the data live. It's meant to be used directly — clone it, wire up the sensor, flash it, run the PC script, and you have a working end-to-end wearable BLE demo to build on.

**Confirmed working output** — ESP32 side (I2C scan finds the sensor, sensor initializes, BLE starts advertising):

![ESP32 Serial Monitor output](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/esp32_serial_output.png)

PC side (connected, receiving live R/G/B readings, plotting them in real time):

![PC live plot output](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/pc_live_plot.png)

---

## Architecture

```mermaid
flowchart LR
    subgraph ESP32
        A[TCS34725 sensor] -->|I2C| B[Read R/G/B]
        B --> C[BLE Characteristic]
        C --> D[BLE Notify]
    end
    D -->|Bluetooth Low Energy| E[PC: Bleak scan/connect/subscribe]
    E --> F[Parse R/G/B bytes]
    F --> G[Matplotlib live plot]
```

- **ESP32**: advertises as `Wearable_BLE_Test`, exposes one GATT service with one Notify characteristic, and pushes 3 bytes (R, G, B — each 0-255) once every 500 ms while a client is connected.
- **PC**: a single Python script (`bleak` + `matplotlib`) does the scan → connect → subscribe → receive → parse → plot loop automatically.

---

## Hardware Wiring

**Sensor**: [Adafruit TCS34725](https://www.adafruit.com/product/1334) breakout (I2C).

| TCS34725 pin | Connect to        |
|--------------|--------------------|
| VIN          | ESP32 3.3V         |
| GND          | ESP32 GND          |
| SDA          | an I2C-capable GPIO (see note below) |
| SCL          | an I2C-capable GPIO (see note below) |
| LED          | leave unconnected (onboard LED defaults to on) |
| INT          | leave unconnected (not used) |

> **⚠️ Don't copy GPIO numbers blindly across boards.** Different ESP32 variants (classic ESP32, S2, S3, C3, C6, ...) and different board vendors do **not** share the same default I2C pins, and some boards (especially "Nano"-form-factor clones) print position labels like `D5`/`A3` on the silkscreen rather than the chip's actual `GPIO`/`IO` number — and a breadboard's own printed row numbers (e.g. 1-30) are *not* GPIO numbers either. Always check the pinout diagram for your **specific board model** (search the exact chip printed on the module, e.g. `ESP32-C6-WROOM-1`), and set the pins explicitly in code with `Wire.begin(sda, scl)` rather than relying on a board's default.
>
> Before wiring up the sensor and running the full firmware, it's worth flashing a bare **I2C bus scanner** sketch first (no sensor library needed) to confirm the bus works and the sensor answers at its address (`0x29` for TCS34725):
>
> ```arduino
> #include <Wire.h>
>
> void setup() {
>   Serial.begin(115200);
>   delay(1000);
>   Wire.begin(21, 22); // change to match your wiring
>   Serial.println("I2C Scanner starting...");
> }
>
> void loop() {
>   byte error, address;
>   int devicesFound = 0;
>   for (address = 1; address < 127; address++) {
>     Wire.beginTransmission(address);
>     error = Wire.endTransmission();
>     if (error == 0) {
>       Serial.print("Device found at address 0x");
>       if (address < 16) Serial.print("0");
>       Serial.println(address, HEX);
>       devicesFound++;
>     }
>   }
>   if (devicesFound == 0) Serial.println("No I2C devices found.");
>   delay(3000);
> }
> ```
>
> Seeing `Device found at address 0x29` confirms the wiring is correct before you move on to the full firmware below — this isolates "wiring problem" from "code problem" and saves a lot of debugging time.

---

## ESP32 Firmware

Requirements before flashing:

1. Install ESP32 board support (**Tools → Board → Boards Manager**, search `esp32`, install the package by **Espressif Systems** — not "Arduino ESP32 Boards"). Use a recent version (≥ 3.0.0) if your chip is a newer variant (C3/C6/S3/...), since older versions may not list it.
2. **Tools → Board → esp32 →** select the entry matching your exact chip (e.g. `ESP32 Dev Module` for classic ESP32, `ESP32C6 Dev Module` for C6, `ESP32S3 Dev Module` for S3). Picking the wrong entry can cause the IDE to try uploading with the wrong protocol entirely (e.g. `dfu-util` instead of the normal `esptool` serial upload).
3. If your chip has **native USB** (S2/S3/C3/C6/H2), check **Tools → USB CDC On Boot → Enabled**, otherwise `Serial.print()` output won't be routed over the USB port and the Serial Monitor will stay blank even though the firmware is running fine.
4. **Sketch → Include Library → Manage Libraries...**, search **Adafruit TCS34725**, install it (accept installing its dependency, **Adafruit BusIO**, if prompted).

Firmware (`BLE_Wearable_Demo.ino`):

```arduino
// BLE Wearable Demo - ESP32 firmware
//
// Reads real RGB color data from a TCS34725 sensor and streams it to the
// PC over BLE Notify.
//
// Libraries: built-in "ESP32 BLE Arduino" (BLEDevice / BLEServer / BLE2902)
//            "Adafruit TCS34725" (Library Manager; pulls in Adafruit BusIO)

#include <Arduino.h>
#include <Wire.h>
#include <Adafruit_TCS34725.h>
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

#define DEVICE_NAME         "Wearable_BLE_Test"
#define SERVICE_UUID        "12345678-1234-1234-1234-1234567890ab"
#define CHARACTERISTIC_UUID "abcd1234-ab12-cd34-ef56-1234567890ab"

Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);

BLECharacteristic *colorCharacteristic = nullptr;
BLEServer *bleServer = nullptr;
volatile bool deviceConnected = false;

class ServerCallbacks : public BLEServerCallbacks {
  void onConnect(BLEServer *server) override {
    deviceConnected = true;
    Serial.println("PC connected.");
  }

  void onDisconnect(BLEServer *server) override {
    deviceConnected = false;
    Serial.println("PC disconnected. Restarting advertising...");
    delay(200);
    server->getAdvertising()->start();
  }
};

void setup() {
  Serial.begin(115200);

  Wire.begin(21, 22); // change to match your board's actual wiring

  if (!tcs.begin()) {
    Serial.println("TCS34725 not found. Check wiring.");
    while (1) {
      delay(1000);
    }
  }
  Serial.println("TCS34725 sensor initialized.");

  float r0, g0, b0;
  tcs.getRGB(&r0, &g0, &b0);
  Serial.printf("Initial reading - R: %.0f  G: %.0f  B: %.0f\n", r0, g0, b0);

  BLEDevice::init(DEVICE_NAME);

  bleServer = BLEDevice::createServer();
  bleServer->setCallbacks(new ServerCallbacks());

  BLEService *service = bleServer->createService(SERVICE_UUID);

  colorCharacteristic = service->createCharacteristic(
      CHARACTERISTIC_UUID,
      BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_NOTIFY);
  colorCharacteristic->addDescriptor(new BLE2902());

  service->start();

  BLEAdvertising *advertising = BLEDevice::getAdvertising();
  advertising->addServiceUUID(SERVICE_UUID);
  advertising->setScanResponse(true);
  advertising->setMinPreferred(0x06);
  advertising->setMinPreferred(0x12);
  BLEDevice::startAdvertising();

  Serial.print("BLE advertising started as: ");
  Serial.println(DEVICE_NAME);
}

void loop() {
  if (deviceConnected) {
    float r, g, b;
    tcs.getRGB(&r, &g, &b); // normalized 0-255 per channel

    uint8_t payload[3];
    payload[0] = (uint8_t)constrain(r, 0, 255);
    payload[1] = (uint8_t)constrain(g, 0, 255);
    payload[2] = (uint8_t)constrain(b, 0, 255);

    colorCharacteristic->setValue(payload, 3);
    colorCharacteristic->notify();

    Serial.printf("R: %3d  G: %3d  B: %3d\n", payload[0], payload[1], payload[2]);
  }

  delay(500);
}
```

### Explanation

- `deviceConnected` is toggled by the `ServerCallbacks` methods, which run when a PC client connects/disconnects. `onDisconnect` restarts advertising (BLE stops advertising once connected, and won't resume on its own).
- `tcs.getRGB(&r, &g, &b)` returns each channel already normalized to 0-255 (not the raw 16-bit sensor counts), which is convenient for sending as single bytes.
- Every 500 ms, while a client is connected, the 3-byte `[R, G, B]` payload is written to the characteristic and pushed with `notify()`.

---

## PC Program (Python)

Single script, `main.py`, using [`bleak`](https://github.com/hbldh/bleak) (cross-platform BLE library — works on Windows, macOS, and Linux without code changes) and `matplotlib`:

```python
"""BLE Wearable Demo - PC side.

scan -> discover ESP32 -> connect -> subscribe Notify
-> receive -> parse -> print -> live plot
"""

import asyncio
import sys
from collections import deque

import matplotlib.pyplot as plt
from bleak import BleakClient, BleakScanner

DEVICE_NAME = "Wearable_BLE_Test"
CHARACTERISTIC_UUID = "abcd1234-ab12-cd34-ef56-1234567890ab"

MAX_POINTS = 60  # seconds of history shown on the plot


async def find_device(timeout: float = 10.0):
    print(f"Scanning for '{DEVICE_NAME}' ...")
    device = await BleakScanner.find_device_by_name(DEVICE_NAME, timeout=timeout)
    if device is None:
        print(f"Device '{DEVICE_NAME}' not found. Is the ESP32 powered on "
              "and advertising?")
        sys.exit(1)
    print(f"Found device: {device.name} [{device.address}]")
    return device


async def main():
    device = await find_device()

    times = deque(maxlen=MAX_POINTS)
    reds = deque(maxlen=MAX_POINTS)
    greens = deque(maxlen=MAX_POINTS)
    blues = deque(maxlen=MAX_POINTS)
    t = 0

    plt.ion()
    fig, ax = plt.subplots()
    (r_line,) = ax.plot([], [], "r-", label="R")
    (g_line,) = ax.plot([], [], "g-", label="G")
    (b_line,) = ax.plot([], [], "b-", label="B")
    ax.set_xlabel("Time (samples)")
    ax.set_ylabel("Color value (0-255)")
    ax.set_title(f"Live RGB Color - {DEVICE_NAME}")
    ax.set_ylim(0, 255)
    ax.legend(loc="upper right")
    fig.show()

    def handle_notification(_sender, data: bytearray):
        nonlocal t
        r, g, b = data[0], data[1], data[2]
        print(f"R: {r:3d}  G: {g:3d}  B: {b:3d}")

        times.append(t)
        reds.append(r)
        greens.append(g)
        blues.append(b)
        t += 1

        r_line.set_data(list(times), list(reds))
        g_line.set_data(list(times), list(greens))
        b_line.set_data(list(times), list(blues))
        ax.set_xlim(max(0, t - MAX_POINTS), max(MAX_POINTS, t))
        fig.canvas.draw_idle()
        fig.canvas.flush_events()

    async with BleakClient(device) as client:
        print(f"Connected to {DEVICE_NAME}")
        await client.start_notify(CHARACTERISTIC_UUID, handle_notification)
        try:
            while client.is_connected:
                await asyncio.sleep(0.2)
                plt.pause(0.001)
        except KeyboardInterrupt:
            pass
        finally:
            await client.stop_notify(CHARACTERISTIC_UUID)

    print("Disconnected.")


if __name__ == "__main__":
    asyncio.run(main())
```

`requirements.txt`:
```
bleak>=0.21
matplotlib>=3.7
```

---

## Running the Demo

**Windows (PowerShell):**
```powershell
cd path\to\pc
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

**macOS (Terminal):**
```bash
cd path/to/pc
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
python3 main.py
```

> On macOS, the first run will prompt you to grant your terminal app Bluetooth permission — allow it, or `bleak` won't find any devices. You can check/grant this later under **System Settings → Privacy & Security → Bluetooth**.

On subsequent runs you only need to re-activate the virtual environment (`.venv\Scripts\activate` / `source .venv/bin/activate`) and run the script again — no need to recreate the venv or reinstall dependencies.

Once running, hold a colorful object a few millimeters to 1 cm above the sensor and watch the R/G/B values and the live plot change.

---

## Using a Different Sensor

This demo hard-codes a simple I2C RGB sensor (TCS34725) to keep it easy to follow, but the BLE plumbing (advertising, service, characteristic, Notify, and all of the PC-side scan/connect/subscribe/plot code) is generic — it doesn't know or care what the bytes it carries actually mean. If your sensor is different, here's what actually needs to change:

**On the ESP32 (`.ino`):**
- **Library + object**: swap `#include <Adafruit_TCS34725.h>` and the `Adafruit_TCS34725 tcs(...)` object for your sensor's library and object (e.g. `Adafruit_MPU6050`, `DHT`, a custom analog read, etc.).
- **Bus setup**: if your sensor is I2C, keep `Wire.begin(sda, scl)` but check its address and pins in its own datasheet/library docs. If it's SPI, analog, or a digital protocol (like the TCS3200's frequency output), the whole read mechanism is different — see the wiring note in [Hardware Wiring](#hardware-wiring) about not assuming pin numbers transfer between boards/sensors.
- **The read + payload in `loop()`**: replace `tcs.getRGB(&r, &g, &b)` and the 3-byte `payload[]` with however many values your sensor produces, in whatever byte layout makes sense (e.g. a `uint16_t` needs 2 bytes; multiple values just get packed into a longer array). `colorCharacteristic->setValue(payload, N)` just needs `N` to match how many bytes you're sending.
- Everything else — `BLEDevice::init`, service/characteristic creation, `addDescriptor(new BLE2902())`, advertising, and the connect/disconnect callbacks — stays exactly the same regardless of sensor.

**On the PC (`main.py`):**
- `handle_notification` currently does `r, g, b = data[0], data[1], data[2]` — change this to however you parse your new payload (e.g. `struct.unpack` for multi-byte values like `uint16_t`/`float`).
- Update the plot: line count, `ax.set_ylabel`/`ax.set_ylim` ranges, and legend labels to match your new data.
- `DEVICE_NAME` and `CHARACTERISTIC_UUID` only need to change if you also change them in the `.ino` — they must always match between the two sides.

This mirrors the general pattern for wearable prototyping worth remembering: **the BLE link and the sensor are independent — build and test the BLE link once, then swap sensors by only touching the read/payload code on each side.**

---

## Troubleshooting

Issues we actually ran into while building this (in the order you're likely to hit them):

1. **`Missing FQBN (Fully Qualified Board Name)`** — no board selected under **Tools → Board**. This is purely a compile-target setting; it doesn't require the board to be physically connected.
2. **Upload fails with `dfu-util: No DFU capable USB device available`** — the board selected under Tools → Board uploads via DFU (e.g. official "Arduino Nano ESP32", which is an S3-based board with a DFU bootloader), which doesn't match your actual hardware. Re-check the exact chip printed on your module and select the matching board entry — a plain ESP32/S3/C6 devkit uploads via `esptool` over serial, not DFU.
3. **Upload fails with `pySerial ... Write timeout`** — the board didn't enter bootloader/download mode. Try holding **BOOT**, tapping **RESET/EN** once, releasing **BOOT**, then immediately clicking Upload. Also close any open Serial Monitor on that port first, and try a different USB cable (some cables are power-only, no data lines).
4. **Serial Monitor stays completely blank, even after pressing Reset, even though upload succeeds** — on native-USB chips (S2/S3/C3/C6/H2), check **Tools → USB CDC On Boot → Enabled**. Without it, `Serial` output is routed to unconnected UART0 pins instead of the USB port, so nothing ever appears no matter how many times you reset the board — upload itself is unaffected since it uses a lower-level mechanism.
5. **`TCS34725 not found`, wiring "looks correct"** — flash the standalone I2C scanner sketch (see [Hardware Wiring](#hardware-wiring)) to check the bus independently of any library. If it also finds nothing, suspect: wrong GPIO numbers (see the note above about board-specific pinouts and "Nano"-style boards where silkscreen position ≠ actual GPIO), a bad/loose jumper wire, or power (VIN/GND) not actually reaching the sensor — verify with a multimeter if available.
6. **`Device 'Wearable_BLE_Test' not found` on the PC side** — make sure the ESP32 Serial Monitor has actually shown `BLE advertising started as: Wearable_BLE_Test` first; PC-side scanning can't find a device that isn't advertising yet. Also check the PC's Bluetooth is on, and that the ESP32 isn't already connected to something else (e.g. a phone app like nRF Connect), which stops advertising.
