# DATAVOX

**A Windows desktop file-copy utility by Afrasiab Labs.**

DATAVOX provides a simple WPF interface for copying files and folders to a destination directory. The current implementation is an early desktop foundation.

## Features

- Select a file or folder as the source.
- Choose an existing destination folder.
- Skip files that already exist at the destination.
- Cancel a copy operation while retaining files already copied.
- Navigate between Copy Files and Settings screens.

## Project layout

The project currently lives in [New folder (2)](./New%20folder%20(2)/).

| Path | Contents |
| --- | --- |
| [Desktop source](./New%20folder%20(2)/source/DATAVOX_Windows_Desktop/) | WPF application and project file |
| [Installation notes](./New%20folder%20(2)/README_INSTALL.txt) | Distribution and installation instructions |
| [Design reference](./New%20folder%20(2)/design-reference/DataCopier-Pro-UI/) | Reference interface files |
| [Release template](./New%20folder%20(2)/release-template/) | Distribution template |

## Requirements

- Windows 10 or Windows 11
- .NET Framework 4.8
- Visual Studio or compatible MSBuild tooling with the .NET Framework 4.8 targeting pack for building from source

## Build from source

1. Open `New folder (2)/source/DATAVOX_Windows_Desktop/DATAVOX.csproj` in Visual Studio.
2. Select the Release configuration.
3. Build the project and run the resulting application from the output directory.

See the [desktop source notes](./New%20folder%20(2)/source/DATAVOX_Windows_Desktop/README.txt) for additional details.

## Installation

For packaged distribution instructions, see [Installation notes](./New%20folder%20(2)/README_INSTALL.txt). The intended customer package uses a prebuilt application and does not require Visual Studio.

## Project status

The desktop foundation supports basic copying and limited conflict handling. Advanced queues, integrity verification and expanded progress reporting remain future work. Test with disposable files before using important data.

## Contributing

Open an issue describing a proposed improvement or reproducible problem. For code changes, include the Windows version, build configuration and relevant test results in your pull request.

---

Afrasiab Labs
