# pattie-photo

Windows Recycle Bin file reviewer. It filters, previews, restores and permanently deletes
Recycle Bin items without opening the bin in Explorer, which can take a very long time when
the bin holds thousands of files on a slow disk.

- **Filter** by file type, original folder, name, size, and date deleted, created or modified.
- **Summarise** the bin by file type, original folder and year deleted.
- **Preview** a selection by copying it to a staging folder. The copies are cleaned up afterwards.
- **Decide**: permanently delete, restore to the original location, or keep in the bin.
- Files inside deleted folders are listed and handled individually.
- Every delete and restore is logged to a CSV file.

Requires Windows PowerShell 5.1 (Windows 10/11). Nothing else needs installing.

## Quick start

From the project folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\pattie-photo.ps1 -StagingPath D:\BinPreview
```

`-StagingPath` is where preview copies and the log go. Ideally put it on a different disk
from the one being reviewed. Add `-AllUsers` from an Administrator PowerShell to include
other users' Recycle Bins.

**See the [usage guide](docs/USAGE.md)** for a step-by-step walkthrough, tips for very large
bins, troubleshooting, and how to script it with the module's commands:

```powershell
Import-Module .\PattiePhoto.psm1
Get-BinItem | Select-BinItem -Extension tmp,log | Remove-BinItem -WhatIf
```

## How it works

Each drive keeps deleted items in a hidden folder, `X:\$Recycle.Bin\<user SID>\`, as pairs
of files:

- `$Ixxxxxx.ext` holds the metadata: original path, size and date deleted.
- `$Rxxxxxx.ext` is the deleted file itself, or a folder holding a deleted folder's contents.

pattie-photo reads these files directly instead of going through the Windows Shell, which
is what makes it fast. Deleting permanently removes the `$R`/`$I` pair, the same thing
emptying the Recycle Bin does. Restoring moves the file back to its original path and
never overwrites an existing file.

## Project layout

| Path | Contents |
| --- | --- |
| `pattie-photo.ps1` | Interactive entry point |
| `PattiePhoto.psm1` | All logic and the public commands |
| `tests/` | Pester tests |
| `docs/USAGE.md` | User guide |

## Development

```powershell
Invoke-Pester .\tests
```

The tests build a fake Recycle Bin in Pester's TestDrive and never touch the real one.
They use Pester 3 syntax, which ships with Windows 10, and also run on Pester 4.
