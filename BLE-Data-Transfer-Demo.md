## Contents
- [Overview](#overview)
- [How BLE Works Here](#how-ble-works-here)
- [Architecture](#architecture)
- [ESP32 Firmware: the BLE side](#esp32-firmware-the-ble-side)
- [PC Program: the BLE side](#pc-program-the-ble-side)
- [The Sensor Used in This Demo](#the-sensor-used-in-this-demo)
- [Running the Demo](#running-the-demo)
- [Using a Different Sensor](#using-a-different-sensor)
- [Troubleshooting](#troubleshooting)

---

## Overview

This is a demo of **Bluetooth Low Energy (BLE) data transfer** between an ESP32 and a PC, in **both directions**: how to advertise a device, define a GATT service with characteristics, push data ESP32 → PC with Notify, accept data PC → ESP32 with Write, and have a PC (Python + `bleak`) scan for the device, connect, subscribe, receive, *and send* in real time.

The sensor used to generate real data here — a TCS34725 RGB color sensor — is **genuinely arbitrary**. It just happened to be the sensor on hand to have *something real* flowing through the pipe instead of random numbers. The actual point of this demo, and the part worth reading closely, is the **BLE mechanism itself**: Advertising, Service, Characteristic, Notify, and how a PC scans for and subscribes to a BLE peripheral. Swap in a completely different sensor — or no sensor at all, e.g. just send a counter or `millis()` — and everything below about BLE still applies unchanged. See [Using a Different Sensor](#using-a-different-sensor) for exactly what would need to change (short version: almost nothing about the BLE code).

**Confirmed working output** — ESP32 side (BLE starts advertising):

![ESP32 Serial Monitor output](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/esp32_serial_output.png)

PC side (connected, receiving live data over Notify, plotting it in real time):

![PC live plot output](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/pc_live_plot.png)

---

## How BLE Works Here

A few core BLE concepts this demo puts into practice:

- **Advertising**: before anything can connect, a BLE device broadcasts small packets announcing "I exist, here's my name" (`Wearable_BLE_Test` in this demo). This is *all* a scanner sees before connecting — it's how a PC finds the device in the first place.
- **GATT Service & Characteristic**: once connected, a BLE device organizes its data as a **Service** (a logical grouping, identified by a UUID) containing one or more **Characteristics** (the actual data slots, each with its own UUID). Think of the Service as a folder and Characteristics as the files inside it. This demo defines one Service with one Characteristic.
- **Notify**: a Characteristic can be configured so the peripheral (ESP32) *pushes* new values to the connected central (PC) whenever it wants, instead of the PC having to repeatedly ask ("poll") for new data. This is what makes a live, real-time stream possible instead of one-off reads.
- **Write**: the reverse direction — a Characteristic can also be configured so the central (PC) can send data *to* the peripheral (ESP32). This demo uses a second Characteristic just for this, so the PC can type a message and have the ESP32 receive and print it — the same GATT connection carries data both ways, just through two different Characteristics (one Notify, one Write).
- **UUIDs**: every Service and Characteristic is identified by a UUID (a long unique ID), not a name — both sides (ESP32 firmware and PC script) must use the exact same UUIDs to find each other's data, which is why the demo defines `SERVICE_UUID`/`CHARACTERISTIC_UUID` as constants shared conceptually between the two programs.
- **Central vs. Peripheral**: the ESP32 is the **peripheral** (it advertises, and waits to be connected to). The PC is the **central** (it scans and initiates the connection). This is the typical role split for a wearable/sensor talking to a phone or laptop.

---

## Architecture

```mermaid
flowchart LR
    subgraph ESP32["ESP32 (BLE Peripheral)"]
        A[Sensor reading] --> B[Color Characteristic]
        B --> C[Notify]
        H[onWrite callback] --> I[Serial.println]
        G[Command Characteristic] --> H
    end
    C -->|Notify: ESP32 to PC| D["PC (BLE Central): Bleak"]
    D --> E[Parse bytes]
    E --> F[Matplotlib live plot]
    D -->|"input() at Send>"| J[write_gatt_char]
    J -->|Write: PC to ESP32| G
```

- **ESP32**: advertises as `Wearable_BLE_Test`, exposes one GATT service with **two** characteristics — a Notify one it pushes sensor bytes through every 500 ms, and a Write one it listens on for text from the PC. *What the Notify bytes mean is entirely up to whatever is generating them* — see [The Sensor Used in This Demo](#the-sensor-used-in-this-demo).
- **PC**: a single Python script (`bleak` + `matplotlib`) does the scan → connect → subscribe → receive → parse → plot loop automatically, while also running an input prompt (`Send>`) concurrently that writes whatever you type to the ESP32's Command characteristic.

---

## ESP32 Firmware: the BLE side

Requirements before flashing (generic to any ESP32 + BLE project, nothing sensor-specific yet):

1. Install ESP32 board support (**Tools → Board → Boards Manager**, search `esp32`, install the package by **Espressif Systems** — not "Arduino ESP32 Boards"). Use a recent version (≥ 3.0.0) if your chip is a newer variant (C3/C6/S3/...), since older versions may not list it.
2. **Tools → Board → esp32 →** select the entry matching your exact chip (e.g. `ESP32 Dev Module` for classic ESP32, `ESP32C6 Dev Module` for C6, `ESP32S3 Dev Module` for S3). Picking the wrong entry can cause the IDE to try uploading with the wrong protocol entirely (e.g. `dfu-util` instead of the normal `esptool` serial upload).
3. If your chip has **native USB** (S2/S3/C3/C6/H2), check **Tools → USB CDC On Boot → Enabled**, otherwise `Serial.print()` output won't be routed over the USB port and the Serial Monitor will stay blank even though the firmware is running fine.

(There's one more, sensor-specific library install step — see [The Sensor Used in This Demo](#the-sensor-used-in-this-demo).)

Full firmware (`BLE_Wearable_Demo.ino`) — the **BLE-related lines are what matter here**; the handful of sensor-specific lines are called out below and are the only ones you'd swap for a different sensor:

```arduino
// BLE Wearable Demo - ESP32 firmware
//
// Reads real RGB color data from a TCS34725 sensor and streams it to the
// PC over BLE Notify, and accepts text messages back from the PC over a
// second, Write-only characteristic.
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
// Separate characteristic for PC -> ESP32 messages (write-only).
#define COMMAND_CHARACTERISTIC_UUID "abcd1234-ab12-cd34-ef56-1234567890ac"

Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);

BLECharacteristic *colorCharacteristic = nullptr;
BLECharacteristic *commandCharacteristic = nullptr;
BLEServer *bleServer = nullptr;
volatile bool deviceConnected = false;

class CommandCallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic *characteristic) override {
    String value = characteristic->getValue();
    Serial.print("Received from PC: ");
    Serial.println(value);
  }
};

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

  commandCharacteristic = service->createCharacteristic(
      COMMAND_CHARACTERISTIC_UUID,
      BLECharacteristic::PROPERTY_WRITE);
  commandCharacteristic->setCallbacks(new CommandCallbacks());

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

### The BLE API, step by step

This is the part of the code that matters regardless of what sensor (if any) you use:

- `BLEDevice::init(DEVICE_NAME)` — starts the BLE stack and sets the device's advertised name.
- `BLEDevice::createServer()` + `setCallbacks(new ServerCallbacks())` — creates the local GATT server and registers callbacks for connect/disconnect events.
- `server->createService(SERVICE_UUID)` — defines the GATT **Service** (the "folder"), identified by a UUID you make up.
- `service->createCharacteristic(CHARACTERISTIC_UUID, PROPERTY_READ | PROPERTY_NOTIFY)` — defines the Notify **Characteristic** (the "file" inside the folder) that carries sensor data, with its own UUID.
- `colorCharacteristic->addDescriptor(new BLE2902())` — adds the CCCD descriptor a Characteristic needs before Notify will actually work; this is boilerplate you always need for Notify.
- `service->createCharacteristic(COMMAND_CHARACTERISTIC_UUID, PROPERTY_WRITE)` — defines a **second** Characteristic, this one for the opposite direction: the PC writes to it, the ESP32 receives.
- `commandCharacteristic->setCallbacks(new CommandCallbacks())` + `CommandCallbacks::onWrite(...)` — registers a callback that fires automatically whenever the PC writes to that Characteristic; `characteristic->getValue()` retrieves exactly the bytes the PC sent.
- `advertising->addServiceUUID(SERVICE_UUID)` + `BLEDevice::startAdvertising()` — starts broadcasting "I exist, here's my Service" so a PC scanner can find it.
- `deviceConnected` is toggled by the `ServerCallbacks` methods (`onConnect`/`onDisconnect`), which fire when a PC client connects/disconnects. `onDisconnect` explicitly restarts advertising — BLE stops advertising once a client connects, and won't resume on its own after they disconnect.
- `colorCharacteristic->setValue(payload, N)` + `->notify()` — this is the "send data to PC" step: write `N` bytes into the Characteristic, then push them immediately via Notify (instead of waiting for the PC to ask).

**Sensor-specific lines** (only these would change for a different sensor — see [Using a Different Sensor](#using-a-different-sensor)): the `Adafruit_TCS34725` include/object, `Wire.begin(21, 22)`, `tcs.begin()`, and the two `tcs.getRGB(...)` calls that fill `r`/`g`/`b` before they get packed into `payload[]`. Everything to do with `commandCharacteristic`/`CommandCallbacks` is BLE plumbing, not sensor-specific — it stays as-is no matter what sensor you use.

---

## PC Program: the BLE side

Single script, `main.py`, using [`bleak`](https://github.com/hbldh/bleak) (cross-platform BLE library — works on Windows, macOS, and Linux without code changes) and `matplotlib`. Again, the **BLE calls are the point**; only `handle_notification`'s parsing and the plot setup are sensor-specific.

```python
"""BLE Wearable Demo - PC side.

scan -> discover ESP32 -> connect -> subscribe Notify
-> receive -> parse -> print -> live plot

Also runs a concurrent "Send>" prompt that writes typed text to the
ESP32's command characteristic (PC -> ESP32 direction).
"""

import asyncio
import sys
from collections import deque

import matplotlib.pyplot as plt
from bleak import BleakClient, BleakScanner

DEVICE_NAME = "Wearable_BLE_Test"
CHARACTERISTIC_UUID = "abcd1234-ab12-cd34-ef56-1234567890ab"
COMMAND_CHARACTERISTIC_UUID = "abcd1234-ab12-cd34-ef56-1234567890ac"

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


async def send_loop(client: BleakClient):
    """Read lines from stdin and write each one to the ESP32 as a command."""
    loop = asyncio.get_event_loop()
    while client.is_connected:
        text = await loop.run_in_executor(None, input, "Send> ")
        if not text:
            continue
        await client.write_gatt_char(COMMAND_CHARACTERISTIC_UUID, text.encode())
        print(f"Sent: {text}")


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
        # Not printed here: it would flood the terminal and collide with
        # the "Send>" input prompt below. The live plot already shows it.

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

        sender = asyncio.ensure_future(send_loop(client))
        try:
            while client.is_connected:
                await asyncio.sleep(0.2)
                plt.pause(0.001)
        except KeyboardInterrupt:
            pass
        finally:
            sender.cancel()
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

### The `bleak` API, step by step

- `BleakScanner.find_device_by_name(DEVICE_NAME, timeout=...)` — this is the **scan** step: listens for BLE advertising packets and returns the matching device once it sees one named `Wearable_BLE_Test`. This is the PC-side counterpart to the ESP32's `BLEDevice::startAdvertising()`.
- `BleakClient(device)` used as an `async with` context manager — this is the **connect** step; the connection is automatically closed when the `with` block exits.
- `client.start_notify(CHARACTERISTIC_UUID, handle_notification)` — this is the **subscribe** step: tells the ESP32 (via the CCCD descriptor set up in the firmware) to start pushing Notify updates, and registers `handle_notification` as the callback that runs every time one arrives. `CHARACTERISTIC_UUID` here must be the exact same UUID as `CHARACTERISTIC_UUID` in the `.ino`.
- `handle_notification(_sender, data: bytearray)` — this callback *is* the receive step; `data` is exactly the raw bytes the ESP32 sent via `setValue()`/`notify()`. Everything inside this function about what `data[0]`, `data[1]`, `data[2]` mean is sensor-specific parsing, not BLE.
- `client.write_gatt_char(COMMAND_CHARACTERISTIC_UUID, text.encode())` — this is the **write** step, the reverse direction: sends raw bytes from the PC to the ESP32's Command characteristic (received there by the `onWrite` callback in the `.ino`). `text.encode()` turns the Python string into bytes, since BLE only carries bytes.
- `send_loop` runs `input("Send> ")` inside `loop.run_in_executor(...)` so the blocking keyboard read doesn't freeze the rest of the program (the notification handling and plot updates keep running concurrently via `asyncio.ensure_future(send_loop(client))`).
- `client.stop_notify(...)` — unsubscribes cleanly before disconnecting.

**Sensor-specific lines** (only these would change for different data): `r, g, b = data[0], data[1], data[2]` and everything below it that's building the R/G/B plot (line setup, `ax.set_ylabel`, `ax.set_ylim`, legend labels). Everything about `send_loop`/`write_gatt_char` is BLE plumbing and applies unchanged no matter what data you're streaming.

---

## The Sensor Used in This Demo

The sensor in this demo — an [Adafruit TCS34725](https://www.adafruit.com/product/1334) RGB color sensor breakout (I2C) — was simply what was on hand to generate real, changing data instead of random numbers, to prove the full BLE pipeline above with something meaningful. Nothing about the choice is special; see [Using a Different Sensor](#using-a-different-sensor) if you want to swap it for whatever you have.

**Extra library needed** (on top of the generic ESP32 setup above): **Sketch → Include Library → Manage Libraries...**, search **Adafruit TCS34725**, install it (accept installing its dependency, **Adafruit BusIO**, if prompted).

**Wiring:**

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
> Seeing `Device found at address 0x29` confirms the wiring is correct before you move on to the full firmware — this isolates "wiring problem" from "code problem" and saves a lot of debugging time.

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

### Testing the PC → ESP32 direction

Once connected, the terminal shows a `Send>` prompt waiting for input. Type anything and press Enter — it's written to the ESP32 over BLE, and the ESP32's Serial Monitor should immediately print what it received:

PowerShell, after typing and sending a message:

![PowerShell showing a sent message](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/pc_send_command.png)

Arduino Serial Monitor, receiving that same message:

![Serial Monitor showing the received message](https://raw.githubusercontent.com/rabihyounes/Wearables/main/images/BLE_RGB_Color_Sensor_Demo/esp32_receive_command.png)

> **Known quirk, not a bug**: `input()` runs in a background thread so it doesn't block the plot/notifications. If you press **Ctrl+C** while sitting at the `Send>` prompt, the program can look stuck — Python waits for that background thread to finish before it can fully exit, and the thread is still blocked waiting for you to type. Press **Enter** once more at the leftover `Send>` prompt and it will exit normally.

---

## Using a Different Sensor

This demo hard-codes a simple I2C RGB sensor (TCS34725) to keep it easy to follow, but the BLE plumbing (advertising, service, characteristic, Notify, and all of the PC-side scan/connect/subscribe/plot code) is generic — it doesn't know or care what the bytes it carries actually mean. If your sensor is different, here's what actually needs to change:

**On the ESP32 (`.ino`):**
- **Library + object**: swap `#include <Adafruit_TCS34725.h>` and the `Adafruit_TCS34725 tcs(...)` object for your sensor's library and object (e.g. `Adafruit_MPU6050`, `DHT`, a custom analog read, etc.).
- **Bus setup**: if your sensor is I2C, keep `Wire.begin(sda, scl)` but check its address and pins in its own datasheet/library docs. If it's SPI, analog, or a digital protocol (like the TCS3200's frequency output), the whole read mechanism is different — see the wiring note in [The Sensor Used in This Demo](#the-sensor-used-in-this-demo) about not assuming pin numbers transfer between boards/sensors.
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
5. **`TCS34725 not found`, wiring "looks correct"** — flash the standalone I2C scanner sketch (see [The Sensor Used in This Demo](#the-sensor-used-in-this-demo)) to check the bus independently of any library. If it also finds nothing, suspect: wrong GPIO numbers (see the note above about board-specific pinouts and "Nano"-style boards where silkscreen position ≠ actual GPIO), a bad/loose jumper wire, or power (VIN/GND) not actually reaching the sensor — verify with a multimeter if available.
6. **`Device 'Wearable_BLE_Test' not found` on the PC side** — make sure the ESP32 Serial Monitor has actually shown `BLE advertising started as: Wearable_BLE_Test` first; PC-side scanning can't find a device that isn't advertising yet. Also check the PC's Bluetooth is on, and that the ESP32 isn't already connected to something else (e.g. a phone app like nRF Connect), which stops advertising.
