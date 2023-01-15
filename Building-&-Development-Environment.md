## Getting Started

You can open the NAPS2 solution with:
- [Visual Studio 2022 Community](https://visualstudio.microsoft.com/downloads/)
- [Rider](https://www.jetbrains.com/rider/)

Or, optionally, you can use a text editor with the [dotnet CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/).

You will also need to install:
- (**All platforms**) The latest [dotnet sdk](https://dotnet.microsoft.com/en-us/download). VS/Rider may install this for you.
- (**All platforms**) The macos workload: `dotnet workload install macos`
- (**Windows-only**) The .NET Framework 4.6.2 [developer pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net462).

With the above prerequisites, it should be possible to build and run NAPS2 with your IDE or the [dotnet CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/).

## Packages

To build NAPS2 installer packages, you will need:

#### Windows
- [Inno Setup](https://jrsoftware.org/isdl.php) (for the .exe installer)
- [WiX Toolset](https://wixtoolset.org/docs/wix3/) (for the .msi installer)

#### Mac
- [Xcode](https://developer.apple.com/xcode/)

#### Linux
- [flatpak-builder and the Freedesktop SDK](https://docs.flatpak.org/en/latest/first-build.html)

Once you have the necessary prerequisites, have a look at [NAPS2.Tools](https://github.com/cyanfish/naps2/wiki/NAPS2.Tools), specifically the `n2 pkg` command.

## Build Configurations

The NAPS2 solution has the following build configurations. You may get build errors if you don't use the platform-specific builds, though you can ignore those errors.

- Debug - Debug with most localized resources disabled for faster compiling.
- DebugLang - Debug with full localization.
- Debug-Windows - Debug with only projects needed for Windows.
- Debug-Linux - Debug with only projects needed for Linux.
- Debug-Mac - Debug with only projects needed for Mac.
- Release - For the Windows .exe and Mac production builds.
- Release-Linux - For the Linux production build.
- Release-Msi - For the Windows .msi production build.
- Release-Zip - For the Windows .zip production build.
