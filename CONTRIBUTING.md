# Contributing

Thanks for helping improve Universal PC Diagnostics.

## Principles

1. **No invented hardware values.** If an API does not expose a value, use
   `Metric.Unavailable`, `Metric.NotSupported` or `Metric.Failed` with a source and, where
   possible, a reason. Do not substitute zero or a plausible guess.
2. **Preserve provenance.** New fields should have a clear source and quality. Calculated values
   must be marked `Calculated`.
3. **Stay local.** The application is designed not to upload telemetry or data. Do not add
   network calls or cloud features without a clearly opt-in design.
4. **Do not copy proprietary tools.** Code and assets must be original or compatibly licensed.
   Do not copy assets/code from CPU-Z, GPU-Z, AIDA64, CrystalDiskInfo, `msinfo32` or Task Manager.
5. **Respect licences.** New dependencies must have a compatible licence and be added to
   `THIRD-PARTY-NOTICES.md` and (if required) `licenses/`.

## Development

```powershell
dotnet build UniversalPCDiagnostics.sln -c Release
dotnet test tests\UniversalPCDiagnostics.Core.Tests\UniversalPCDiagnostics.Core.Tests.csproj -c Release
```

UI changes should be verified visually in both themes and both languages. Localization keys belong
in `src/UniversalPCDiagnostics/Resources/Localization/en.json`, `ru.json` and `uk.json`. If you use a label
key from the technical label table, remember that English falls back to the key itself while
Russian and Ukrainian labels are translated by `InfoGroupsControl`.

When adding a provider field, update the relevant detail group and the reports' text/HTML paths,
because reports currently render from the snapshot/metric models rather than from the UI.

## Hardware support reports

When reporting a new machine, include:

* Windows version/build and whether the run was elevated;
* CPU/GPU/disk/monitor models;
* the relevant report or page screenshot with serials/network data redacted;
* whether the value was measured, calculated or expected to require a driver.

Do not attach real serial numbers, MAC/IP addresses or other private identifiers to a public
issue without redaction.
