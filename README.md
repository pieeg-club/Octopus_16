<div align="center">

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_logo.jpg" alt="Octopus 16" width="360">

**16 channels of EEG in a coin-sized sensor.**

Dry pogo-pin electrodes, two TI ADS131M08 converters and Bluetooth LE, on a 26 mm board.<br>
PiEEG-server · Windows app · Python SDK

[📖 Documentation](https://docs.pieeg.com/hardware/devices/Octopus_16/) ·
[🚀 How to Start](https://docs.pieeg.com/hardware/devices/Octopus_16/setup/) ·
[⚡ Flash firmware](https://octobridge.pieeg.com/flash) ·
[🛒 Buy](https://www.pieeg.com/hardware) ·
[💬 Discord](https://discord.gg/5Ps24p47)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_render.jpg" alt="Octopus 16 with the XIAO ESP32-S3 mounted" width="380">

</div>

> [!WARNING]
> Octopus 16 is **not a medical device** and has not been certified by any regulator for use with the human body. It is a learning and experimentation tool. You use it at your own risk.

> [!CAUTION]
> **Power bank only while worn.** The board has **no isolation** from its power supply. Never wear it while it's plugged into a computer or a wall charger. USB from a computer is only for flashing, with the board off the head. Read the [Safety page](https://docs.pieeg.com/hardware/devices/Octopus_16/safety/) and the [liability notice](https://pieeg.com/liability/).

## Software for Octopus 16

There are three ways to use the board.

| | [1. PiEEG-server](#1-pieeg-server) | [2. Windows app](#2-windows-app) | [3. Python SDK](#3-python-sdk) |
|---|---|---|---|
| **Best for** | Feeding live data to other programs, or watching in a browser | Seeing and recording EEG in a window | Writing your own Python code |
| **Coding** | None to watch, a little to use the data | None | Python |
| **You get** | Live dashboard, WebSocket data | Live channels, spectrum, sensor map and recording | Live plots, recording scripts, raw data |
| **Works on** | Windows 10 and 11 | Windows 10 and 11 | Computers with Python and Bluetooth |
| **Install** | Comes with the Windows app | Installer (.exe) | `pip install` |

No install at all: use [PiEEG Cloud or octoBridge](#in-the-browser) in Chrome or Edge.

Only one program can connect to the board at a time.

## Prepare the board

1. **Mount the XIAO ESP32-S3** on the Octopus 16 so the `5V / GND / 3V3` labels line up, and clip on the BLE antenna.
2. **Flash the firmware once** at [octobridge.pieeg.com/flash](https://octobridge.pieeg.com/flash) (Chrome or Edge, USB-C **data** cable, board off the head). It then appears as `Octopus-16-XXXX`.
3. **Power** the XIAO from a small **power bank**. The LED blinks slowly while it waits.
4. **Put it on** over **Pz** (top-back of the head), press it straight down, hold it with a strap.
5. **Connect** with one of the programs below, close your eyes and watch alpha rise.

> [!IMPORTANT]
> A XIAO mounted **180° the wrong way** still flashes and shows up on Bluetooth, but sends **no EEG data** (the LED fast double-blinks). Check the `5V / GND / 3V3` labels line up.

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_xiao_mounted.jpg" alt="XIAO ESP32-S3 mounted the right way round, with the antenna" width="420">

Full walkthrough: **[docs.pieeg.com → Octopus 16 → How to Start](https://docs.pieeg.com/hardware/devices/Octopus_16/setup/)**

## 1. PiEEG-server

The server reads the board over Bluetooth and passes the live data on. For Octopus 16 it comes **inside the [Windows app](#2-windows-app)**, so there is nothing else to install.

1. Install the Windows app and connect your board.
2. Keep the app open.
3. To watch in a browser, open **http://localhost:1617/?device=octopus16** and click **Connect**.

> [!NOTE]
> The `pip install pieeg-server` version does not support Octopus 16 yet.

### Use the live data in your own program

While the app is open, every sample is sent as JSON over a WebSocket on port 1616 (`pip install websockets`):

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:1616") as ws:
        async for message in ws:
            frame = json.loads(message)
            if "n" in frame:               # skip status messages
                print(frame["channels"])   # 16 values in microvolts

asyncio.run(main())
```

If port 1616 is already in use, the app takes the next free one: 1626, 1636 and so on. The browser page is always one number higher.

More about the server: [PiEEG-server](https://github.com/pieeg-club/PiEEG-server).

## 2. Windows app

See and record all 16 channels in one window. No browser and no Python needed.

![Start in four steps, then see the live data](images/octopus16-windows-easy-start.png)

### Install

1. Download **[PiEEG-Setup-0.52.3.exe](https://github.com/pieeg-club/Octopus_16/releases/download/v0.52.3/PiEEG-Setup-0.52.3.exe)** (64-bit Windows 10 or 11).
2. Run it. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the installer is not code-signed.

### Start

1. Power Octopus 16 from a **power bank**, and turn on Bluetooth on the computer.
2. Open **PiEEG** and choose **Octopus 16**.
3. Press **Search for boards** and pick yours.
4. Press **Connect**.

The round map shows the 16 pins of the sensor, not the whole head.

Press **Record** to save a CSV file. **File > Open recordings folder** shows your files.

No board yet? Choose **Demo signal**.

## 3. Python SDK

The scripts in this repository read the board directly over Bluetooth. Close the app before you run them.

```bash
pip install bleak matplotlib numpy scipy openpyxl pandas

python GUI/SDK_Data_Visual.py                    # live 16 channels + heatmap + FFT
python GUI/SDK_Data_Visual.py --save data.csv    # also save to CSV
python GUI/SDK_Data_Visual.py --notch 60         # 60 Hz mains (default 50)
python GUI/SDK_Data_Visual.py --demo             # synthetic data, no board

python Dataset/Visualisation.py --duration 30 --out session.xlsx   # record raw data to Excel
```

| Script | What it does |
|---|---|
| [`GUI/SDK_Data_Visual.py`](GUI/SDK_Data_Visual.py) | Live view of all 16 channels with heatmap and FFT, can save to CSV |
| [`Dataset/Visualisation.py`](Dataset/Visualisation.py) | Record raw data to Excel |
| [`Dataset/FFT.py`](Dataset/FFT.py) | Plot the spectrum of one channel from a saved file |

The scripts find the board by its Bluetooth **service UUID**, so they work whatever name it advertises. [Python SDK demo video](https://www.youtube.com/watch?v=OMOJHC0NXXE).

## In the browser

Nothing to install. Open these in Chrome or Edge.

| | Best for |
|---|---|
| **[PiEEG Cloud](https://cloud.pieeg.com)** | Dashboards, spectra, experiences, Buddy AI. Choose **PiEEG Devices** → **Octopus 16** |
| **[octoBridge](https://octobridge.pieeg.com/connect)** | Classrooms, block programs, the [OctoBio Kit](https://docs.pieeg.com/hardware/devices/OctoBio_Kit/) |
| **[JavaScript SDK](https://docs.pieeg.com/software/api/javascript-sdk/)** | Your own web app: `eeg.connectBLE({ device: 'octopus-16' })` |

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_cloud.jpg" alt="Choosing Octopus 16 in the PiEEG Cloud Session Lobby" width="600">

# Hardware

## At a glance

| | |
|---|---|
| **Channels** | 16, plus reference and ground, all in the same cluster |
| **Electrodes** | 18 dry spring-loaded pogo pins, ⌀ 4 × 11 mm, ~5.38 mm pitch |
| **Converters** | 2 × TI ADS131M08, 24-bit, simultaneous sampling, gain 4 |
| **Sample rate** | 250 SPS (8.192 MHz clock, OSR 16384) |
| **Board** | 26 mm round, 4 layers |
| **Controller** | Seeed Studio XIAO ESP32-S3 (not included) |
| **Wireless** | Bluetooth LE 5, appears as `Octopus-16-XXXX` |
| **Power** | Small 5 V power bank, ≤ 2 A, via the XIAO's USB-C |
| **Software** | [PiEEG-server](#1-pieeg-server), [Windows app](#2-windows-app), [Python SDK](#3-python-sdk), [PiEEG Cloud, octoBridge, JavaScript SDK](#in-the-browser) |

## How it works

```
 18 pogo pins ─► 2 × ADS131M08 ─► XIAO ESP32-S3 ─► Bluetooth LE
 (16 ch + REF + GND)                     ▲            │
                                         │            ├ cloud.pieeg.com
                 5 V power bank ─────────┘            ├ octobridge.pieeg.com
                                                      ├ PiEEG for Windows
                                                      ├ JavaScript SDK
                                                      └ Python SDK
```

Because the reference and ground are **inside the same cluster** as the 16 signal pins, no ear clips or distant electrodes are needed. The whole montage sits on one spot of the scalp.

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_top.jpg" alt="Octopus 16, top side with XIAO sockets" width="280"> <img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_pins.jpg" alt="Octopus 16, pogo-pin side" width="280">

## Wearing it

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_wear_back.jpg" alt="Octopus 16 worn over the back of the head" width="260"> <img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_wear_strap.jpg" alt="Strap with power bank" width="260">

| Spot | 10-20 position | Good for |
|---|---|---|
| Top-back of the head | Pz | Alpha rhythm (eyes closed), the default spot |
| Back of the head | Oz, O1, O2 | Alpha, visual activity |
| Top of the head | Cz | Motor activity |
| Forehead | Fp1, Fp2 | Blinks and eye movement |

Part the hair under the cluster and press the board **straight down**. Good contact on all 18 pins is the biggest factor in signal quality.

## Pogo pin care

- Clean the pin tips with isopropyl alcohol (IPA > 90%) and blow out dust with compressed air.
- Press the board **straight down** (90°). Never push or tilt the pins sideways under pressure.
- **Stuck pin:** a drop of IPA into the barrel, gently work the plunger with a non-metal tool, let it dry fully.
- **Never use oil or grease.** It attracts dirt and ruins the contact.

# Data and firmware

## Example signals

**Blinking test**, sensor over Fp (raw and band-pass filtered)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_blink.png" alt="Blink test with Octopus 16 over Fp" width="650">

**Alpha test**, eyes closed, sensor over Pz

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_alpha.jpg" alt="Alpha test with Octopus 16 over Pz" width="650">

**Datasets** in [`Dataset`](Dataset): `Blinking_Fp.xlsx`, `closed_eys_Pz.xlsx`, `open_yeys_Pz.xlsx` (16 channels, ~10 s each, raw ADC counts). [`FFT.py`](Dataset/FFT.py) plots the spectrum of one channel.

## BLE protocol

| | |
|---|---|
| Service | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` |
| Data (notify) | `beb5483e-36e1-4688-b7f5-ea07361b26a8` |
| Command (write + notify) | `c0de0001-36e1-4688-b7f5-ea07361b26a8` (ADC register bridge) |
| Packet | 51 bytes: `0xA0` · counter · ADC1 ch 1–8 (8 × 3 B) · ADC2 ch 9–16 (8 × 3 B) · `0xC0` |
| µV | `raw × (1.2 / 4 / 8388607) × 1e6` ≈ 0.0358 µV per count |

Details: [Specification](https://docs.pieeg.com/hardware/devices/Octopus_16/specification/).

## Firmware

| | |
|---|---|
| **Flash in the browser** | [octobridge.pieeg.com/flash](https://octobridge.pieeg.com/flash) (also [firmware.pieeg.com](https://firmware.pieeg.com/)). No port? Hold **BOOT**, tap **RESET**, release BOOT, install again. |
| **Source** (this repo) | [`Framework`](Framework): ADS131M08 driver and Arduino sketches for the XIAO ESP32-S3 (EEG + on-board FFT + Bluetooth / USB **gamepad** output) and XIAO ESP32-C3 |

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/10/octopus16_flasher.jpg" alt="Octopus-16 firmware installer" width="450">

| LED pattern | State |
|---|---|
| Solid (brief) | Booting |
| Slow blink | Advertising, waiting for an app |
| Solid | Connected and streaming |
| Fast double-blink | ADC not detected: check the XIAO orientation |

## What's in this repository

| Folder | Content |
|---|---|
| [`Framework`](Framework) | ADS131M08 driver, Arduino sketches for XIAO ESP32-S3 and ESP32-C3 |
| [`GUI`](GUI) | `SDK_Data_Visual.py`: live 16-channel view with heatmap and FFT |
| [`Dataset`](Dataset) | Blink and alpha recordings, recorder and FFT scripts |
| [`images`](images) | Images |

## Documentation

| Page | |
|---|---|
| [Octopus 16 Intro](https://docs.pieeg.com/hardware/devices/Octopus_16/) | Overview, comparison with cap-based boards |
| [What's in the Box](https://docs.pieeg.com/hardware/devices/Octopus_16/required-equipment/) | XIAO, power bank, cable, strap |
| [How to Start](https://docs.pieeg.com/hardware/devices/Octopus_16/setup/) | Step-by-step setup and first signal checks |
| [Pins & Placement](https://docs.pieeg.com/hardware/devices/Octopus_16/connections/) | Pin array, channel positions, jumpers, XIAO pin map |
| [Software](https://docs.pieeg.com/hardware/devices/Octopus_16/software/) | PiEEG Cloud, octoBridge, JavaScript and Python SDKs |
| [Signals & Datasets](https://docs.pieeg.com/hardware/devices/Octopus_16/examples/) | Example recordings and datasets |
| [Firmware](https://docs.pieeg.com/hardware/devices/Octopus_16/firmware/) | Browser flashing, LED states, building from source |
| [Specification](https://docs.pieeg.com/hardware/devices/Octopus_16/specification/) | Hardware, BLE protocol, µV conversion |
| [Troubleshooting & Care](https://docs.pieeg.com/hardware/devices/Octopus_16/troubleshooting/) | Flashing, Bluetooth, signal fixes, pogo pin care |
| [Safety](https://docs.pieeg.com/hardware/devices/Octopus_16/safety/) | Power-bank-only operation and responsible use |

## Video

[Octopus 16: start measuring EEG](https://www.youtube.com/watch?v=Yz7GLRGZNk8) · 3D models on Thingiverse: [Octopus 16](https://www.thingiverse.com/thing:7386761) · [boxes](https://www.thingiverse.com/PiEEG/designs)

## Acknowledgements

Thank you to [Dmitry](https://github.com/dmitry-sukhoruchkin) for bringing this project to life.

## Contact

- 🌐 [pieeg.com](https://pieeg.com/)
- 📖 [docs.pieeg.com](https://docs.pieeg.com/)
- 💬 [Discord](https://discord.gg/5Ps24p47)
- ✉️ [pieeg@pieeg.com](mailto:pieeg@pieeg.com)
