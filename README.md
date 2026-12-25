# Tandem: use an Android tablet as a second monitor for Windows (free, USB)

Tandem turns an Android tablet or phone into a real extra monitor for a Windows
PC over a USB cable, with touch and pen input, up to 120 Hz, portrait or landscape.
It is free and open source (MIT), with no account, no subscription and no ads.
(Formerly called FreeDisplay; installing Tandem replaces it and keeps your settings.)

**[Download the latest release](https://github.com/sykrmzffr/Tandem/releases/latest)** · [Website](https://sykrmzffr.github.io/Tandem/) · [FAQ](#faq)

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## How it works

```
Windows (host/)                                   Tablet (android/)
Virtual Display Driver monitor
  -> DXGI Desktop Duplication + GPU NV12 convert
  -> H.264: AMD AMF / NVIDIA NVENC / Media Foundation  --USB (adb reverse)-->  MediaCodec low-latency decode
<- touch (InjectTouchInput), pen (as mouse)        <-- touch/stylus events --  full-screen view at 120 Hz
```

The host detects the tablet, installs/updates the app over adb, launches it
and starts streaming. Wire format: [PROTOCOL.md](PROTOCOL.md).

## Requirements

- A Windows 11 PC, 64-bit (Windows 10 version 2004 or newer should work but is
  untested). Any GPU: AMD and NVIDIA use their own encoders, Intel and others
  use Windows' Media Foundation encoder.
- An Android tablet or phone with Android 8.0 or newer, any size, shape or
  resolution.
- A USB cable that carries data (some charging-only cables do not).

## Quick start (download from GitHub)

1. Open the [latest release](https://github.com/sykrmzffr/Tandem/releases/latest)
   and download **Tandem.exe**. (The **Tandem.apk** there is only needed
   to install the tablet app by hand; the PC app installs it for you.)
2. Run `Tandem.exe`. Windows SmartScreen may say it "protected your PC"
   because the program is new and unsigned: click **More info > Run anyway**.
3. Choose **Yes** to install. When it offers the extra-screen driver, choose
   **Yes** and allow the administrator prompt, then restart the PC when asked.
4. On the tablet, turn on USB debugging (see [Set up the tablet](#set-up-the-tablet-once)).
5. Plug the tablet in and tap **Allow** on its USB debugging prompt. Tandem
   installs and opens its tablet app, and the tablet becomes a second screen.
6. Arrange the screen in **Windows Settings > System > Display**, and click the
   Tandem tray icon for settings.

The first time you use a tablet whose resolution Tandem has not seen, the
picture is scaled to fit and Tandem asks you to restart Windows once; after
that the screen matches the tablet pixel for pixel.

## Install (Windows)

1. Run `Tandem.exe` and choose **Yes**. It installs for your user into
   `%LOCALAPPDATA%\Programs\Tandem`, adds a Start menu shortcut and an
   Apps & Features entry, and starts with Windows. Choose **No** to run it once
   without installing.
2. If [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver)
   (which creates the extra screen) is missing, Tandem offers to install
   the copy it includes. Windows asks for administrator permission once, then
   you restart the PC. Without the driver, Tandem mirrors the main screen.
3. Tandem now runs in the notification area (tray).

The included driver gets a settings file (`C:\VirtualDisplayDriver\vdd_settings.xml`)
with common screen shapes (16:9, 20:9, 16:10, 4:3, 3:2) in landscape and portrait
at 60 and 120 Hz. When a tablet's exact resolution is missing, Tandem adds
it (keeping the last two tablets' sizes; the driver only handles about 48 modes)
and asks for one restart; until then it scales the closest shape. A driver you
installed yourself, with your own settings file, is used as it is.

Silent options: `Tandem.exe --install --quiet` (skips the driver),
`Tandem.exe --uninstall --quiet`. Uninstall normally from
**Settings > Apps > Installed apps > Tandem**; it offers to remove the
driver too if Tandem installed it.

## Set up the tablet (once)

1. **Settings > About tablet**: tap **OS version** (Xiaomi) or **Build number**
   (most others) 7 times to unlock Developer options.
2. **Developer options**: turn on **USB debugging**. On Xiaomi, also turn on
   **USB debugging (Security settings)** and **Install via USB** so input and
   automatic app updates work.
3. Plug the tablet into the PC and tap **Allow** on the USB debugging prompt
   (tick "Always allow from this computer").

Tandem then installs its tablet app by itself and opens it. After that,
plugging in the cable is all it takes. To install the tablet app by hand,
copy `Tandem.apk` (from the release, or `dist\tablet\` when building) to
the tablet and open it.

If the tablet is not detected: try another cable or USB port, make sure the
prompt on the tablet was allowed, and set the USB mode to **File transfer**.
Some brands (e.g. Samsung) need their USB driver on Windows for USB debugging.

## Use

Opening Tandem shows its settings window (when it starts with Windows it only
puts its icon in the notification area). Click the tray icon (or start Tandem
again from the Start menu) for the
settings window; right-click it for the same options as a menu, plus **Quit**:

- **Display driver** line: whether the driver that makes the extra screen is
  installed and running, and whether the tablet's screen is on. If something is
  wrong it says what to do, with a button for it (**Install display driver**,
  **Open Device Manager** or **Restart PC**). Tandem keeps checking while it
  waits for a tablet.

- **Stream to tablet**: the main switch. Turn it off to keep the tablet plugged
  in (charging, copying files) without it being a screen: the stream stops,
  windows move back to the main screen and the tablet's screen leaves the
  desktop, as on an unplug. The tablet shows **Paused on the PC** and may go to
  sleep. Turn it on again and the screen, the stream and the windows come back.
  The switch is remembered, also across restarts, so Tandem never starts
  streaming again behind your back; while it is off, the tablet, the tray icon
  and the settings window all say so.
- **Touch input / Pen input**: turn tablet input on or off (applies instantly).
- **Video quality**: Sharp (full resolution), Balanced (75%, default),
  Fastest (50%). Lower = less latency, softer text.
- **Battery saver**: When on battery, Always, or Off (default). It runs the
  virtual monitor, the stream and the tablet screen at 60 Hz instead of up to
  120 Hz. Turning it on or off (or plugging in the charger) restarts the
  stream for a moment, so the refresh rate is only changed before capture starts.
  On Xiaomi tablets, set **Settings > Display > Refresh rate** to 120 Hz, or
  the system limits apps to 90 Hz.
- **Turn off the tablet screen when it disconnects** (on by default): when the
  cable is unplugged, or the tablet app is closed for 3 seconds, Tandem
  switches Windows to "PC screen only" (as Win+P does), so the extra screen is
  gone and windows and the pointer stay on the main screen. Plugging the tablet
  back in restores Extend (or Duplicate). With another monitor attached, only
  the tablet's screen is turned off (as "Disconnect this display" in Windows
  Settings does), so that monitor stays on and keeps its resolution. In
  Duplicate mode the tablet's screen is left as it is. The driver itself stays installed
  and running: switching it off and on froze Windows in testing.
- Whenever the tablet connects and its screen is off (for example because a
  monitor was plugged in meanwhile and Windows brought back a setup without the
  tablet), Tandem turns it back on where it was, unless you picked "PC screen
  only".
- **Move windows back to the tablet when it reconnects** (on by default): the
  windows that were on the tablet screen return to their places on it, unless
  you moved, minimized or closed them in the meantime.
- **Orientation**: Auto (follows the tablet), Landscape or Portrait. The
  virtual monitor switches to the matching shape. Android 16 lets large
  tablets ignore an app's rotation request, so when the tablet's screen is the
  other way round, the tablet app turns the picture itself; turn the tablet
  to read it, and touch and pen follow.
- **Screen mode**: Extend (tablet is a second screen) or Duplicate (mirror),
  the same as Win+P; the stream follows within a second or two, also when you
  use Win+P.
- **Check for updates**: looks for a newer release on GitHub and, if there is
  one, downloads and installs it (Tandem restarts and keeps your settings; the
  tablet app updates the next time it connects). The tablet's waiting screen
  has a **Check for updates** button too.
- Tandem also looks for a newer release by itself: half a minute after it
  starts and then once a day (one small request to GitHub, nothing about you
  is sent). When there is one it asks: **Install now**, **Later** (asks again
  the next day) or **Skip this version**. Without internet it stays quiet.
- **Send feedback**: opens a new issue on GitHub in your browser, already
  filled in with the Tandem and Windows versions, GPU and encoder, your
  screens, the display driver's state, the tablet's model and the last lines
  of the log. Your Windows user name and the tablet's serial number are taken
  out. Nothing is sent until you press **Submit** on that page, and you can
  edit everything first. You need a (free) GitHub account. **Open log folder**
  in the same box takes you to the full log, to attach it. The tablet's
  waiting screen has **Report a problem**, which does the same with the
  tablet's details.
- **Start with Windows**, **Open log**.
- **Restart app** restarts Tandem on the PC; **Restart tablet app** closes and
  reopens the app on the tablet (for example when its picture is stuck).

When Tandem closes (Quit, uninstall, Windows shutting down or signing out), it
moves the windows back and turns the tablet's screen off, so no empty screen is
left behind. If that screen was already on before Tandem started (you or
another app turned it on), Tandem leaves it as it found it. Restarting or
updating Tandem keeps the screen and the windows on it.

`Tandem.exe --move-windows-back` does the window move by hand.

Arrange the extra monitor in **Windows Settings > System > Display** like any monitor.

Settings: `%APPDATA%\Tandem\settings.ini`. Log: `%APPDATA%\Tandem\host.log`.

Command-line options for testing: `--console`, `--list`, `--display N`,
`--fps N`, `--bitrate Mbps`, `--scale PERCENT`, `--encoder auto|amf|nvenc|mf`,
`--no-install`. [TESTING.md](TESTING.md) lists the release checklist and the
test-only build used for cases that cannot be staged by hand.

## Build

Needs Visual Studio 2022 C++ build tools, the Android SDK and Android Studio
(or JDK 17+ and Gradle).

```powershell
.\build-all.ps1
```

This builds the tablet app and then `host\out\Tandem.exe`, which has the
tablet app and adb (from SDK platform-tools) embedded. The result is copied to
`dist\Tandem.exe`; `dist\tablet\Tandem.apk` is for manual installs.
`host\out\Tandem.exe` runs in place without offering to install, because
`Tandem.apk` sits next to it.

Official releases sign the tablet app with the project's release key, which is
kept outside this repository. To sign your own builds, set the Gradle property
`freedisplay.signing` (for example in `%USERPROFILE%\.gradle\gradle.properties`)
to a properties file with `storeFile`, `storePassword`, `keyAlias` and
`keyPassword`; without it, builds use your local debug key. Tandem replaces
a tablet app signed with a different key automatically.

## Encoder selection

`auto` picks by the GPU that renders the captured monitor: AMD -> AMF
(ultra-low-latency), NVIDIA -> NVENC (ultra-low-latency), anything else (or if
those fail) -> Media Foundation.

## Tools

- `host/tools/bench.ps1`: latency benchmark (needs `animate.exe`).
- `host/tools/traytest.ps1`: end-to-end test of the tray menu with adb swipes.
- `host/tools/nvenctest.cpp`: NVENC speed test without changing displays.
- `host/tools/touchtest.cpp`, `pentest.cpp`: input-injection diagnostics.

## FAQ

**Is Tandem free?** Yes. It is MIT-licensed and has no trial, account or subscription.

**Does it work over Wi-Fi?** Not yet. For now Tandem is wired only, over a USB cable (through adb).

**What do I need?** A 64-bit Windows 11 PC (Windows 10 2004+ should work but is untested) and an Android 8.0+ tablet or phone with USB debugging on. Any GPU works: AMD and NVIDIA use their own encoders, others use Windows' Media Foundation.

**Does it support touch and a stylus?** Yes. Touch is injected as Windows touch input and the pen works as a mouse.

**Is it an alternative to SuperDisplay, Spacedesk or Duet Display?** It does the same job (an Android tablet as a second Windows screen over USB) as a free, open-source app. Tandem is a clean-room project and contains no SuperDisplay code.

**How do I install it?** Download `Tandem.exe` from the releases page, run it, plug in the tablet and tap Allow on its USB debugging prompt. See [Quick start](#quick-start-download-from-github).

## License

Tandem is MIT licensed (see [LICENSE](LICENSE)). It is an independent
project written from scratch: it contains no code from, and is not affiliated
with, any commercial second-screen app. It is provided as is, without warranty.

## Third-party

- `host/third_party/amf`: AMD AMF SDK headers (MIT, see its LICENSE.txt).
- `host/third_party/nvenc`: NVENC API headers from FFmpeg nv-codec-headers (MIT).
- `Tandem.exe` bundles `adb` from the Android SDK Platform-Tools (Apache
  License 2.0, part of the Android Open Source Project); its NOTICE.txt is
  installed next to it in `adb\`.
- `host/third_party/vdd`: the unmodified, signed Virtual Display Driver package
  (MttVDD 23.40.36.27) by VirtualDrivers / MikeTheTech, MIT license (see its
  LICENSE.txt, also installed next to the driver). Tandem installs it only
  when no copy is present.
