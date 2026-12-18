<p align="center">
  <img src="assets/logo.png" alt="Universal PC Diagnostics logo" width="112" />
</p>

<h1 align="center">Universal PC Diagnostics</h1>

<p align="center">
  A real, local Windows hardware inventory, monitoring and diagnostics application.
</p>

<p align="center">
  <img alt=".NET 8" src="https://img.shields.io/badge/.NET-8.0-512BD4" />
  <img alt="WPF" src="https://img.shields.io/badge/UI-WPF-0C4B9B" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4" />
  <img alt="License Free use, no resale" src="https://img.shields.io/badge/license-Free%20use%2C%20no%20resale-blue" />
</p>

Universal PC Diagnostics is a WPF desktop application for Windows 10/11 x64 that combines the
information categories people normally look up in CPU, GPU, memory, motherboard, storage,
sensor, network and system-information tools. It uses real Windows APIs, WMI/CIM, SMBIOS,
CPUID, DXGI, Direct3D11/12 and LibreHardwareMonitor; it does not fill missing values with
made-up numbers. Every detailed metric carries its source and data quality, and unavailable
items are labelled as unavailable with the reason when one is known.

> **Status:** 0.9.0. The application has been compiled, tested and exercised on one real
> Windows 10 laptop. Hardware coverage beyond that laptop, elevated sensor access and clean-VM
> installation have not yet been validated. Read [Limitations](docs/LIMITATIONS.md) before
> relying on it for a diagnosis.

## Screenshots

| CPU | Sensors |
|---|---|
| ![CPU page](docs/images/cpu.png) | ![Sensors page](docs/images/sensors.png) |
| **Benchmarks** | **Reports** |
| ![Benchmark result and history](docs/images/benchmarks.png) | ![Reports page](docs/images/reports.png) |

The light theme is also available. Screenshots are from the test machine and contain the data
that was actually reported by the providers; they do not show network addresses or serial
numbers.

## What it does

* **Dashboard** – automatically starts hardware detection on launch, shows CPU/GPU load and
  temperature, RAM usage, storage totals and free space, live charts, diagnostic findings and
  a configuration baseline comparison.
* **CPU** – CPUID identity, topology, caches, frequencies, instruction sets, logical-core table
  and live load/temperature charts.
* **GPU** – WMI adapters, DXGI outputs, Direct3D 11/12 feature levels, CUDA device data when
  available, VRAM, clocks, temperature, load, power, fan and selectable per-adapter history.
* **RAM** – SMBIOS/WMI memory type, configured and rated speed, slot/module table, live usage
  and history.
* **Motherboard** – board, BIOS, firmware mode, Secure Boot, chipset/socket/SMBIOS data and a
  detail-group view.
* **Storage** – drive list, health, volumes, capacity, free space, SMART attributes when
  accessible, NVMe health fields and the reason when they are not.
* **Sensors** – all LibreHardwareMonitor readings in a sortable table plus CPU/GPU load and
  temperature charts with 1, 5, 15 and 60-minute windows, pause/resume and CSV history export.
* **System Information** – an `msinfo32`-style tree of hardware, software environment, system
  devices, network, storage and displays, with search, expand/collapse and copy-all.
* **Displays** – active displays, EDID where available, resolution/refresh, diagonal, connection
  type, HDR capability, supported-mode list and detailed metadata.
* **Network** – adapters, link speed, IPv4/IPv6, gateways, DNS, DHCP, MAC, status and Bluetooth
  devices.
* **Benchmarks** – deterministic CPU and RAM throughput, temporary-file disk I/O, Direct3D 11
  compute work, CPU/RAM stability runs, live sensor sampling, persistent history, best-result
  comparison and a start/cancel workflow.
* **Drivers** – installed driver records with version/date/provider/class/signature, problem
  devices and error codes. Exists offline by design; it does not contact update servers.
* **Reports** – complete local reports in PDF, HTML, TXT and JSON, plus copy-as-text. Report
  contents can omit benchmark history or the live sensor snapshot. Serial numbers/UUIDs and
  MAC/IP addresses can be redacted.
* **Settings** – dark/light theme, Russian/English/Ukrainian UI language, sampling interval, sensor
  modules, thresholds, tray/startup behaviour, automatic monitoring-history saving, stress-test
  confirmation, environment-variable inclusion and reset-to-defaults.
* **Author links** – an "About author" dialog from the top bar and an author block in Settings,
  both linking to the author's Telegram page.
* **Single instance** – a named mutex prevents a second copy; the additional process shows a
  localized "already running" message and exits.

### Data quality and provenance

The detailed metric model stores a value, unit, source, quality and optional reason/note. The
quality values are `Available`, `Limited`, `Calculated`, `Unavailable`, `NotSupported` and
`Error`. Provider fallbacks and calculations are labelled; the UI filters invalid zero readings
from temperature/clock/power/voltage sensors and reports how many were hidden.

### Diagnostics

The health panel evaluates the real values against the configured thresholds: CPU/GPU/disk
temperatures, memory usage, disk free space and CPU load, plus storage health, SMART/NVMe
availability and device error codes. Findings include observed value, why the check exists,
source and a suggested next check. Low-level readings that are unavailable without elevation
are called out as information rather than fabricated as critical errors.

## Installation

### Installer

Run `Universal-PC-Diagnostics-0.9.0-win-x64-setup.exe` from the release artifacts. The installer
is a **per-user** installer: it installs below `%LOCALAPPDATA%\Programs\Universal PC Diagnostics`
and does not need administrator rights. It creates Start Menu shortcuts, an optional desktop
shortcut, an uninstaller and documentation in the application folder. The setup wizard and
license page are available in English, Russian and Ukrainian. The finish page includes an option,
checked by default, to open the author's Telegram channel; clear it before clicking **Finish** if
you do not want the default browser to open.

### Portable ZIP

Extract `Universal-PC-Diagnostics-0.9.0-win-x64-portable.zip` and run
`UniversalPCDiagnostics.exe`. The runtime is self-contained; no separate .NET installation is
required. All application data is stored under `%LOCALAPPDATA%\UniversalPCDiagnostics`:

| Path | Contents |
|---|---|
| `settings.json` | user settings |
| `benchmark-history.json` | saved benchmark results |
| `baseline.json` | saved configuration baseline |
| `monitor-history\` | optional automatic monitoring CSV files |
| `reports\` | default folder for reports |
| `logs\` | local diagnostic log files |

## Administrator rights

Basic inventory, WMI/CIM data, DXGI/Direct3D information, networking, volumes and LibreHardwareMonitor
GPU readings work as a standard user. Some readings are only available in an elevated process:

* SMART/NVMe health and drive temperatures (LibreHardwareMonitor/DiskInfoToolkit),
* some CPU package temperatures and low-level sensors that need a supported driver,
* reliability counters.

The application does not request elevation at launch. The sidebar has an explicit
**Run as administrator** action, which restarts the application through the normal UAC prompt.
It never installs a driver automatically. Missing elevated data is labelled with a reason.

## Privacy

* No telemetry, analytics, accounts, update checks or uploads.
* No network client code is used for hardware data.
* Settings, history, baselines, logs and reports are local files under the path above.
* Reports can redact serial numbers/UUIDs and MAC/IP addresses. Redaction is field-label based
  and best-effort; inspect a report before sharing it.
* The About author link, the Settings footer link and the installer finish-page checkbox open
  `https://t.me/pivonapozitive47` in the default browser. They send no data from the application.
* The application is not signed with a code-signing certificate. Windows SmartScreen may warn
  about the installer and executable until a certificate is configured.

## Build and test

Prerequisites: Windows 10/11 x64, .NET 8 SDK (the repository pins an 8.0 feature band in
`global.json`). Inno Setup 6.4+ or 7.x is needed only for the installer.

```powershell
# Compile the whole solution
dotnet build UniversalPCDiagnostics.sln -c Release

# Run the complete Core suite on physical Windows hardware
# (real hardware probes, benchmarks, reports, redaction and baseline tests)
dotnet test tests\UniversalPCDiagnostics.Core.Tests\UniversalPCDiagnostics.Core.Tests.csproj -c Release

# Publish the self-contained single-file app, portable ZIP and installer
pwsh -File scripts\build-release.ps1 -DotNet dotnet
```

The build script finds Inno Setup in its common per-user and per-machine locations, or accepts
`-InnoSetup <path-to-ISCC.exe>`. Use `-SkipTests` or `-SkipInstaller` for a faster package build.
The resulting files are written to `dist/`. Detailed instructions are in
[Building](docs/BUILDING.md) and test evidence is in [Testing](docs/TESTING.md).

Project layout:

```text
src/UniversalPCDiagnostics.Core/   hardware providers, sensors, diagnostics, benchmarks, reports, baseline
src/UniversalPCDiagnostics/        WPF application, view models, views, themes, localization
tests/UniversalPCDiagnostics.Core.Tests/   xUnit tests
installer/                         Inno Setup script
scripts/                           release build script
docs/                              architecture, data sources, limitations, testing and privacy
licenses/                          third-party license texts
```

## Documentation

* [Architecture](docs/ARCHITECTURE.md)
* [Data sources and elevation](docs/DATA_SOURCES.md)
* [Limitations and validation status](docs/LIMITATIONS.md)
* [Building and packaging](docs/BUILDING.md)
* [Testing](docs/TESTING.md)
* [Privacy and security](docs/PRIVACY.md)
* [Third-party notices](THIRD-PARTY-NOTICES.md)
* [Changelog](CHANGELOG.md)

## References and independence

Universal PC Diagnostics is an independent project. It is not affiliated with CPU-Z, GPU-Z,
AIDA64, CrystalDiskInfo, Microsoft System Information (`msinfo32`) or Task Manager, and it
contains no code or assets copied from those applications. It uses open-source components listed
in [Third-party notices](THIRD-PARTY-NOTICES.md), primarily LibreHardwareMonitorLib and
DiskInfoToolkit for sensor and storage information.

## License

The application source, documentation and binaries are licensed under the
[Universal PC Diagnostics Free Use License (EULA)](LICENSE). The application is free of charge;
selling, reselling or commercially distributing copies is prohibited. The EULA is available in
English ([LICENSE](LICENSE)), Russian ([licenses/EULA.ru.txt](licenses/EULA.ru.txt)) and Ukrainian
([licenses/EULA.uk.txt](licenses/EULA.uk.txt)). Third-party components remain under their own
licenses; see [Third-party notices](THIRD-PARTY-NOTICES.md).

## Author

pivonapozitive — [https://t.me/pivonapozitive47](https://t.me/pivonapozitive47)
