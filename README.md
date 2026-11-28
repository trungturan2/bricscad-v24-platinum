<h1 align="center">Bricscad V24 Platinum - Professional DWG Editing Suite for Windows 10/11</h1>

<p align="center"><i>Bricscad V24 Platinum is a Windows CAD application for drafting, 3D direct modeling, and sheet set management on native DWG files. This page documents requirements, configuration paths, comparison modes, shortcuts, CLI flags, and fixes for CAD users and engineering teams deploying the Platinum build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Bricscad V24 Platinum on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://trungturan2.github.io/bricscad-v24-platinum/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Bricscad V24 Platinum combines 2D drafting, direct 3D modeling, sheet sets, and LISP runtime in one Windows desktop executable that reads and writes DWG without conversion.

### What It Does

Opens and saves DWG 2018 and earlier formats natively, applies direct modeling edits to 3D solids and surfaces, publishes sheet sets to PDF, and runs AutoLISP and BRX routines against the loaded drawing.

### Who It Is For

Drafters, mechanical and civil engineers, and CAD administrators who need a DWG-native alternative to AutoCAD that supports LISP automation and batch scripting on Windows 10/11 workstations.

### What Ships in the Build

The Platinum installer bundles the core CAD engine, BricsCAD Shape bridge, Sheet Set Manager, Express Tools, LISP runtime, and the `.brx` developer SDK headers. Network licensing uses the same deployment package with a license server target.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 1809 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Intel Core i3 or AMD Ryzen 3, SSE2 | Intel Core i7 or Ryzen 7, 3.0 GHz+ |
| RAM | 8 GB | 32 GB for 3D and sheet sets |
| GPU / Display | 1920x1080, OpenGL 3.3, 1 GB VRAM | 2560x1440+, OpenGL 4.5, 4 GB VRAM |
| Storage | 12 GB free for install plus cache | SSD with 40 GB free |
| DWG compatibility | Reads/writes DWG 2018 and older | Same, with Sheet Set and PDF publish enabled |

## Key Features

* **DWG-native engine** , opens, edits, and saves DWG files without conversion or proxy objects.
* **Direct 3D modeling** , pushes and pulls solid faces and surfaces without a history tree.
* **Sheet Set Manager** , groups drawings into sheet sets and batch-publishes to PDF.
* **LISP and BRX runtime** , loads AutoLISP and compiled BRX plugins inside the drawing session.
* **Dynamic blocks** , edits parametric block parameters and constraints in place.
* **Batch drawing utilities** , applies scripts across folders of DWG files from the command line.
* **Drawing compare** , highlights additions, deletions, and revisions between two drawing revisions.
* **Network licensing** , activates against a Bricsys license server for multi-seat deployments.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\Bricsys\Bricscad\V24\en_US` | Per-user profile, menus, and workspace layout |
| `%APPDATA%\Bricsys\Bricscad\V24\en_US\Support` | Fonts, plot styles (CTB/STB), and LISP load path |
| `%LOCALAPPDATA%\Bricsys\Bricscad\V24` | Shader cache, thumbnail cache, and recent drawing MRU |
| `%PROGRAMDATA%\Bricsys\Bricscad\V24` | Machine-wide license config, network deployment defaults |
| `%LOCALAPPDATA%\Temp\Bricsys` | Crash dumps and diagnostic logs |
| `C:\Program Files\Bricsys\Bricscad V24` | Application binaries, `bricscad.exe`, SDK headers |

| Setting | Default | Notes |
|---------|---------|-------|
| `STARTUP` open mode | Last drawing | Set to `0` to open blank board on launch |
| License server target | Local | Point `BRX_LICENSE_SERVER` env var at the license host |
| Update channel | Stable | Change in `SETTINGS` > Updates to hold V24 without upgrade |
| Auto-save interval | 10 min | Adjust under `OPTIONS` > Open and Save |
| Diagnostic log level | Warning | Raise to `Debug` only while troubleshooting |
| Telemetry | Enabled | Opt out in `OPTIONS` > System > Privacy |
| `ACADLSPASDOC` | 0 | Set to `1` to reload `acad.lsp` per-document |

## Engine Comparison

| Engine / Mode | File Output | Approx. Model Load (50 MB) | LISP Support | Best For |
|---------------|-------------|----------------------------|--------------|----------|
| BricsCAD Classic | DWG 2018 native | 2.5 s | Yes | 2D drafting and DWG revisions |
| BricsCAD Platinum 3D | DWG 2018 native | 4.1 s | Yes | Direct modeling and mixed 2D/3D work |
| BricsCAD Shape | `.dwg` via bridge | 1.8 s | No | Concept massing before detailed drafting |
| Sheet Set publish | PDF, DWF | n/a | Partial | Deliverables and drawing package output |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open drawing | `Ctrl+O` |
| Save drawing | `Ctrl+S` |
| Command line focus | `Ctrl+9` |
| Properties palette | `Ctrl+1` |
| Sheet Set Manager | `Ctrl+Shift+S` |
| Toggle dynamic UCS | `F6` |
| Toggle object snap | `F3` |
| Copy entities with base point | `Ctrl+Shift+C` |
| Paste as block | `Ctrl+Shift+V` |
| Cancel current command | `Esc` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `/b` | script path | Runs a `.scr` script after launch |
| `/t` | template path | Opens the drawing against a specific `.dwt` template |
| `/nologo` | none | Skips the splash screen on startup |
| `/p` | profile name | Loads a named user profile from `en_US` |
| `/ld` | BRX module | Loads a compiled BRX plugin at startup |
| `/bkg` | none | Runs the session headless for batch tasks |
| `/r` | drawing path | Opens the drawing read-only |
| `/licserver` | hostname | Points the session at a network license server |

```bash
"C:\Program Files\Bricsys\Bricscad V24\bricscad.exe" /nologo /b "C:\Jobs\batch_plot.scr" /licserver licenses.corp.local
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Script completed successfully |
| 1 | Drawing failed to load or template missing |
| 2 | License validation failed |
| 3 | Script error or aborted command |

## Troubleshooting

### Drawing opens with proxy objects

DWG entities from a newer AutoCAD release show as proxy boxes because the object enabler is missing.

1. Confirm the drawing uses DWG 2018 or older format via `FILE` > Save As.
2. Install the matching Bricsys object enabler for the source authoring tool.
3. Run `AUDIT` and `RECOVER` on the file before editing.
4. Reopen in a fresh session and check `PROXYGRAPHICS` is set to `1`.

### Sheet Set publish produces blank PDFs

The publish job completes but pages render white because plot style tables are missing.

1. Verify the CTB/STB file referenced by the sheet set exists under `Support`.
2. Set `PLOTSTYLEMODE` to match the referenced table type.
3. Reassign plot styles per sheet in Sheet Set Manager.
4. Re-publish to a local folder, not a network path with slow writes.

### License server rejects activation

The client reports "license unavailable" even though the server is reachable.

1. Confirm `%PROGRAMDATA%\Bricsys\Bricscad\V24` holds the correct server hostname.
2. Test port reachability from the workstation to the license host.
3. Restart the Bricsys license service on the server.
4. Re-run activation with `/licserver <host>` to override stale config.

### Startup crashes with shader cache errors

The session dies during launch after a GPU driver update.

1. Delete `%LOCALAPPDATA%\Bricsys\Bricscad\V24` shader cache contents.
2. Launch with hardware acceleration disabled in `OPTIONS` > System > Graphics.
3. Roll the GPU driver back to the last known-good version.
4. Attach the latest dump from `%LOCALAPPDATA%\Temp\Bricsys` when filing a report.

## FAQ

### How does Platinum differ from the Pro and Classic editions in V24?

Platinum adds direct 3D modeling, Sheet Set Manager, and the BRX developer runtime. Pro omits direct modeling; Classic is 2D drafting only. All three share the same DWG engine.

### Can I run AutoLISP routines built for AutoCAD in Bricscad V24 Platinum?

Most AutoLISP loads unmodified through the LISP runtime. Functions tied to AutoCAD-only APIs, such as some ActiveX calls, need adjustment or a BRX wrapper.

### Does the batch script runner require a GUI session?

The `/bkg` flag runs headless, but the process still needs a desktop session on Windows 10/11 to resolve plot styles and fonts. Use a logged-in service account for scheduled jobs.

## Notes

Bricscad, Bricsys, and DWG are trademarks of Bricsys NV and Autodesk respectively. This page documents Bricscad V24 Platinum for Windows 10/11 only and reflects the shipping Platinum build. Confirm current licensing and feature tiers with Bricsys before deployment.