# How to use pattie-photo

pattie-photo lets you work through a large Recycle Bin without opening it in Windows
Explorer. You can:

- narrow the bin down to the files you care about,
- look at copies of those files,
- then permanently delete them, put them back where they came from, or leave them in the bin.

This guide walks through a full session step by step. If you are comfortable with
PowerShell and want to script things, skip to [Using the commands directly](#using-the-commands-directly).

**Contents**

1. [Before you start](#1-before-you-start)
2. [Get the tool onto the PC](#2-get-the-tool-onto-the-pc)
3. [Start the tool](#3-start-the-tool)
4. [The main menu](#4-the-main-menu)
5. [See what's in the bin: Summary](#5-see-whats-in-the-bin-summary)
6. [Narrow it down: Filter](#6-narrow-it-down-filter)
7. [Review, preview and decide](#7-review-preview-and-decide)
8. [Finishing up and the log file](#8-finishing-up-and-the-log-file)
9. [A suggested plan for a very large bin](#9-a-suggested-plan-for-a-very-large-bin)
10. [Safety: what the tool will and won't do](#10-safety-what-the-tool-will-and-wont-do)
11. [Troubleshooting](#11-troubleshooting)
12. [Using the commands directly](#using-the-commands-directly)

---

## 1. Before you start

You need:

- **Windows 10 or 11.** Windows PowerShell 5.1 is built in. Nothing needs installing.
- **A staging folder.** This is where preview copies go while you look at them. Pick a
  folder on a **different disk** from the slow one if you can, such as a fast internal
  drive or a USB drive. That makes copying and previewing much quicker. The folder doesn't
  need to exist yet; the tool creates it.
- **Enough free space in the staging folder** for the files you preview at one time.
  The tool shows the total size before it copies anything, and you can always pick fewer files.
- **The Windows account that deleted the files.** Each Windows user has their own Recycle
  Bin. If the files were deleted by a different account, see
  [Files deleted by another user](#files-deleted-by-another-user).

## 2. Get the tool onto the PC

Copy the whole `pattie-photo` folder to the PC, for example to `C:\Tools\pattie-photo`.
A USB stick, a ZIP download, or `git clone` all work. The two files that matter are
`pattie-photo.ps1` and `PattiePhoto.psm1`, and they must stay in the same folder.

## 3. Start the tool

1. Open the `pattie-photo` folder in Explorer.
2. Hold **Shift**, right-click an empty space in the folder, and choose
   **Open PowerShell window here**.
   - If you don't see that option, open the Start menu, type `PowerShell`, open
     **Windows PowerShell**, and type `cd C:\Tools\pattie-photo` (your folder path).
3. Type this command, replacing `D:\BinPreview` with your staging folder, and press **Enter**:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\pattie-photo.ps1 -StagingPath D:\BinPreview
   ```

   The `-ExecutionPolicy Bypass` part lets this one script run even if Windows normally
   blocks scripts. It doesn't change any settings on the PC.

The tool then scans the Recycle Bin:

```
Scanning Recycle Bin...
Found 12034 files in 74.2 seconds.
```

The scan reads the bin directly, so it is much faster than Explorer. It can still take a
minute or two for a very large bin on slow disks. It only happens once per session.

While it runs, a progress bar at the top of the window shows a running total, for example
`3,445 files found (9.4 GB) | 625 of 775 items in bin 3 of 3 (E:\) | 41s elapsed`. As long as
those numbers keep climbing, it hasn't stalled. A deleted folder holding thousands of files
can make the numbers pause briefly while it is read.

## 4. The main menu

After the scan you see the main menu. It reappears after every step:

```
==== pattie-photo ====
In Recycle Bin : 12034 files (48.3 GB)
Filter         : (none)
Matching       : 12034 files (48.3 GB)
[F] Set filter  [C] Clear filter  [S] Summary of matches  [R] Review matches  [Q] Quit
Choose>
```

- **In Recycle Bin** is everything that's still in the bin.
- **Filter** shows the filter you've set, if any.
- **Matching** is how many files pass the filter. **Summary** and **Review** work on these files only.

Type a letter and press **Enter**:

| Key | What it does |
| --- | --- |
| **F** | Set a filter. See [section 6](#6-narrow-it-down-filter). |
| **C** | Clear the filter so all files match again. |
| **S** | Show a summary of the matching files. See [section 5](#5-see-whats-in-the-bin-summary). |
| **R** | Pick files from the matches, preview them, and decide what happens. See [section 7](#7-review-preview-and-decide). |
| **Q** | Quit. |

**Files inside deleted folders.** If a whole folder was deleted, every file inside it
(including subfolders) is listed as its own file, with its original path. You can deal with
part of a deleted folder and leave the rest.

## 5. See what's in the bin: Summary

Press **S** to see the matching files grouped three ways:

```
By file type:
Type  Files Size
----  ----- ----
.jpg   8120 21.4 GB
.mp4    410 19.8 GB
.png   2210  3.1 GB
...

Top original folders:
Files Size    Folder
----- ----    ------
 3011 9.2 GB  C:\Users\Pattie\Pictures\2019 Holiday
 1840 4.4 GB  D:\Photos\Phone backup
...

By year deleted:
Year Files Size
---- ----- ----
2021   1500 6.0 GB
2022   4800 18.1 GB
...
```

Use this to decide where to start. The folder names shown here are exactly what you can
type into the **Original folder** filter.

## 6. Narrow it down: Filter

Press **F**. The tool asks a series of questions. **Press Enter to skip any question you
don't need.** Every answer you give must match for a file to be included.

| Question | What to type | Example |
| --- | --- | --- |
| File types | Extensions separated by commas. A dot is optional, and case doesn't matter. | `jpg,jpeg,png` |
| Original folder | The folder the files were deleted from. Subfolders are included automatically. You can use `*` as a wildcard. | `C:\Users\Pattie\Pictures` or `*\Phone backup\*` |
| File name contains | Any part of the file name. | `IMG_2019` |
| Deleted from / to | Date range in which the file was deleted. | `2023-01-01` / `2023-12-31` |
| Created from / to | Date range of the file's "date created". | `2015-06-01` |
| Modified from / to | Date range of the file's "date modified". | |
| Minimum / Maximum size in MB | File size limits. Decimals are fine. | `0.5`, `500` |

Tips:

- **Write dates as YYYY-MM-DD**, for example `2023-07-04`. Other formats like `04/07/2023`
  are read using the PC's regional settings, so they can be ambiguous.
- **The "to" date includes the whole day.** `Deleted to: 2023-12-31` includes files deleted
  at any time on 31 December.
- **Setting a filter replaces the previous one.** To adjust it, press **F** again and enter
  everything you want. Press **C** to go back to all files.
- **Date created is the file system's date.** It's not the date a photo was taken, so it
  often reflects when the file was copied onto the PC.

After you answer the last question, the main menu shows the new **Filter** and **Matching**
count.

## 7. Review, preview and decide

Press **R** to work with the matching files.

### Step 1: Pick files

A window opens listing the matching files with their name, type, original folder, size in
MB, and dates deleted, created and modified.

- **Sort** by clicking a column heading.
- **Search** using the **Filter** box at the top of the window, or **Add criteria** for
  more precise conditions.
- **Select** files with **Ctrl+click** (individual files), **Shift+click** (a range) or
  **Ctrl+A** (everything shown).
- Click **OK** when you're done. Clicking **Cancel** returns you to the main menu.

Only selected files go on to the next step. It's fine to work in batches of a few hundred
files at a time.

> If the window doesn't appear, check whether it opened behind the PowerShell window.

### Step 2: Preview

The tool shows how many files you picked and their total size, then asks:

```
Selected 240 files (612.3 MB).
Copy them to the staging folder to preview? [Y/n]>
```

- Press **Enter** (or **Y**) to copy them. When copying finishes, an Explorer window opens
  on the copies.
- Type **N** to skip previewing and go straight to the decision. That's useful when you
  already know what you want to do with these files.

The copies go into a new subfolder of your staging folder, named something like
`pattie-photo-staging-20261212-101500-123`. Inside it, the files are arranged by their
original location. For example, `C:\Users\Pattie\Pictures\a.jpg` becomes
`...\C\Users\Pattie\Pictures\a.jpg`, so files with the same name don't clash.

In Explorer, choose **View > Large icons** to see photo thumbnails. Double-click a video to play it.

These are copies. The originals stay in the Recycle Bin until you choose what to do.

### Step 3: Decide

```
What should happen to these 240 files?
  [D] Delete permanently   [R] Restore to original location   [K] Keep in Recycle Bin
Choose>
```

**Close any photo or video you have open from the staging folder before choosing.**
Otherwise those copies can't be cleaned up.

- **D: Delete permanently.** The tool asks you to type `DELETE` in capitals to confirm.
  Anything else cancels and returns you to the question. Deleted files are gone for good,
  just as if you had emptied the Recycle Bin.
- **R: Restore.** Each file goes back to the folder it was deleted from, and missing folders
  are recreated. If a file with the same name already exists there, that file is **skipped**
  and stays in the Recycle Bin. Nothing is ever overwritten.
- **K: Keep.** Nothing happens. The files stay in the Recycle Bin and keep appearing in the
  tool.

Afterwards you see a short result, for example:

```
  Deleted: 240
```

or for a restore:

```
  Restored: 238
  Skipped: 2
```

The preview copies are then deleted. If you chose Keep, the tool first asks you to close any
preview windows and press Enter. Files you deleted or restored disappear from the main menu
counts.

## 8. Finishing up and the log file

Press **Q** at the main menu to quit.

Every delete and restore is recorded in **`pattie-photo-log.csv`** in your staging folder,
including skipped and failed items. The log keeps growing across sessions. You can open it
in Excel. Its columns are:

| Column | Meaning |
| --- | --- |
| Timestamp | When the action happened. |
| Action | `Delete` or `Restore`. |
| Result | `Deleted`, `Restored`, `Skipped` or `Failed`. |
| OriginalPath | Where the file was originally. |
| BinPath | Where it was inside the Recycle Bin. |
| Message | The reason for a skip or failure. |

Don't put anything else of value inside the `pattie-photo-staging-...` subfolders, because
the tool deletes them. The tool never deletes anything else in your staging folder.

## 9. A suggested plan for a very large bin

1. **Get the big picture.** Press **S** to see which file types, folders and years make up
   most of the bin.
2. **Clear out the obvious junk first.** For example, filter to non-photo types such as
   `tmp,log,ini,db` (or `xmp` sidecar files if you don't use them), review them, and delete
   them without previewing.
3. **Work one folder at a time.** Filter by **Original folder** using a name from the
   summary, preview a batch, and decide.
4. **Use dates to split big folders.** For example, use **Deleted from/to** one year at a
   time, or **Created from/to** to find a particular trip or event.
5. **When unsure, Keep.** Files stay safely in the bin and you can come back to them in a
   later session.
6. **Restore before you delete.** If you find a set of photos to keep, restore them first.
   That shrinks the bin, and everything left is more likely to be junk.

You don't need to finish in one sitting. Each time you start the tool it rescans the bin
and shows what's left.

## 10. Safety: what the tool will and won't do

- **Nothing changes until you choose D or R** in the decision step. Scanning, summaries,
  filters and previews never change the Recycle Bin.
- **Permanent delete asks you to type `DELETE`,** and only affects the files you selected.
- **Restore never overwrites** an existing file.
- **It only touches the Recycle Bin and its own staging subfolders.** It never deletes your
  live files or anything else in the staging folder.
- **Explorer stays in sync.** Deleting or restoring through the tool is the same as doing it
  in Explorer, which will show the change the next time you open the Recycle Bin.
- **Partly cleared folders stay in the bin.** If you delete or restore only some files from a
  deleted folder, that folder stays in the bin until it's empty. Explorer may show its
  original size until then.

## 11. Troubleshooting

**"running scripts is disabled on this system"**
You started the script without the bypass. Use the full command from
[section 3](#3-start-the-tool):
`powershell -ExecutionPolicy Bypass -File .\pattie-photo.ps1 -StagingPath D:\BinPreview`

**"Found 0 files", or fewer than expected**
The files were probably deleted under a different Windows account. See
[Files deleted by another user](#files-deleted-by-another-user).

#### Files deleted by another user
1. Open the Start menu and type `PowerShell`.
2. Right-click **Windows PowerShell** and choose **Run as administrator**.
3. `cd` to the tool's folder.
4. Add `-AllUsers` to the command:

```powershell
powershell -ExecutionPolicy Bypass -File .\pattie-photo.ps1 -StagingPath D:\BinPreview -AllUsers
```

**The picker window doesn't appear**
Check behind the PowerShell window and on the taskbar. Run the tool in **Windows PowerShell**
on the PC itself, not over a remote PowerShell connection, because the picker needs a desktop.

**"Could not fully remove staging folder ... is a preview still open?"**
A photo or video was still open from the staging folder. Close it and delete that
`pattie-photo-staging-...` subfolder yourself. It only contains copies.

**"Could not copy ..." or "Failed to restore ..." mentioning the path**
The original path is probably very long (over about 260 characters), which older Windows
tools struggle with. Try restoring or deleting that file through Explorer instead.

**A restore was "Skipped"**
A file with the same name already exists at the original location. Compare the two, then
rename or move the existing one and restore again, or delete the copy in the bin.

**The scan is slow**
That's expected on old RAID or HDD setups with thousands of files. It still avoids
Explorer's much slower loading. The scan happens only once per session.

---

## Using the commands directly

For scripting, or for bulk actions without the menu, load the module in PowerShell:

```powershell
cd C:\Tools\pattie-photo
powershell -ExecutionPolicy Bypass     # if scripts are blocked: opens a PowerShell session where they're allowed
Import-Module .\PattiePhoto.psm1
```

| Command | Purpose |
| --- | --- |
| `Get-BinItem` | List every file in the Recycle Bin. `-AllUsers` needs admin; `-Path` reads one bin folder. |
| `Select-BinItem` | Filter files. See the parameters below. |
| `Copy-BinItemToStaging` | Copy files to a preview folder, keeping their original paths. |
| `New-BinStagingFolder` / `Remove-BinStagingFolder` | Create or remove a preview session folder. |
| `Remove-BinItem` | Permanently delete files. Supports `-WhatIf` and `-LogPath`, and asks for confirmation unless you add `-Confirm:$false`. |
| `Restore-BinItem` | Move files back to their original locations. Supports `-WhatIf` and `-LogPath`. |
| `Start-BinReview` | The interactive menu, the same as running `pattie-photo.ps1`. |

`Select-BinItem` parameters:

| Parameter | Notes |
| --- | --- |
| `-Extension jpg,png` | Accepts `jpg`, `.jpg` or `*.jpg`, in any case. |
| `-OriginalPath 'C:\Pics'` | Without wildcards it matches that folder and its subfolders. With `*` or `?` it's matched as a pattern against the full original path. |
| `-Name 'IMG_*'` | Wildcard pattern for the file name. |
| `-DeletedAfter` / `-DeletedBefore` | `After` includes the date; `Before` excludes it. |
| `-CreatedAfter` / `-CreatedBefore` | As above. |
| `-ModifiedAfter` / `-ModifiedBefore` | As above. |
| `-MinSize` / `-MaxSize` | In bytes. PowerShell understands `5MB` and `1GB`. |

Each file has these properties: `Name`, `Extension`, `OriginalFolder`, `OriginalPath`,
`Size`, `DeletedDate`, `CreatedDate`, `ModifiedDate`, `InFolder` (whether it was part of a
deleted folder) and `BinPath`.

### Examples

Scan once and keep the results in a variable, so later filtering is instant:

```powershell
$items = Get-BinItem
$items.Count
```

Export the whole bin listing to open in Excel:

```powershell
$items | Select-Object Name, Extension, OriginalFolder, Size, DeletedDate, CreatedDate, ModifiedDate |
    Export-Csv D:\BinPreview\bin-listing.csv -NoTypeInformation -Encoding UTF8
```

Do a dry run of deleting every `.tmp` and `.log` file. This shows what would happen without
doing it:

```powershell
$items | Select-BinItem -Extension tmp,log | Remove-BinItem -WhatIf
```

Then do it for real, with a log:

```powershell
$items | Select-BinItem -Extension tmp,log | Remove-BinItem -Confirm:$false -LogPath D:\BinPreview\log.csv
```

Restore all photos deleted from one folder during 2023:

```powershell
$items | Select-BinItem -OriginalPath 'C:\Users\Pattie\Pictures' -Extension jpg,jpeg,png `
    -DeletedAfter 2023-01-01 -DeletedBefore 2024-01-01 |
    Restore-BinItem -LogPath D:\BinPreview\log.csv
```

Preview the 50 largest videos:

```powershell
$session = New-BinStagingFolder -StagingPath D:\BinPreview
$items | Select-BinItem -Extension mp4,mov,avi | Sort-Object Size -Descending |
    Select-Object -First 50 | Copy-BinItemToStaging -Destination $session
Invoke-Item $session
# ...when finished:
Remove-BinStagingFolder -Path $session
```

After deleting or restoring, run `$items = Get-BinItem` again so the variable reflects what's
left in the bin.
