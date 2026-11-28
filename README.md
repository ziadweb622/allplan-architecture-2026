<h1 align="center">Allplan Architecture 2026 - BIM Drafting and Model Coordination on Windows 10/11</h1>

<p align="center"><i>Allplan Architecture 2026 is a BIM authoring environment for architects, drafters, and structural coordinators on Windows. This page documents deployment paths, configuration files, shortcut bindings, CLI flags, and the fixes admins reach for when drawings, IFC exchange, or licensing misbehave.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Allplan Architecture 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ziadweb622.github.io/allplan-architecture-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Allplan Architecture 2026 builds a single building information model and derives plans, sections, schedules, and quantity takeoffs from it. The model is shared across disciplines through the Allplan Workgroup and Bimplus services, so the same file feeds drawing production and structure/MEP coordination.

### What It Does

Users draft walls, slabs, openings, and component geometry in 3D, then place associative labels, dimensions, and sections in plan views. Changes to the model propagate into drawing files rather than being redrawn, and the model exports to IFC 4 and exchanges data with structural and MEP packages.

### Who It Is For

Architectural practices running small to mid-size teams, BIM coordinators who reconcile models between disciplines, and CAD administrators who deploy and maintain the desktop client on managed Windows fleets.

### What Ships in the Build

The installer provisions the authoring client, the Allplan Workgroup client, the IFC import/export module, the PythonParts scripting runtime, and the Nemetschek license manager. Optional modules (Bridge, Engineering, Site) install separately.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | 4-core x64, 2.5 GHz | 8-core x64, 3.5 GHz or higher |
| RAM | 16 GB | 32 GB (64 GB for models over 1 GB) |
| GPU / display | DirectX 11, 1920x1080 | Dedicated GPU with 8 GB VRAM, 2560x1440 |
| Storage | 40 GB free on SSD | 100 GB NVMe SSD |
| Workgroup / network | Local project folder | Allplan Workgroup server, gigabit LAN, Bimplus access |

## Key Features

* **Associative model views** , regenerate plans and sections from the building model without manual redrawing.
* **IFC 4 import and export** , round-trip geometry, properties, and classification for coordination with other BIM tools.
* **PythonParts runtime** , script parametric components and custom placement logic in Python 3.
* **Workgroup model sharing** , check out, edit, and merge drawing files across a multi-user project database.
* **Quantity takeoff** , extract areas, volumes, and element counts directly from model components.
* **Bimplus synchronization** , publish and subscribe model changes to the cloud collaboration service.
* **Layer and pen management** , control drawing output through layer structures and pen tables mapped to plot styles.
* **Batch plot and export** , queue drawing files for PDF, DWG, and IFC output in a single run.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Nemetschek\Allplan\2026\` | Per-user settings, workspace layout, and recent project list |
| `%LOCALAPPDATA%\Nemetschek\Allplan\2026\Cache\` | Model view cache and regenerate intermediate files |
| `%PROGRAMDATA%\Nemetschek\Allplan\2026\` | Machine-wide defaults, shared symbol libraries, and pen tables |
| `%PROGRAMDATA%\Nemetschek\LicenseManager\` | License server connection config and seat token cache |
| `%APPDATA%\Nemetschek\Allplan\2026\Logs\` | Application and crash logs for support escalation |
| `%PROGRAMDATA%\Nemetschek\Allplan\2026\Workgroup\` | Workgroup server host name and project database pointers |

| Setting | Default | Notes |
|---------|---------|-------|
| Update channel | Stable | Switch to Preview in Service Configuration to receive interim builds |
| Auto-start with Windows | Off | Enable in Options > General if the client should preload at login |
| Log level | Warning | Raise to Info or Debug only while diagnosing exchange failures |
| Telemetry / usage reporting | Enabled | Toggle in Options > Privacy; controlled per machine by policy |
| Autosave interval | 10 minutes | Reduce to 5 on unstable networks; increases disk writes |
| Workgroup reconnect on startup | On | Disable for offline drafting sessions on laptops |
| Default plot style table | Office.ctb | Change per project in Plot Setup if a client mandate requires it |

## Format Comparison

| Format | Direction | Model fidelity | Typical file size (1000 m2 model) | When to pick |
|--------|-----------|----------------|-----------------------------------|--------------|
| IFC 4 | Import / export | Properties and geometry preserved | 40-80 MB | Cross-discipline BIM coordination |
| IFC 2x3 | Import / export | Wider legacy tool support | 35-70 MB | Older consultant packages |
| DWG | Import / export | 2D drafting plus 3D solids | 10-30 MB | Handoff to CAD-only collaborators |
| PDF | Export only | Vector lines, no model data | 2-8 MB | Permit sets and client review |
| Bimplus | Sync | Full model plus revision history | Cloud-hosted | Live multi-office coordination |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open project | Ctrl+O |
| Save drawing file | Ctrl+S |
| Regenerate model views | F5 |
| Toggle 2D / 3D view | Ctrl+3 |
| Insert architectural component | Ctrl+Shift+W |
| Open layer manager | Ctrl+L |
| Measure distance | Ctrl+M |
| Undo last modeling step | Ctrl+Z |
| Open Python console | Ctrl+Alt+P |
| Batch plot dialog | Ctrl+Shift+P |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-project` | `<path.pha>` | Open a project file at launch and skip the start dialog |
| `-drawing` | `<number>` | Jump directly to a drawing file within the project |
| `-regenerate` | none | Regenerate all model views before handing control to the UI |
| `-import` | `<file.ifc>` | Import an IFC file into the active project on startup |
| `-export` | `<file.dwg>` | Export the current drawing to DWG and exit if `-batch` is set |
| `-batch` | `<script.py>` | Run a PythonParts automation script headless |
| `-licserver` | `<host:port>` | Override the configured license server for this session |
| `-log` | `<path.log>` | Write session log to a custom path at Debug verbosity |

`Allplan.exe -project "C:\Projects\TowerA.pha" -drawing 12 -regenerate -log "%TEMP%\allplan-session.log"`

| Exit Code | Meaning |
|-----------|---------|
| 0 | Session ended cleanly |
| 1 | Generic error, inspect the session log |
| 2 | License checkout failed |
| 3 | Project or drawing file not found |
| 4 | Batch script terminated with an exception |

## Troubleshooting

### Model views regenerate slowly after a large import

Regeneration stalls or takes minutes after importing a heavy IFC model into a mid-size project.

1. Open Options > Display and confirm the view cache is enabled.
2. Clear `%LOCALAPPDATA%\Nemetschek\Allplan\2026\Cache\` while the client is closed.
3. Split the incoming IFC into discipline-specific files and import each into a separate drawing file.
4. Raise RAM to 32 GB or higher and confirm the project folder sits on local SSD, not a network share.

### IFC round-trip loses properties or classification

Exported IFC opens in the receiving tool with geometry but empty property sets or missing classifications.

1. Confirm the export profile targets IFC 4 and includes property sets, not geometry only.
2. Verify attributes are mapped in the IFC export mapping table rather than left as user-defined.
3. Re-import the file back into Allplan to confirm properties survived, isolating whether the receiving tool drops them.
4. Update the exchange module if the receiving tool requires a specific IFC schema version.

### Workgroup check-out fails on a multi-user project

Users see check-out rejected or a locked drawing file when a colleague already holds the model.

1. Open Workgroup Manager and inspect the check-out list for orphaned locks held by disconnected sessions.
2. Release stale locks as an administrator, then ask the affected user to reconnect.
3. Confirm the workgroup server name in `%PROGRAMDATA%\Nemetschek\Allplan\2026\Workgroup\` matches the deployment record.
4. Check that gigabit LAN latency to the workgroup server stays under 5 ms.

### License checkout fails after a network change

The client launches to the start screen but blocks every command with a license error after moving to a new subnet.

1. Run `Allplan.exe -licserver <host:port>` to test connectivity to the correct license host.
2. Confirm the firewall allows the Nemetschek License Manager port on both client and server.
3. Clear the seat token cache in `%PROGRAMDATA%\Nemetschek\LicenseManager\` and recheck out a seat.
4. Verify the seat count on the server has not been exhausted by abandoned sessions.

## FAQ

### Does Allplan Architecture 2026 share drawing data with structural and MEP packages?

Yes. The primary channel is IFC 4 export and import, with Bimplus synchronization for live coordination between offices. Structural and MEP teams can consume the model and return updates that merge back into the workgroup project.

### Can a drawing file be edited without checking out the whole project?

Workgroup check-out is scoped to drawing files, not the entire project database. Users hold locks only on the drawings they edit, so parallel drafting in separate files stays unblocked.

### How does PythonParts scripting interact with the deployed installer?

The PythonParts runtime ships with the client and runs Python 3 scripts stored in the project. Scripts placed in the shared library folder under `%PROGRAMDATA%\Nemetschek\Allplan\2026\` are available to every user on the machine.

## Notes

Allplan is a trademark of Nemetschek SE. This page documents the 2026 Windows client for administrative and support reference; feature availability and paths follow the shipped build and may change between service packs.