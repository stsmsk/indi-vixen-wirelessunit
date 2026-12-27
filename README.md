# INDI Vixen Wireless Unit

Experimental INDI telescope and guider driver for the Vixen Wireless Unit.
The current release is **0.1.139** and has been developed for an SXP2 mount,
Wireless Unit firmware 2.60, Raspberry Pi OS Trixie, and INDI 2.2.3.1
(public INDI API version 2.2.3).

## Public Field Test Release

[![Release](https://img.shields.io/badge/release-v0.1.139-blue)](https://github.com/stsmsk/indi-vixen-wirelessunit/releases/tag/v0.1.139)
[![Status](https://img.shields.io/badge/status-field%20testing-orange)](https://github.com/stsmsk/indi-vixen-wirelessunit/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-green)](COPYING)

A pre-built Debian package is now available for public field testing.

### Download

- [Download Debian Package (ARM64)](https://github.com/stsmsk/indi-vixen-wirelessunit/releases/download/v0.1.139/indi-vixen-wirelessunit_0.1.139-1_arm64.deb)
- [Release Notes](https://github.com/stsmsk/indi-vixen-wirelessunit/releases/tag/v0.1.139)

### Installation

```bash
sudo apt install ./indi-vixen-wirelessunit_0.1.139-1_arm64.deb
```

### Field Testers Wanted!

This driver has been developed and tested primarily using a Vixen SXP2 mount.

I am looking for volunteers to help verify compatibility with other Vixen Wireless Unit-compatible mounts, firmware versions, and operating environments.

Both successful test results and bug reports are greatly appreciated.

Please share your feedback through [GitHub Issues](https://github.com/stsmsk/indi-vixen-wirelessunit/issues).

My goal is to make this driver reliable and widely available to the Vixen and INDI communities, and eventually to contribute it to the official INDI project.

Thank you for your support and cooperation!

---

### フィールドテスター募集

フィールドテスト用のDebianバイナリパッケージを公開しました。

- [Debianパッケージのダウンロード（ARM64）](https://github.com/stsmsk/indi-vixen-wirelessunit/releases/download/v0.1.139/indi-vixen-wirelessunit_0.1.139-1_arm64.deb)
- [リリースノート](https://github.com/stsmsk/indi-vixen-wirelessunit/releases/tag/v0.1.139)

本ドライバーは、Vixen SXP2赤道儀を中心に開発・動作確認を行っています。

さまざまな赤道儀や動作環境での互換性確認、信頼性向上のため、フィールドテストにご協力いただける方を募集しています。

不具合の報告だけでなく、正常に動作したという情報も大歓迎です。

動作確認結果、ご意見、ご要望などは、[GitHub Issues](https://github.com/stsmsk/indi-vixen-wirelessunit/issues)にお寄せください。

将来的には、INDI公式プロジェクトへのドライバー提供を目指しています。

皆様のご支援とご協力をよろしくお願いいたします。

---
## Features

- UDP discovery and connection to the Wireless Unit, retrying every five seconds until cancelled
- persistent Automatic discovery or Manual IP connection mode for routed networks
- equatorial coordinates, GoTo, Sync, tracking, Park, and Unpark
- explicit Wireless Unit target selection for sidereal, solar, lunar, and Mercury through Pluto
- manual N/S/E/W motion with `0.5x`, `1x`, `2x`, `4x`, `10x`, `20x`,
  `40x`, `100x`, `200x`, and `400x` rates
- pulse guiding and guide-rate configuration
- backlash, motor-power, polar-alignment, GoTo-speed, and meridian settings
- alignment-list display and deletion
- Wi-Fi Station and Access Point configuration
- explicit HOME initialization, plus an opt-in Assume HOME on Connect mode
- Simulation mode and automated protocol/driver tests

## Safety

The driver controls motorized astronomy equipment. Test with the mount
unloaded and attended before normal use. Keep cable clearance and mechanical
limits in view. Do not enable **Assume HOME** unless the mount has first been
placed physically at azimuth 270 degrees and altitude 0 degrees.

## Target objects

Select the intended object type explicitly in **Motion Control > Target
object** before GoTo. Sidereal is the default. Solar and Lunar select the
Wireless Unit's Sun and Moon target modes; Mercury through Pluto select its
internal planetary target modes. The Wireless Unit calculates the selected
solar-system object's position, so a planetary selection does not merely
change the tracking rate and must not be combined with a different object in
KStars. Target object is the sole source for this selection because KStars
does not infer Solar or Lunar mode from the object chosen for GoTo. Stop
tracking and all mount motion before changing Target object; the driver rejects
changes while tracking, slewing, parking, pulse guiding, or moving manually.

## Raspberry Pi OS Trixie build

Install the INDI 2.2.3.1 development package and the normal C++/CMake build
dependencies, then run:

```bash
./scripts/build-rpi-trixie.sh
sudo cmake --install build-rpi
```

The installed files are:

```text
/usr/bin/indi_vixen_wirelessunit
/usr/share/indi/indi_vixen_wirelessunit.xml
/usr/share/man/man1/indi_vixen_wirelessunit.1.gz
```

## Debian package

On Raspberry Pi OS Trixie:

```bash
./scripts/build-deb-trixie.sh
sudo apt install ./build/indi-vixen-wirelessunit_0.1.139-1_arm64.deb
```

## Raspberry Pi deployment and log capture

The complete Pi-side test workflow can be run with one command. It builds and
tests the Debian package, installs it, starts a verbose INDI server, captures
Wireless Unit UDP traffic, and writes system snapshots before and after the
test:

```bash
./scripts/deploy-and-capture-rpi.sh --interface wlan0
```

Use `any` (the default) instead of a specific interface when traffic may pass
through either an Access Point or Station interface. Configure KStars/Ekos to
connect to the Raspberry Pi on port 7624, perform the test, and press Ctrl+C in
the script's terminal. The script then stops only the processes that it
started and saves the readable INDI and packet logs, the raw PCAP, and system
information under `log/run-TIMESTAMP/`.

An existing INDI server is never stopped automatically. If port 7624 is in
use, stop that server yourself or select an isolated port, for example:

```bash
./scripts/deploy-and-capture-rpi.sh --server-port 7625 --duration 300
```

Run `./scripts/deploy-and-capture-rpi.sh --help` for build, installation,
capture, and log-directory options. The script requires `tcpdump` when packet
capture is enabled.

### Run the complete workflow remotely

From the source tree on a Mac or another development computer, the following
command transfers a clean source copy to a newly created directory on the Pi,
runs the complete workflow there, and retrieves its logs afterward:

```bash
./scripts/remote-deploy-and-capture-rpi.sh \
  --host masuko@trixie.local -- --interface any
```

Arguments after `--` are passed to the Pi-side script. Each invocation uses a
new directory below `~/build/codex/indi-vixen-wirelessunit-runs/`; existing Pi
sources and logs are not removed. When run directly in a terminal, the script
automatically permits the Raspberry Pi sudo password prompt. Password input is
not displayed while typing. Non-interactive execution requires passwordless or
cached remote sudo; `--non-interactive` can be used to require that behavior
explicitly.

## Protocol-only development build

The library and platform-independent tests can be built without libindi:

```bash
cmake -S . -B build-local \
  -DVIXEN_BUILD_INDI_DRIVER=OFF \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-local
ctest --test-dir build-local --output-on-failure
```

Building the actual driver requires INDI 2.2.3 or later. Simulation exercises
the driver without sending commands to physical equipment.

## License

Copyright (C) 2026 Satoshi Masuko `<wakeup1002@gmail.com>`.

Licensed under the GNU General Public License, version 3 or later. See
[COPYING](COPYING).
