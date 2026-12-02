# FreeWili GUI

Desktop application for working with FreeWili boards: device console, GPIO,
I2C, SPI, UART, logic analyzer and player, Wili Blocks editor, simulator and
more.

## Download

Builds are published on the **[Releases](https://github.com/freewili/freewili-gui/releases)** page.
The current downloads for each platform are:

| Platform | Version | Download |
| --- | --- | --- |
| macOS Intel (x86_64), macOS 12+ | 0.4.3 | [freewili-gui-0.4.3-macos-x86_64.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.3/freewili-gui-0.4.3-macos-x86_64.zip) |
| macOS Apple Silicon (arm64), macOS 26.0+ | 0.4.7 | [freewili-gui-0.4.7-macos-arm64.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/freewili-gui-0.4.7-macos-arm64.zip) |
| Windows (x64) | 0.4.7 | [fwcom-0.4.7.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/fwcom-0.4.7.zip) |
| Linux (x86_64) | 0.4.7 | [fwcom-0.4.7-linux-x86_64.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/fwcom-0.4.7-linux-x86_64.zip) or [fwcom_0.4.7_amd64.deb](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/fwcom_0.4.7_amd64.deb) |

Version 0.4.7 for Windows, Linux and macOS Apple Silicon fixes the Main
firmware update on macOS, file saves that appended instead of replacing on
Linux and macOS, WiliBlocks Wait and Menu Action timing, and AI Workbench
Generate with Claude. The macOS package now carries offline maps and the
PicoScope plugin. **Mac users should move to 0.4.7 before updating Main
firmware.** FreeWili 2 firmware v12-preview.1 and later need 0.4.6 or later.
See the [0.4.7 release notes](https://github.com/freewili/freewili-gui/releases/tag/v0.4.7).

Intel Macs remain at 0.4.3. Firmware and CM0 operating-system images are
separate downloads.

**Wi-Fi & BT capture:** use a FreeWili 2 connected by USB with standard
ESP32/wifiCPU firmware **[Bottlenose v10](https://github.com/freewili/FREE-WILi2-Firmware/releases/tag/v10) or newer**. Capture is built in; the old
separate companion firmware is not required. If the explorer reports that
capture is missing, choose **Update ESP32 firmware** to open the normal updater
with wifiCPU selected. Wi-Fi capture needs the ESP32 radio free of station,
access-point and Wi-Fi scan activity. Connect Main by USB before disabling its
Wi-Fi connection; the explorer's Disconnect/Stop AP actions change saved settings
until you re-enable them. Stop AP also needs Main v10 or newer. BLE capture can
remain available while Wi-Fi is busy.

### Windows (x64)

1. Download [fwcom-0.4.7.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/fwcom-0.4.7.zip)
   and verify it against [SHA256SUMS-windows.txt](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/SHA256SUMS-windows.txt).
2. Extract it to a folder you can write to, such as your Documents or Desktop
   folder. The app stores its `data\` folder and settings next to `fwcom.exe`,
   so `C:\Program Files` will not work.
3. Run `fwcom.exe`.

Notes:

- The build is not code-signed, so Windows SmartScreen warns on first launch.
  Choose **More info**, then **Run anyway**.
- A GPU driver with Vulkan support is required.
- The ZIP includes the C/C++ Wasm compiler, OneWili Python sources/examples,
  map tools, tutorial video libraries, and Linux Imager helper.
- Python Run/Debug requires Python 3.10+ with pip. Initial setup needs internet
  access for debugpy and the included OneWili package's dependencies.
- Display recovery through the built-in debug probe requires separately
  installed Raspberry Pi OpenOCD with RP2350 scripts. The Main recovery-loader
  path does not need it.
- PicoScope hardware requires its PicoSDK runtime and device driver. HackRF
  is not included in this package. Rust Wasm requires a separate Rust toolchain.
- Read the [0.4.7 release notes](https://github.com/freewili/freewili-gui/releases/tag/v0.4.7)
  for what changed.

### Linux applications on FreeWili 2

Use [WiliCM0BSP](https://github.com/freewili/wilicm0bsp) for examples, agent
instructions, the CM0 driver, and a pinned [OneWili](https://github.com/freewili/onewili)
API. Put applications in the CM0 Linux **`/home/apps/` folder** for easy
launching from Linux Apps. The GUI's CM0 shell, file transfer, and Python tools
require compatible Main firmware and a CM0 image with the matching bridge.

### Linux (x86_64)

Install the [Debian package](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/fwcom_0.4.7_amd64.deb)
with `sudo apt install ./fwcom_0.4.7_amd64.deb`, which pulls in the system libraries and adds
a launcher, or use the portable ZIP. Verify either against
[SHA256SUMS-linux.txt](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/SHA256SUMS-linux.txt).

1. Download `fwcom-0.4.7-linux-x86_64.zip` and extract it to a folder you can write to (for example your home directory). The app writes its `data/` folder and settings next to the `fwcom` binary; if that folder is read-only it falls back to `~/.local/share/fwcom`.
2. Install the system libraries the build links against. On Debian 13:
   `sudo apt install libavcodec61 libavformat61 libavutil59 libswresample5 libswscale8 libsqlite3-0 libegl1 libssl3t64 libbrotli1 libudev1 libglib2.0-0t64 libcurl4t64 libdbus-1-3 libgomp1 libvulkan1 libx11-6 libxrandr2`
   (older Ubuntu releases ship different FFmpeg package versions; the exact sonames the binary needs are listed in `README-linux.txt` inside the zip.)
3. Run `./fwcom`.

Notes:

- Built against Debian 13-era libraries (FFmpeg 7, glibc 2.38 or newer, libstdc++ 14). Older distributions are not verified.
- Requires a GPU driver with Vulkan support.
- Unlike the Windows zip, FFmpeg and OpenSSL are not bundled; they come from the distribution packages above.
- Optional at runtime: `libsecret-1-0` (remembers the AI API key), `xdg-utils` (Open-folder buttons), `pulseview` (Logic Analyzer VCD hand-off), `python3` + `python3-debugpy` (Python editor Run/Debug).
- `desktop/` inside the zip has a `.desktop` entry and icon if you want a launcher.
- The C-to-WASM compiler toolchain (`config/wiliclang`) is Windows-only for now; on Linux the WASM editor looks for a `wiliclang` on `$PATH`.
- Includes OneWili Python sources and examples; Python itself is a system dependency.
- Firmware Updater requires USB permissions and a mounted recovery volume
  (`udisks2` when no desktop automounter is available). Display's debug-probe
  fallback requires Raspberry Pi OpenOCD with `rp2350.cfg`; OpenOCD is not bundled.
- See [0.4.7 release notes](https://github.com/freewili/freewili-gui/releases/tag/v0.4.7)
  for what changed.

### macOS (Intel / x86_64)

For Intel Macs running macOS 12 Monterey or later, use
[freewili-gui-0.4.3-macos-x86_64.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.3/freewili-gui-0.4.3-macos-x86_64.zip)
and verify it against
[SHA256SUMS-macos-x86_64.txt](https://github.com/freewili/freewili-gui/releases/download/v0.4.3/SHA256SUMS-macos-x86_64.txt).
See the [Intel release notes](https://github.com/freewili/freewili-gui/releases/tag/v0.4.3)
for installation details and known limitations.

### macOS (Apple Silicon / arm64)

Requires an Apple Silicon Mac running macOS 26.0 or later. This build does not
run on Intel Macs.

1. Download [freewili-gui-0.4.7-macos-arm64.zip](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/freewili-gui-0.4.7-macos-arm64.zip)
   and verify it against [SHA256SUMS-macos.txt](https://github.com/freewili/freewili-gui/releases/download/v0.4.7/SHA256SUMS-macos.txt).
2. Extract the ZIP and move **FreeWili GUI.app** to Applications.

Notes:

- This build is ad-hoc signed, not Developer ID signed or notarized. If macOS
  blocks the first launch, open **System Settings > Privacy & Security** and
  choose **Open Anyway**. Signing and notarization are still outstanding.
- Python 3.13, its debugger, the OneWili API, Clang, wasm-ld, and runtime
  libraries are bundled. Homebrew is not required for the included tools.
- Projects and settings are stored in
  `~/Library/Application Support/FreeWili GUI/`.
- Raspberry Pi OpenOCD with RP2350 scripts is bundled for Display debug-probe
  recovery.
- An OG running ogfw connected over USB on a Mac. The OG **Firmware** tab, the
  Wi-Fi connection and network search have not yet been run against hardware
  on a Mac.
- Mac SD-reader authorization is fixed, but complete SD imaging and subsequent
  Linux boot remain unverified.
- A Main firmware update asks for an administrator password, because it
  writes to the board's recovery disk directly. In 0.4.7 the Firmware Updater
  installed Main, Display and wifiCPU on a FreeWili 2 from the packaged app.
- The PicoScope plugin is included; the hardware needs its PicoSDK runtime.
  The HackRF plugin is not included. See the
  [0.4.7 release notes](https://github.com/freewili/freewili-gui/releases/tag/v0.4.7).

## Creating plugins

FreeWili GUI loads native plugins: dockable views, Graphical Panel controls
and MCP tools written in C or C++ against the
**[FreeWili GUI SDK](https://github.com/freewili/freewiligui-sdk)**. The SDK
repository has the quick start, the API reference, a plugin template and
complete examples (a Canvas gauge, a panel control, a FreeWili dashboard with
device discovery and asynchronous jobs).

To install a plugin, copy its library (`.dll`, `.so` or `.dylib`) into the
`plugins` folder beside the executable, or into the `plugins` folder of the
application's data directory, then open **Setup > Manage plugins** to see its
status, picture and help, and to enable or reload it. A plugin must be built
for the same configuration as the application (the released builds are
Release builds); the loader reports a mismatch in Manage plugins.

## Release notes

See [CHANGELOG.md](CHANGELOG.md).

## Reporting problems

Open an issue on this repository and include the release version shown on the
app's Welcome screen, your operating system and version, and what you were
doing when the problem occurred.
