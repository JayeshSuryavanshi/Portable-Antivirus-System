# Portable Antivirus System

A portable, signature-based antivirus application for Windows, built with VB.NET (WinForms).
It is designed to be carried on an external drive (USB stick, portable HDD, etc.) and run on
a host machine without installation, scanning files and removing known threats on the go.

> **Platform: Windows only.** The application targets the .NET Framework and uses Windows-specific
> APIs (the registry, drive letters, `attrib`, `.bat` execution, system special folders), so it does
> not run on macOS or Linux.

## Overview

The scanner works by comparing the **MD5 hash** of each file against a list of known-malware
hashes (the *virus definitions*). When a file's hash matches an entry in the definition list,
the file is flagged as infected and can be quarantined/deleted. Virus definitions are read from
a local `Hashes\VirusDef.txt` file and can be updated from a directory.

Application configuration and logs are stored under `C:\Portable Antivirus\Antivirus Config\`
(scan logs, the infected-file list, and the excluded-extensions list).

## Features

All features below are implemented in the source code (`Form1.vb`, `Form2.vb`, `Module1.vb`):

- **Three scan modes**
  - **Full Scan** – walks every available drive on the machine.
  - **Quick Scan** – scans common user locations (Desktop, Favorites, Local AppData, My Documents, My Music, My Pictures).
  - **Custom Scan** – scans a folder you choose via a folder browser dialog.
- **Signature (MD5 hash) detection** – each scanned file's MD5 hash is matched against the loaded virus-definition list.
- **Background scanning** – scanning runs on a `BackgroundWorker` so the UI stays responsive, with progress bars, current-file details (name, location, size, extension), elapsed time, and detected-file count. Scans can be cancelled mid-run.
- **Real-time protection** – a `FileSystemWatcher` monitors drives for created/changed/renamed files and hashes them on the fly; can be toggled on/off.
- **Quarantine / removal report** – a report view lists detected infected files; you can delete selected files or all of them.
- **Automatic delete** – an optional mode that automatically deletes detected infected files.
- **File-extension exclusions** – choose extensions (or specific files) to skip during scans; the exclusion list is persisted and editable in the Options window.
- **Hide / Unhide data** – uses Windows `attrib` (via a generated `.bat`) to hide or unhide files in a chosen directory (useful against autorun/USB-style infections).
- **Remove shortcut (.lnk) virus** – lists and deletes `.lnk` files in a chosen directory, a common cleanup for shortcut-virus infections.
- **Scan logging** – each completed scan is appended to a log file (scan type, location, date, detected files); the log is viewable and clearable in-app.
- **Update virus definitions** – import/replace `VirusDef.txt` from a chosen directory.
- **System tray integration** – a `NotifyIcon` shows scanning progress and protection status (Protected / Vulnerable / Not Protected) with balloon tips.

## Tech Stack

- **Language:** VB.NET (Visual Basic .NET)
- **UI:** Windows Forms (WinForms)
- **Target framework:** .NET Framework v2.0 (`TargetFrameworkVersion` in `Antivirus.vbproj`); platform target **x86**
- **Output type:** Windows executable (`WinExe`), assembly name `Antivirus`
- **Third-party UI library:** [MetroFramework](https://github.com/dennismagno/metroframework-modern-ui) 1.3.5.0 (modern "Metro" styled WinForms controls), referenced from `bin\Debug\`
- **Key .NET APIs used:** `System.Security.Cryptography` (MD5), `System.IO` / `FileSystemWatcher`, `Microsoft.Win32` registry, `System.ComponentModel.BackgroundWorker`

## Project Structure

```
Portable-Antivirus-System/
├─ README.md
└─ Portable-Antivirus-System/
   ├─ Main/                        # The Visual Studio project
   │  ├─ Antivirus.vbproj          # VB.NET project file
   │  ├─ Form1.vb                  # Main window: scanning, detection, real-time protection, tools
   │  ├─ Form1.Designer.vb         # Designer-generated UI for the main window
   │  ├─ Form2.vb                  # Options window: extension exclusions
   │  ├─ Form2.Designer.vb         # Designer-generated UI for the options window
   │  ├─ Module1.vb                # Helpers: MD5 hashing, folder walking, size/extension formatting
   │  ├─ app.config
   │  ├─ My Project/               # Assembly info, resources, settings, app manifest
   │  ├─ Resources/                # PNG icons used by the UI
   │  ├─ Coding Available Here/    # A copy of the source files
   │  └─ bin/, obj/                # Build output (includes MetroFramework.dll dependencies)
   ├─ Screenshots/                 # Application screenshots
   ├─ Project Documents(PPT & Paper)/   # Presentation / paper
   └─ Testing Demo Viruses/        # Sample EICAR-style / demo test files for trying the scanner
```

> The `Testing Demo Viruses/` folder contains sample/demo files intended for testing the scanner.
> Treat them as test artifacts; only use them in a safe, isolated environment.

## Building

This is a classic (pre-SDK-style) VB.NET WinForms project, easiest to build on Windows with Visual Studio.

**Prerequisites**
- Windows
- Visual Studio (any recent edition with the .NET desktop / Visual Basic workload)
- .NET Framework developer tooling (the project targets .NET Framework v2.0; modern Visual Studio can build it against an installed framework)

**Steps**
1. Clone the repository.
2. Open `Portable-Antivirus-System/Main/Antivirus.vbproj` in Visual Studio.
3. The project references `MetroFramework`, `MetroFramework.Design`, and `MetroFramework.Fonts` (the DLLs ship under `Main/bin/Debug/`). Ensure these references resolve.
4. Build (Build → Build Solution, or press F5 to build and run).

The compiled executable (`Antivirus.exe`) is produced under `Main/bin/Debug/` (or `bin/Release/`).

You can also build from a Developer Command Prompt:

```bat
msbuild "Portable-Antivirus-System\Main\Antivirus.vbproj" /p:Configuration=Release
```

## Running

1. Build the project (above), or use a pre-built `Antivirus.exe` from `Main/bin/Debug/`.
2. Make sure a virus-definition file exists at `Hashes\VirusDef.txt` next to the executable.
   If it is missing, the app will create an empty one on first launch (so it will detect nothing
   until you populate it). Use **Update Definition From Directory** in the app to import a populated `VirusDef.txt`.
3. Run `Antivirus.exe`. On startup it loads definitions, enables real-time protection, and shows
   the main window.
4. Pick a scan mode (Full / Quick / Custom) and start scanning. Detected files appear in the report,
   where they can be deleted; logs are written to `C:\Portable Antivirus\Antivirus Config\`.

To use it portably, copy the executable, its dependency DLLs, and the `Hashes\` folder onto an
external drive and run it from there on a Windows host.

> **Note:** Some actions (deleting files in protected locations, scanning all drives, writing to
> `C:\Portable Antivirus\`) may require running as Administrator.

## Disclaimer

This is an educational / academic project. It performs simple MD5 signature matching and is **not**
a substitute for a maintained, production antivirus product. Run it only on systems and files you
own or are authorized to scan, and keep real backups before deleting anything.
