# MFJ-998 Controller

**A native Windows controller for the MFJ-998 IntelliTuner automatic antenna tuner**

![Windows x64](https://img.shields.io/badge/Windows-x64-blue.svg)
![Portable](https://img.shields.io/badge/portable-no%20installer-green.svg)
![Preview](https://img.shields.io/badge/status-preview-orange.svg)
[![Downloads](https://img.shields.io/github/downloads/ve3nsv/MFJ998-Controller/total?label=downloads)](../../releases)
[![Donate](https://img.shields.io/badge/Donate-PayPal-0070ba.svg?logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=T9PAP9BK4UK7W&no_recurring=0&currency_code=CAD)

See and control your MFJ-998 from your PC over its rear RS-232 port: power, SWR, L and C, antenna, bypass and tuning in one window. One small program, with nothing to install and no internet connection needed.

**Current version: 0.7.20 (preview)** | [Download](../../releases) | [▶ Watch the demo](https://www.youtube.com/watch?v=zizsLWKifvU) | [Report a problem](../../issues)

![MFJ-998 Controller in demo mode](docs/screenshot.png)

*Demo mode with simulated data*

---

## Highlights

- **Live meters**: forward power, reflected power and SWR, as arcs or digits, with peak hold and a 15-second chart
- **Matching network**: see L, C and the capacitor side, and step them one at a time
- **TUNE, BYPASS, RESTORE and STORE** from the PC, with the result read back where the tuner allows it
- **Tune results**: final SWR, frequency, L, C and how long the tune took
- **Hard-to-miss warnings**: a flashing display while tuning or in bypass, red if the tuner bypassed itself
- **Amplifier status**: shows when the tuner allows or blocks amplifier keying, and the likely reason
- **Antenna, Auto/Semi, StickyTune** and most tuner settings
- **Connects by itself** at start after the first successful connection
- **Mini view, always on top, and an activity log** you can export
- **Demo mode**: try it without a tuner

## Screenshots

**Digital meters**: click a meter to switch between arcs and digits

![Dashboard with digital meters](docs/digital.png)

**Mini view**: only the readings, to keep beside your other programs

![Mini view](docs/mini.png)

**Settings**: connection, app options and tuner setup

![Settings page](docs/settings.png)

*All screenshots are from demo mode with simulated data.*

## Built to be careful

- Starts in monitor mode. It only reads until you press **Enable controls**.
- Network changes are refused while you transmit; TUNE needs a steady 5–20 W carrier.
- An uncertain command is never repeated automatically.
- It can't key your transmitter, and it is **not a substitute for hardware protection**.

## What you need

- An indoor MFJ-998 with its rear RS-232 port set to **4800 baud**
- A 64-bit Windows PC with a serial port or USB-to-serial adapter

Developed and tested with **one MFJ-998, firmware 1208**. The tuner needs **firmware 1031 (2010) or later**: according to MFJ's firmware history, older versions have no remote control. Versions other than 1208 are untested; reports are welcome. Once connected, the app shows the tuner's firmware version at the lower right.

## Getting started

1. Download the ZIP from [Releases](../../releases) and extract it.
2. Close any other program using the tuner's COM port, and stop transmitting.
3. Run `MFJ998.exe`. It isn't code-signed, so Windows may show a warning. You can compare the file with `SHA256.txt`.
4. In **Settings**, choose your COM port and press **Connect**.
5. Compare the readings with the tuner's display before you enable controls.

`Quick-start.txt` in the ZIP has the full guide.

## Privacy

The app makes no network connections. Settings and optional logs stay on your PC.

## Support the project

The app is free, and donations are optional. If it's useful in your shack, you can support it here:

[![Donate with PayPal](https://img.shields.io/badge/Donate%20with-PayPal-0070ba.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=T9PAP9BK4UK7W&no_recurring=0&currency_code=CAD)

## Good to know

This is an independent amateur radio project, not affiliated with or endorsed by MFJ Enterprises. MFJ and IntelliTuner are names of their respective owner. It is a preview provided as is, without warranty. Always follow your tuner, radio and amplifier manuals.

This page offers the Windows program; the source code is not included.

73
