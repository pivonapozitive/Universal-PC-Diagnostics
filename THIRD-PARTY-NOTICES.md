# Third-party notices

Universal PC Diagnostics is licensed under the Universal PC Diagnostics Free Use License (EULA)
(see [LICENSE](LICENSE)). The application is free of charge; selling, reselling or commercially
distributing copies is prohibited.
It depends on the following third-party components. The license texts are included in the
[`licenses`](licenses) folder and are also copied next to the portable executable.

**Not affiliated with other diagnostic tools.** Universal PC Diagnostics is an independent
project. It is not affiliated with, endorsed by, or derived from CPU-Z, GPU-Z, AIDA64,
CrystalDiskInfo, Microsoft System Information (`msinfo32`), or Task Manager. Those product
names are used only to describe categories of information.

## Runtime components

| Component | Version | License | Source / project |
|---|---:|---|---|
| LibreHardwareMonitorLib | 0.9.6 | MPL-2.0 | https://github.com/LibreHardwareMonitor/LibreHardwareMonitor (commit `3d331e3370efb858411f19511373eff65a218701`) |
| DiskInfoToolkit | 1.1.2 | MPL-2.0 | https://github.com/Blacktempel/DiskInfoToolkit (commit `25319eae5781e75bcf141e844ceab2afe94d40ea`) |
| RAMSPDToolkit-NDD | 1.4.2 | MPL-2.0 | https://github.com/Blacktempel/RAMSPDToolkit |
| BlackSharp.Core | 1.0.7 | MPL-2.0 | https://github.com/Blacktempel/BlackSharp |
| HidSharp | 2.6.4 | Apache-2.0 | https://software.seekye.com/hidsharp |
| PDFsharp | 6.2.4 | MIT | https://github.com/empira/PDFsharp |
| Vortice.DXGI, Vortice.Direct3D11, Vortice.D3DCompiler, Vortice.DirectX | 3.9.0 | MIT | https://github.com/amerkoleci/Vortice.Windows |
| Vortice.Mathematics | 2.1.0 | MIT | https://github.com/amerkoleci/Vortice.Windows |
| SharpGen.Runtime, SharpGen.Runtime.COM | 2.4.2-beta | MIT | https://github.com/SharpGenTools/SharpGenTools |
| Mono.Posix.NETStandard | 1.0.0 | MIT | https://github.com/mono/mono |
| Microsoft .NET runtime and libraries | 8.0 | Microsoft .NET Library License | https://dotnet.microsoft.com |
| Microsoft.Extensions.*, System.* runtime packages | versions pinned by NuGet | MIT | https://github.com/dotnet/runtime and https://github.com/dotnet/extensions |

The MPL-2.0 components are unmodified NuGet libraries linked by the application. Their source
is available at the projects listed above. The full MPL-2.0 text is in
[`licenses/MPL-2.0.txt`](licenses/MPL-2.0.txt).

The included Microsoft .NET license and third-party notices are in
[`licenses/dotnet-LICENSE.txt`](licenses/dotnet-LICENSE.txt) and
[`licenses/dotnet-ThirdPartyNotices.txt`](licenses/dotnet-ThirdPartyNotices.txt).

## Development and test dependencies

These packages are used to build and test the project and are not part of the distributed
application:

| Component | Version | License | Project |
|---|---:|---|---|
| xUnit | 2.9.3 | Apache-2.0 | https://github.com/xunit/xunit |
| xunit.runner.visualstudio | 3.1.5 | Apache-2.0 | https://github.com/xunit/visualstudio.xunit |
| Microsoft.NET.Test.Sdk | 17.14.1 | MIT | https://github.com/microsoft/vstest |
| coverlet.collector | 6.0.4 | MIT | https://github.com/coverlet-coverage/coverlet |
| Inno Setup | 7.x / 6.4+ | Inno Setup License | https://jrsoftware.org/isinfo.php |

The test project's complete transitive dependency list can be inspected with
`dotnet list tests/UniversalPCDiagnostics.Core.Tests/UniversalPCDiagnostics.Core.Tests.csproj package --include-transitive`.

## Notes

* The application does not bundle PawnIO or any other kernel driver. Some LibreHardwareMonitor
  sensors require an optional low-level driver or administrator access; the application does
  not install such drivers automatically.
* `installer/` uses Inno Setup only as a build-time tool. Inno Setup is not redistributed in
  the application's portable package.
* Windows, DirectX, WMI, and other operating-system interfaces are part of Windows and are not
  redistributed by this project.
