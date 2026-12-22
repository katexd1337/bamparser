<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=FFFFFF&center=true&vCenter=true&width=600&height=70&lines=KATEXD1337;BAM+PARSER">
  <img alt="KATEXD1337 BAM Parser" src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=40&duration=2400&pause=1600&color=111111&center=true&vCenter=true&width=600&height=70&lines=KATEXD1337;BAM+PARSER">
</picture>

A minimal Windows forensic utility for reading Background Activity Moderator (BAM) execution records.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-111111?style=flat-square)
![Language](https://img.shields.io/badge/C%2B%2B-17-111111?style=flat-square&logo=cplusplus&logoColor=white)
![UI](https://img.shields.io/badge/UI-WebView2-111111?style=flat-square)
![Architecture](https://img.shields.io/badge/arch-x64-111111?style=flat-square)
![Access](https://img.shields.io/badge/registry-read--only-111111?style=flat-square)

<br>

<img src="docs/screenshots/overview.png" alt="Main window with summary cards and BAM entries" width="100%">

</div>

## Overview

Windows keeps the last execution time of programs, per user, under the BAM service key. KATEXD1337 reads those values and presents them in a searchable, sortable view.

## Features

- Total entries, user profiles and last activity at a glance
- Search by executable name or path, filter by user SID, sort by execution time
- Detail panel with one-click copy for path, timestamp and SID
- CSV export of the visible records (UTF-8)
- Single executable with the interface embedded
- DevTools, context menu and browser shortcuts disabled

## Screenshots

| Record details | Search and SID filter |
| :---: | :---: |
| <img src="docs/screenshots/details.png" alt="Record detail panel"> | <img src="docs/screenshots/filter.png" alt="Search results with the SID filter open"> |

<sub>Screenshots show sample data.</sub>

## Requirements

| Component | Requirement |
| --- | --- |
| OS | Windows 10 (1709 or later) or Windows 11, x64 |
| Runtime | [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) |
| Privileges | Administrator |
| Build tools | Visual Studio Build Tools with **Desktop development with C++** and a Windows SDK |

## Build

```bat
build.bat
```

The script locates the Visual Studio tools, downloads the WebView2 SDK from NuGet on first run and produces `KATEXD1337.exe`.

## Shortcuts

| Key | Action |
| --- | --- |
| `/` | Focus search |
| `Enter` | Open the selected record |
| `Esc` | Close the panel or menu |
| `F5` | Rescan the registry |
| `Ctrl` + `E` | Export CSV |

## Data source

```text
HKLM\SYSTEM\CurrentControlSet\Services\bam\State\UserSettings\<SID>
```

Older layouts (`bam\UserSettings` and `ControlSet001`) are used as fallbacks.

## Project layout

```text
├── KATEXD1337_BAM_PARSER.cpp   Native host and registry reader
├── KATEXD1337.html             Interface
├── app.rc                      Embeds the interface into the executable
├── build.bat                   Build script
└── docs/screenshots/
```

## Forensic notes

- BAM stores the most recent execution of an entry, not a full execution history.
- A missing record does not prove that a program never ran.
- Run the tool only on systems you own or are authorised to examine.
