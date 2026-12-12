English | [Türkçe](README.tr.md)

# Ekran Işık Kontrol

> ⬇️ **Download:** [Windows (ZIP)](https://github.com/bengutamga/EkranIsikKontrol/releases/latest/download/EkranIsikKontrol.zip)

Ekran Işık Kontrol is a lightweight Windows program with a Turkish interface. It lets you adjust the brightness of a desktop monitor with a single slider, in the same way as on a phone. It also brings the Windows display settings, the night light and the mouse lighting together in one window.

![Screenshot of Ekran Işık Kontrol](docs/ekran-goruntusu.jpg)

- It does not need to be installed. It runs with .NET Framework 4.8, which is already included in Windows 10 and Windows 11.
- It does not need administrator permission.
- It has no telemetry, needs no account and does not connect to the internet.

## Usage

1. Download the `EkranIsikKontrol.zip` file from the [Releases](../../releases) page and extract it to a folder.
2. Run `EkranIsikKontrol.exe`. Because the program is not signed, Windows SmartScreen may show a warning. In that case, click **More info → Run anyway** (on Turkish Windows: "Ek bilgi → Yine de çalıştır").
3. A sun icon appears next to the clock. **Click** the icon to open the quick panel, and **double-click** it to open the full window.
   If the icon is among the hidden icons (^), you can drag it onto the taskbar.
4. If you want the program to start with Windows, open the "Ayarlar" (Settings) page and turn on "Windows açılınca başlat" (Start when Windows starts).

## Features

**Monitor (through DDC/CI, over the cable)**
- Brightness, contrast, the monitor's own color temperature presets, the monitor speaker volume, and the input source (HDMI or DisplayPort).
- The program only shows the options that the monitor itself reports that it supports.
- When you move a slider quickly, only the last value is sent to the monitor. When a monitor is connected or disconnected, the program scans the monitors again.

**Windows display settings**
- Resolution and refresh rate. After a change, if you do not click "Kalsın" (Keep) within 15 seconds, the previous setting is restored.

**Night light**
- Turns the Windows night light on or off and adjusts its color temperature (1200K to 6500K).
  Windows does not offer an official interface for this, so the program uses the setting value that Windows stores in the registry.

**Mouse lighting (SteelSeries Rival 3)**
- Color and brightness. The program runs an [OpenRGB](https://openrgb.org) server in the background, without opening a window.
- The program uses its own settings folder for OpenRGB and turns on only the mouse detector. It does not change the keyboard, the motherboard or the RAM.
- OpenRGB is not included with the program. Download the "Portable (.zip)" version from [openrgb.org](https://openrgb.org/releases.html)
  and extract it to a folder named `OpenRGB` next to `EkranIsikKontrol.exe`, or select `OpenRGB.exe` on the "Ayarlar" (Settings) page.
- If SteelSeries GG is running, it may change the mouse color back to its own setting. To prevent this, turn off the mouse lighting in SteelSeries GG.

**Profiles**
- Three profiles are included: "Gündüz" (Day), "Gece" (Night) and "Oyun" (Game). You can save your current settings as a new profile, and you can update or delete profiles.

**Reporting a problem**
- On the "Ayarlar" (Settings) page, click "Hata raporunu kopyala" (Copy error report). This copies information about the monitor, the display, the night light and the mouse, together with the latest log lines, to the clipboard.
- The settings and the log are stored in `%APPDATA%\EkranIsikKontrol`.

## Known limitations

- The brightness cannot be changed if DDC/CI is turned off in the monitor's menu, or if the monitor is connected through some USB or docking station adapters.
- If the lighting of the case fans is connected to the case's own control box, no program can change it.
- This program does not control keyboards. For the Corsair K55 keyboard, use [K55 Kontrol](https://github.com/bengutamga/K55Kontrol).

## Building

You need the Visual Studio 2022 build tools (MSBuild). `derle.cmd` builds and runs the unit tests, and then builds the application
as `bin\EkranIsikKontrol.exe`. `bin\DonanimTesti.exe` tests reading and writing on a real monitor and reverts every change it makes.

## Acknowledgements

- The decoding of the night light registry format is based on the [sem-reg](https://crates.io/crates/sem-reg) library (MIT/Apache-2.0).
- The mouse lighting uses the [OpenRGB](https://openrgb.org) SDK protocol.

> This project is not affiliated with ASUS, SteelSeries, OpenRGB or Microsoft. These names are used only to identify compatible hardware.
