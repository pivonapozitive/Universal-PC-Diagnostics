# Changelog

## 0.9.0 — initial working release

### Added

* Automatic two-stage hardware scan with live progress and rescan.
* 14-page WPF UI: Dashboard, CPU, GPU, RAM, Motherboard, Storage, Sensors, System Information,
  Displays, Network, Benchmarks, Drivers, Reports, Settings.
* CPUID/WMI/DXGI/Direct3D/CUDA/SMBIOS/EDID/SMART-based detection and LibreHardwareMonitor live sensors.
* Data-quality/source model, unavailable reasons and filtered invalid sensor zeros.
* Sensor charts with 1/5/15/60-minute windows, pause/resume and CSV history export.
* Diagnostics with thresholds, storage health, SMART/NVMe availability and device error checks.
* Six benchmark types with progress, cancellation, sensor sampling, persistent history and
  best-result comparison.
* PDF/HTML/TXT/JSON reports, copy-as-text, report destination dialog and report privacy options.
* Report snapshot cloning with optional serial/UUID and MAC/IP redaction and environment-variable
  exclusion.
* Configuration baseline save/compare with volatile fields excluded.
* Dark/light themes, English/Russian/Ukrainian UI, tray support, optional per-user autostart, close/minimize
  to tray and critical notifications.
* English, Russian and Ukrainian installer wizard localization, including localized EULA
  pages (the English text remains authoritative).
* Free-use EULA that prohibits sale, resale and commercial distribution of copies.
* Author attribution: "About author" dialog, top-bar button, Settings footer, EULA author
  block and a Telegram-channel checkbox on the installer finish page.
* Single-instance protection using a named mutex, with a localized "already running" message.
* Per-user Inno Setup installer, self-contained single-file win-x64 publish and portable ZIP build
  script.
* Real-hardware xUnit probes for scan, sensors, benchmarks, reports, redaction and baseline.
* GitHub Actions CI and tag-based release workflows.

### Known limitations

See [docs/LIMITATIONS.md](docs/LIMITATIONS.md). The main ones are limited hardware validation,
unverified elevated sensor access, English-only report/diagnostic prose, best-effort report
redaction, unsigned binaries and an installer not yet tested on a clean VM.
