# PSHistory

A small Windows tool that shows recent PowerShell commands and flags the risky ones. Made for screenshare checks and quick triage.

## Features

- Lists the latest commands from the PSReadLine history of every user profile it can read, newest first
- Rates each command: **OK**, **Review**, **Suspicious** or **Critical**, with a short reason
- Flags things such as deleted history, cleared event logs, changed file timestamps, Defender exclusions, encoded commands, downloads, Java agents and known Minecraft cheat client names
- Decodes `-EncodedCommand` payloads
- Masks common forms of passwords and tokens
- Search, "Flagged only" filter and export to a text report

## Download

1. Download `PSHistory.exe` from this repository.
2. Run it. To see other users' history, run it as Administrator for best results.

It needs Windows with .NET Framework 4.x. The file is not code-signed, so Windows SmartScreen may show a warning.

## Usage

- **Last** sets how many commands to show from each history file (10 to 5000, default 100).
- Click a row to see the full command, the reason and the file path.
- **Save report** exports the rows currently shown.

## About timestamps

PowerShell history files do not store a time for each command, so PSHistory only shows a time when it has a source for it:

| Time source | Meaning |
|---|---|
| `file` | Last write time of the history file, shown for its newest command |
| `event log` | Latest PowerShell event 4104 with the same command text and user |
| empty | No source, the time is shown as `unknown` |

Treat these times as hints. Editing a history file also changes its write time.

## Limitations

- Deleted history cannot be recovered.
- Only PowerShell is checked, not Command Prompt or other shells.
- Prefetch and most Windows event logs are not analysed.
- Rules are simple text patterns. They can miss things and raise false alarms.
- A command in history does not prove that it succeeded.

## Privacy

PSHistory only reads history, event logs and user profile paths. It sends nothing over the network and writes a file only when you save a report.

Masking is pattern-based and can miss secrets, so check a report before sharing it.
