![SimpleAuto banner](banner.png)

# SimpleAuto

**A simple, lightweight auto clicker for Windows.**

![Windows](https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white) ![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white) ![MIT License](https://img.shields.io/badge/license-MIT-green.svg) ![Version 1.1.0](https://img.shields.io/badge/version-1.2.0-blue.svg)

SimpleAuto is a small desktop utility that automates mouse clicks without adding a complicated macro or automation suite. Set the interval, choose the click options, select a shortcut, and start or stop whenever you need.

> **Project goal:** keep it simple, practical, and lightweight.

## Preview

![SimpleAuto interface preview](interface-preview.png)

*Interface preview from an earlier build. Version 1.2.0 adds configurable hotkeys, saved profiles, Windows tray support, 3 languages support, and a improved experience.*

## Features

- **Flexible click interval:** configure hours, minutes, seconds, and milliseconds.
- **Mouse buttons:** left, right, or middle button.
- **Click type:** single or double click.
- **Repeat options:** run a defined number of repetitions or continue until stopped.
- **Cursor position:** click at the current cursor location or choose fixed screen coordinates.
- **Global hotkey:** choose a supported key and optionally combine it with `Ctrl`, `Alt`, or `Shift`. The default shortcut is `F6`.
- **Saved settings:** the last-used configuration is restored when the app starts again.
- **Profiles:** save, load, and delete named configurations.
- **Windows notification area:** minimize to the system tray and use its menu to reopen, start/stop, or exit.
- **No third-party packages:** the project uses Windows Forms and .NET APIs without external NuGet dependencies.

## Download

Download the latest release from the [Releases page](../../releases/latest).

1. Download the Windows x64 release ZIP.
2. Extract the ZIP to a folder.
3. Run `AutoClickerSimples.exe`.

The release is intended to be published as a **self-contained, single-file executable**, so the .NET runtime does not need to be installed separately on the computer that runs it.

## Build from source

### Requirements

- Windows 10 or Windows 11 (64-bit).
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) for Windows x64.

### Build

1. Clone or download this repository.
2. Open the project folder.
3. Run `build.bat`.
4. When publishing finishes, open the `publish` folder.
5. Run `AutoClickerSimples.exe`.

The build script publishes a self-contained Windows x64 application. You can also build it from a terminal with:

```powershell
dotnet publish "AutoClickerSimples.csproj" -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -p:DebugType=None -p:DebugSymbols=false -o "publish"
```

## Settings and profiles

SimpleAuto stores its settings locally on the computer:

```text
%LOCALAPPDATA%\AutoClickerSimples\settings.json
```

The application does not need an internet connection for normal use.

## Notes

- Windows does not guarantee perfectly exact timing for very short click intervals. A 1 ms interval is a requested delay, not a guarantee of 1,000 clicks per second.
- A global hotkey may be unavailable if another application has already registered the same key combination. The buttons in the app remain available.
- Some applications running with administrator privileges may not accept simulated input from an application running without the same privilege level.
- Use automated clicking responsibly and follow the rules of the applications where you use it.

## Technology

- C#
- .NET 10
- Windows Forms
- Windows API for global hotkeys and mouse input

## License

SimpleAuto is released under the [MIT License](LICENSE).

---

*Made to do one thing — and keep it simple.*
