---
title: Guide
lang: en
toc: true
alt: /guida
---
# HugeCommander — user guide

This guide explains how to use HugeCommander. Each section says what a feature
does and which keys to use. Press F1 at any time to see all shortcuts.

## Getting started

At startup the app reopens your last session: panes, tabs, folders and window
size. You work
with two panes side by side. Tab switches between them. F5 copies and F6 moves
to the other pane, F7 creates a folder, F8 or Delete sends to the Recycle Bin.
If you come from Total Commander, your shortcuts are imported automatically.

## Panes, tabs and layouts

Two to four panes, each with its own tabs. Five layouts: Alt+1 single, Alt+2
two side by side, Alt+3 two stacked, Alt+4 one large and two, Alt+5 2×2 grid.
Alt+0 opens the picker. Drag the dividers; double-click one to reset it to the
middle. The sidebar's border drags too; a double click goes back to its
standard width.

- Ctrl+T new tab, Ctrl+W closes it, Ctrl+Tab and Ctrl+Shift+Tab switch tabs.
- Ctrl+U swaps the two panes.
- **Locked tabs (Alt+L, or right-click the tab):** the tab shows a lock and
  stays on its folder; opening another folder from it opens a new tab next to
  it. In Settings › Panes you can let the tab browse instead and go back to its
  folder when you choose it again, and decide whether Ctrl+W may close it.
- **Thumbnails (Ctrl+Shift+F1):** the tab shows the folder as tiles with
  Windows' thumbnails; the arrow keys move between tiles. Size, and thumbnails
  in network folders too, in Settings › Panes.
- **Column view (Ctrl+Shift+F3):** as the Finder's column view, one column
  per folder, from the folder where you turn it on down to the open one, then
  the content of the folder under the cursor (for a file: thumbnail or icon,
  kind, size and dates). ↑↓ in the column, → enters the folder, ← goes back
  to the column before (from the first, the folder above becomes the first);
  Enter, type-to-filter, F3…F8, Ctrl+C/X/V, the menu, dragging and tags act
  on the column with the cursor, which is the tab's folder. A click in
  another column moves the cursor there; files dropped on a column or on one
  of its folders go into it. Column width (also by dragging a border) and the
  file's last column in Settings › Panes. Not on FTP/SFTP servers, inside
  archives or in the list of shares (there the tab stays a list).
- **Columns:** right-click the header to choose which are shown; drag them to
  reorder. Besides name, dates, type, size and attributes there are Windows'
  properties: image dimensions, date taken, length, title, authors, file
  version, camera model, bit rate. They are read in the background only for
  the rows on screen and remembered; they sort like the others (files without
  the value last). They are not read in network folders, on FTP/SFTP servers
  or inside archives; for online-only files (OneDrive) Windows' cache is used,
  without downloading them.
- Ctrl+Shift+S saves the panes' tabs under a name ("Saved tabs" in the sidebar);
  click to reopen them.
- **Flat view (Ctrl+B):** the tab lists every file of the folder and of its
  subfolders in one list, each with its folder in grey before the name
  (`docs\manuals\guide.pdf`), as Total Commander's branch view. Sorting,
  filter as you type (on the file name), selection, F3, F4, F5, F6, F8, F2 and
  the preview work as usual; Ctrl+R reads it again. It is read in the
  background: the status bar shows how many folders and files so far, × or Esc
  cancel. It stops at 200,000 files (the status bar says so). Ctrl+B again, a
  click on "Flat view" or leaving the folder go back to the normal list.
  Folders are not listed, as in Total Commander, unless you turn on Settings ›
  Panes › "Flat view (Ctrl+B): folders too". Not on FTP/SFTP servers or inside archives.
  If the reading fails, the tab goes back to the normal listing and a notice
  says why (the same for a saved search).
- **Colored tags:** as in the Mac Finder, files and folders get red, orange,
  yellow, green, blue, purple or gray tags. Ctrl+1…Ctrl+9 put the first…ninth
  tag on the marked files (or the one under the cursor); if they all have it
  already, they take it off. Ctrl+0 takes them all off. Also with right click
  › "Tags…" and in the details pane (Alt+Shift+P), where a click on a dot puts
  the tag on or takes it off. Colored dots show next to the name, in the list,
  the thumbnails and the flat view; the "Tags" column (right-click the header)
  sorts by tag. As soon as a file has a tag, the sidebar shows a "Tags"
  section: a click on a tag shows every file that has it, on every drive. In
  Settings › Panes you rename them, add more (up to 64) and choose to color
  the whole row. Tags follow the file when you rename or move it, also with
  other programs, and when you copy it with F5; they go to the Recycle Bin
  with it (a new file saved under the same name starts untagged). They work on the PC's drives and network folders, not on FTP/SFTP
  servers or inside archives. The file stays as it is: tags are only written
  to `tags.json` (see the [privacy policy](privacy.md)).

## Navigation

- Arrow keys, PgUp, PgDn, Home, End move the selection.
- Enter opens; Backspace or Alt+↑ goes up a folder; Ctrl+\ goes to the drive root.
- Alt+← and Alt+→, or the mouse side buttons: back and forward.
- **Recent folders (Alt+↓, or right-click the ← → arrows):** the folders opened
  lately; type to filter, Enter opens, Delete removes. How many to keep and
  whether to remember them after a restart in Settings › Panes.
- Ctrl+L: go to a path, also `\\server\share`. In text fields Shift+arrows
  select, Ctrl+arrows jump by a word.
- **Terminal (Ctrl+Shift+T):** already in the pane's folder; Settings › General
  chooses PowerShell 7 (the default, when installed), Windows PowerShell, the
  Command Prompt or Git Bash, also for Claude Code chats. It opens in the window
  chosen in Windows (Windows Terminal or the console), in Windows Terminal with the
  shell's profile, so its colors and font; Ctrl+Alt+Shift+T opens it as
  administrator.
- Ctrl+R reloads (usually not needed: lists update by themselves).
- Ctrl+H shows or hides hidden files.
- Ctrl+F3, Ctrl+F4, Ctrl+F5, Ctrl+F6 sort by name, extension, date, size.
- Typing letters filters the list (quick search).
- In a git repository, each name shows the letter of `git status`: M modified,
  U untracked, A added, R renamed, D deleted, ! conflict; a folder with changes
  inside gets a dot, ignored files are greyed. The pane header shows the
  branch (↑ commits to push, ↓ to pull, ● files changed), the status bar the
  last commit of the selected file. All of it updates by itself, also after a
  git command given in a terminal. Alt+Shift+D compares the file with the
  last commit; in the F3 viewer, Alt+B shows who wrote each line and when.
  Needs git installed. For safety the letters do not appear on network drives
  and in repositories whose configuration would make git run a program (for
  example an extracted archive holding a crafted `.git`).

Selection: Space or Insert marks a file, Ctrl+A all, Shift+arrows a range.
Numpad `+`, `-`, `*` select a group (`*.txt`), deselect it, invert the
selection; Esc clears the selection.

## File operations

- **Copy and move (F5, F6):** they run in the background, in a panel at the
  bottom right with progress, speed and time left. You can pause, cancel (files
  already copied stay) and, if something fails, "Retry" repeats only the failed
  files. "In background" closes the panel and leaves a pill in the status bar.
  It never overwrites without asking. Two files with the same name in the
  same operation (from the flat view, a saved search or the columns) never
  land on each other: the second arrives as "name (2)" and the final notice
  says so. Moving to another drive deletes only the files that arrived:
  whatever could not be copied, or appeared meanwhile, stays where it was.
- **Recycle Bin (F8, Delete):** files go to the Recycle Bin, with a confirmation.
  A network folder or a removable drive has no Recycle Bin: there the
  confirmation says the delete is permanent.
- **Rename (F2 or Shift+F6):** selects the name without the extension.
- **Attributes and dates (Alt+A):** read-only, hidden, system, archive,
  modified and created dates of the selected files, also inside subfolders.
- **Access denied:** when an operation fails because Windows denies access,
  the operations panel offers "Retry as administrator", which repeats only
  those items after Windows asks for consent (from the Recycle Bin the delete
  becomes permanent, and the button says so).
- **Multi-rename (Ctrl+M):** name mask, search and replace (also with a regular
  expression, Alt+R), letter case (Alt+C). The preview shows each new name; with
  a name in red nothing is renamed.
- **Undo (Ctrl+Z):** undoes the last operation (copy, move, rename, recycle,
  new folder), after a confirmation that says what will happen.
- **Copy, cut, paste (Ctrl+C, Ctrl+X, Ctrl+V):** with the Windows clipboard,
  also to and from File Explorer.
- **Folder sizes:** Space on a folder, or Alt+Shift+Enter for all the folders
  shown. The calculation runs in the background.
- **Checksums (Ctrl+Shift+H):** SHA-256, SHA-1 or MD5 (Tab switches). Paste the
  checksum published on a website and the matching file turns green.
- Ctrl+Shift+C copies full paths, Alt+Shift+C only the names.
- **Right-click**, Shift+F10 or the Menu key: the program's menu with the
  commands that apply to the selection, each with its key; at the bottom
  "More Windows options…" opens the Windows menu (Shift+right-click opens it
  directly). In Settings › General, "Right-click menu" can give the right click
  the Windows menu, and then Shift+right-click opens the program's one.
  Shift+Enter: "Open with".
- **Key bar** at the bottom: F3 View, F4 Edit, F5 Copy, F6 Move, F7 New
  folder, F8 Delete, Alt+F7 Search, also with a click. Turn it off in
  Settings › Panes.
- **Command palette (Ctrl+Shift+P)** and the "…" button in the top bar: every
  command by name, with its key; type to search, Enter runs it.

## Folder comparison and synchronization

- **Shift+F2** compares the two folders across the whole tree. Colors: purple
  on one side only, green newer, gray older, orange different. A second
  Shift+F2 shows only the differences, a third turns the comparison off.
- **Aligned rows:** as in Beyond Compare, the same file sits on the same row
  in both panes; where it is missing on one side there is a hatched empty row.
  Both sides scroll together.
- **Criteria:** the active criteria are shown above the panes; a click on one
  turns it on or off and compares again. "Options…" or Ctrl+Shift+F2 opens
  all of them (date, size, content, filters).
- **Ctrl+Shift+Y:** browsing moves together on both sides.
- **Ctrl+Shift+→ / ←:** copy the selection to the right or to the left.
- **Ctrl+Shift+F5:** synchronize, with a list of every copy and its direction
  (Tab changes the direction for all, Space for one row). It deletes nothing;
  Ctrl+Z removes what it created.

With more than two panes, the app first asks which two to compare.

## Comparing and merging files

- **Ctrl+Shift+D** compares two text files (one per pane, or two marked). Jump
  between differences with F7 and F8 or ◀ ▶. The arrows next to each block
  copy it; Enter, F2 or a double click edits the line, Tab (or a click on the
  file name) switches side, Ctrl+S saves, Ctrl+Z undoes.
  Alt+1 all lines, Alt+2 only differences, Alt+3 only identical lines, Alt+4
  ignores minor differences (spaces, empty lines).
- **Two images** are compared as images: Alt+1 side by side (same zoom and
  position: the wheel zooms, dragging moves both), Alt+2 only the different
  pixels, in magenta, with how many and the percentage, Alt+3 one over the
  other with a slider (← → or a click) for how much of the right one shows.
  + and − zoom in and out, 0 fits the window. Different sizes are aligned
  top left; both sizes are under the names.
- **Two binary files** (or a binary and a text file) are compared byte by
  byte: rows of 16 bytes with the offset, hex and characters of each side,
  the different bytes highlighted. F7 and F8 (or Alt+↑↓) move between blocks
  of differences, ↑↓ and PgUp/PgDn scroll. It works on files of any size;
  after 10,000 blocks of differences the comparison stops and says so.
- Ctrl+R reads the files again, Ctrl+U swaps the sides, Esc closes: in all
  three comparisons. From the folder comparison too, Ctrl+Shift+D on the
  pair picks the right comparison by itself.
- **Ctrl+Shift+M**, three-way merge (base, mine, theirs): on a file with git
  conflicts, on three marked files, or on two (it asks for the base). For each
  conflict: Ctrl+Shift+← mine, → theirs, ↓ both, ↑ the base. F7 and F8 move
  between conflicts, Ctrl+Z undoes, Ctrl+S saves (only when all are
  resolved), Esc closes. Every command also has its button.

## Editor

F4 opens the file in the built-in editor, also from the F3 viewer at the line
it shows; Shift+F4 opens it with the external editor, chosen in Settings ›
General (Notepad++, VS Code or any program; `%1` in the arguments is the
file). The main commands are also buttons at the top. Ctrl+S saves (keeping
the file's encoding and line breaks; a file that mixes two kinds gets the first
line's everywhere, and the header says so), Esc closes and asks whether to save. If
another program changes the file while it is open, it is reloaded on its own
when there are no changes here; with changes a notice asks whether to keep
them or reload.

- **Find:** Ctrl+F (matches light up as you type), F3 and Shift+F3 for next
  and previous; Alt+C matches case, Alt+R uses a regular expression. Ctrl+H
  replaces: Enter one at a time, Ctrl+Alt+Enter all. Ctrl+G goes to a line.
- **Lines:** Ctrl+D duplicates, Alt+↑/↓ moves, Ctrl+Shift+K deletes, Ctrl+/
  comments or uncomments, Tab and Shift+Tab change the indentation.
- **Git:** left of the line numbers a bar marks the lines changed since the
  last commit (green added, orange modified, red where lines are missing).
- Alt+W wraps long lines.
- **Markdown:** in .md files the Text, Side by side and View buttons (or
  Ctrl+Shift+V) show the document laid out, following what you type. A link to
  another note opens it; images on the internet are not downloaded. In
  Settings › General you choose how they open.
- **A window of its own:** "Detach" or Ctrl+Shift+N moves the editor to its own
  window, one for each file. They stay open when you close the main one, and
  ask whether to save before closing. In Settings › General, "Editor in a
  window of its own" always opens them that way.

## Preview

- **Ctrl+Q:** preview in the other pane, updated as you move. Ctrl+→ (or a
  click) sends the arrow keys to the preview; Esc, Tab or Ctrl+← go back to the list.
- **F3:** full-window preview. N and P: next and previous file. Esc closes.
- **Images:** the wheel zooms where the mouse is and dragging moves around;
  **+** and **−** zoom in and out, the arrow keys move, **0** shows it whole,
  **1** (or a double click) at its real size. A double click on an enlarged
  one shows it whole again. The percentage is at the bottom right.
- **In its own window:** Ctrl+Shift+N, or the button at the top right of the
  preview. Keep as many open as you like, one per file; they stay even when
  the main window closes. N and P change file, F4 opens it in the editor, Esc
  closes; quick actions stay in the main window. In Settings › Viewer,
  «Viewer in a window of its own» makes F3 always open this way.
- Alt+W wraps long lines. You can view code, CSV, images and binary files
  (hex). In the preview, text can be selected and Ctrl+C copies it.
- **PDF:** the real pages, one at a time, whole or as wide as the preview
  (Settings › Viewer). ← → or PgUp/PgDn change page, Home and End go to the
  first and last.
- **Office documents** and other files Windows can thumbnail: the first page,
  as Windows shows it.
- **Audio and video** (mp3, m4a, wav, flac, wma, mp4, mov, mkv, avi, wmv…):
  played by Windows, with the codecs it has. A video shows its first frame
  at once, with resolution and length; a song its cover, if it has one, with
  title, artist and album. Nothing starts by itself (this can be changed in
  Settings › Viewer, with the starting volume and looping). With the arrow
  keys on the preview (F3, or Ctrl+→ in Ctrl+Q): **Space** plays or pauses,
  **← →** go back and forward 5 seconds, **↑↓** change the volume, **M**
  mutes and unmutes. A click or a drag on the time bar goes to that point.
  Moving to another file or closing the preview stops everything; the file
  stays free even while it plays (it can be renamed or deleted). Files on
  FTP/SFTP servers and inside archives do not play (extract them first); a
  OneDrive online-only file is downloaded only when you press Space. HEVC,
  AV1, VP9 and Ogg need the free extensions from the Microsoft Store: the
  message says which.
- **Quick actions:** at the top of the preview, in the right-click menu and
  in the command palette (Ctrl+Shift+P). They work on the marked files, or
  on the selected one; they run in the background, with progress in the
  operations panel, and a new file never goes over an existing one (it
  becomes «name (2)»).
  - Images: **R** and **L** (in the preview) rotate them right and left, in
    place, losing nothing: JPEGs losslessly when their sides are multiples
    of 16 (otherwise it asks first), with their metadata and starting from
    how the image is shown (the EXIF orientation); PNGs with their metadata,
    WebPs with colour profile and EXIF, BMPs. Animated PNGs and WebPs, WebPs
    with XMP metadata and TIFFs (pages and metadata) are not rotated in
    place: the error says so and the file stays as it is; for a rotated copy,
    convert it to PNG first. Ctrl+Z puts them back exactly as they were.
    **Resize…** (50%, 1920x1080 or
    the longer side) and **Convert…** (PNG, JPEG, WebP, BMP, TIFF) make new
    files.
  - PDF: **Merge** the marked PDFs into a new one, in list order; **Copy
    pages…** and **Remove pages…** (for example `1-3, 8`) make a new PDF;
    **Split** makes one per page. The original stays as it is.
  - Text: **Encoding and line endings…** converts to UTF-8, UTF-8 with BOM,
    UTF-16 or ANSI, or sets line endings to CRLF or LF. It first tells how
    many files change and asks: the files are rewritten in place and Ctrl+Z
    does not bring them back. The file stays the same file: permissions,
    attributes, creation date and alternate streams (the "Mark of the Web"
    of downloaded files) stay; a symbolic link stays a link and the file it
    points to changes; a file with more hard links is rewritten in place, so
    all its names see the new contents.
  - Ctrl+Z puts the new files in the Recycle Bin. In Settings › Viewer: the
    quality of the JPEGs created and whether new files go next to the
    original or into the other pane's folder.
- **Details (Alt+Shift+P or Alt+Enter, or «…» › Details pane):** in the other pane, instead
  of the preview, the selected file's properties: name, type, size, dates and
  attributes, then Windows' own, grouped as in File Explorer › Properties ›
  Details, with Windows' names. Title, tags, rating, authors and comments can
  be changed: click the value, or Ctrl+→, ↑↓ and Enter (or F2); Esc or Tab go
  back to the list. Empty properties that can be added show «add» (hide them
  in Settings › Panes).

## Search

- **Alt+F7:** search by name, by text inside files, or both. Tab moves between fields.
- **Instant search:** by name, results arrive as you type, in this folder or on
  all drives (Alt+D or a click). No administrator rights needed. You can turn it
  on or off in the settings.
- **Text search:** each result shows the first matching line. Enter opens the
  file at that line. It skips binary files, files over 32 MB and cloud-only files.
- **Filters:** add to the name `ext:pdf` (also `ext:jpg;png`), `size:>100mb`
  (or `<`, `>=`, `1mb..10mb`), `dm:today` (`yesterday`, `thisweek`,
  `thismonth`, `thisyear`, a date such as `2024`, `2024-05`, `12/05/2024`,
  also with `>` `<` `..`), `folder:` or `file:`, `tag:red` (also
  `etichetta:` or the Italian name `tag:rosso`, `tag:red;blue` for either,
  `tag:` alone for any tag). Example: `invoice ext:pdf dm:thisyear`. A saved
  search with `tag:` is a "smart folder": each time it shows the files that
  have the tag now. The Italian words work too (`dim:`, `oggi`, `cartella:`).
  The "?" button next to the name shows the whole syntax with examples: a
  click adds one.
- **Duplicate files:** type `dupe:` (with other filters if you like, e.g.
  `dupe: ext:jpg size:>1mb`) and press Enter: it finds files with the same
  content, really comparing them. Groups that free the most space come first,
  the oldest file first. Insert marks a file, Ctrl+Shift+A marks every copy
  but the oldest, F8 sends the marked ones to the Recycle Bin (Ctrl+Z brings
  them back).
- **Saved searches:** Ctrl+S (or "Save…") in the search keeps it under a name,
  with its filters, text, folder or "every drive". It shows under "Saved
  searches" in the sidebar and in Ctrl+D after the favorites: a click (or
  Enter) runs it again and shows its current results in the tab, like a folder
  with the path before each name; you work there as in a folder (F3, F5,
  F8…). Ctrl+R runs it again; Ctrl+B or leaving go back to the folder. On
  hover, the pencil renames it and × removes it (the files stay); saving the
  same name again updates it.

## Disk usage

Ctrl+Shift+U shows what takes space in the pane's folder: on the left its
folders and files, biggest first, with a bar and the share; on the right the
treemap, where each rectangle is as big as what it weighs and folders show
what is inside them, files coloured by kind. Enter or a double click opens a
folder (or shows the file in its pane), Backspace or "Up" goes up, Esc or
"Close" closes. With
the drive index it opens at once, even for a whole drive.

## Archives, network and favorites

- **Archives:** Enter on a `.zip`, `.7z`, `.rar`, `.tar` or `.tar.gz` opens it
  like a folder, with preview; F5 copies out. Alt+F5 packs: the format follows the name you type (`.zip` unless
  you change it). Alt+F9 extracts. If the archive was downloaded from the
  internet, the files that come out of it are marked as downloaded too, so
  Windows and Office open them with the same care.
- **Changing an archive:** in a `.zip`, `.7z`, `.tar` or `.tar.gz` opened like
  a folder, F5 from the other pane (or Ctrl+V, or dragging) copies files in, F7
  makes a folder, F2 renames, F8 deletes. There is no Recycle Bin inside an
  archive and Ctrl+Z does not undo: F8 asks first. The archive is written
  again beside the old one and replaces it only at the end: if you cancel or
  something goes wrong, it stays as it was (you need free space for a copy).
  Files added to a password-protected archive get the same password. Moving
  (F6) in or out is not possible: copy, then delete.
- **RAR:** read (RAR5 and archives split in parts, `.part1.rar` or `.r00`,
  too) with the reader Windows already has; not created.
- **Password-protected archives:** password-protected zip, 7z and RAR files open,
  preview and extract: the first time the "Password-protected archive" window
  appears; a wrong password is reported and you can try again. The password
  stays in memory while the app is open, never on disk. To create an archive
  with a password, press Tab in Alt+F5 and type the password (`.zip` and
  `.7z` only, AES-256 encryption; in `.7z` files the file names are
  encrypted too). A file opened from a password-protected archive is an
  unencrypted temporary copy.
- **Network and NAS:** type `\\server` for the list of shares (Ctrl+L), or
  `\\server\share`. If the server asks you to sign in, the "Network sign-in"
  window appears: user name (`DOMAIN\user` works too) and password;
  "Remember my credentials" saves them in Windows Credential Manager.
  Backspace returns to the list.
- **SFTP, FTP and FTPS servers (Ctrl+F):** protocol, server, user and password
  (or a private key for SFTP); the server opens like a folder and stays under
  "Network". F5 and F6 copy and move between the computer and the server, F2
  renames, F7 creates a folder, F8 deletes permanently (a server has no Recycle
  Bin), F3 shows a downloaded copy. The first time you connect to an SFTP
  server you confirm its key fingerprint; if it later changes, the program
  refuses to connect and says so. The same for an FTPS server with "Accept an
  invalid certificate": you confirm the certificate's fingerprint, and if it
  changes the connection is refused. Files downloaded from a server are marked
  as downloaded from the internet. Ctrl+Shift+F disconnects.
- **Favorites:** Ctrl+D (1–9 to open, Delete to remove; the saved searches are
  listed below the favorites), or the star in the pane header.

## External drives

USB sticks, USB disks and cards appear and disappear by themselves under
"Places", with no restart. Each drive shows its name and free space.

- **Safe removal:** Ctrl+Shift+E on the active pane's drive, or the button that
  appears on the drive when you hover over it. It also works from Windows'
  "Safely Remove Hardware".
- If the drive is in use (by a running operation or another program), it is not
  removed and a notice says so.
- If a drive is removed, the tabs that were on it move to the Home folder.
- Notices appear in a box at the bottom right; warnings stay until you close
  them (× or Esc), other news goes away by itself after a few seconds.

## Shortcuts and legend (F1)

Total Commander shortcuts are imported automatically. F1 opens the legend with
the sections on the left and the shortcuts of the chosen one on the right (↑↓ or
a click to change it). Type to search all sections, by command or key. From the legend, F2 edits them:
click a key to change it, × to remove it, + to add one. "Restore defaults"
undoes all changes.

**Start HugeCommander with a key.** The Store version has a fixed path that
stays valid after every update:
`%LOCALAPPDATA%\Microsoft\WindowsApps\HugeCommander.exe` (from Run or a
terminal, `HugeCommander` is enough). In PowerToys › Keyboard Manager, assign it
to a key: remap a shortcut, action "Run program", that path as the program and
"Show window" if it is already running; the key opens HugeCommander or brings
it to the front. The alias is turned off in Windows Settings › Apps › Advanced
app settings › App execution aliases.

## User commands and button bar

A **user command** starts a program with the files of the panes, as in Total
Commander. Create them in Settings › Keyboard › "User commands and button bar"
(or from the palette, Ctrl+Shift+P): Ctrl+N creates one, then name, program
(also "Browse…"), parameters and start folder (empty: the active pane's
folder). The checkboxes: **As administrator** (Windows asks for consent),
**Keep the console open** (to read what a command-line program writes),
**Ask for the parameters before running** (shows the parameters filled in,
to change or to cancel with Esc: Total Commander's `?`, which the import
keeps) and **Button on the bar**. At the bottom you see the line that would start with
the current files. Enter saves, Esc cancels.

A command starts from the palette, from a key (F1 › F2, section "User
commands", or "Assign a key…" in the dialog) or from its button; dropping
files on the button starts the command with those files instead of the
selection.

| In the parameters | Becomes |
|---|---|
| `%P` | Folder of the file under the cursor, with a trailing `\`: the active pane's, but in the flat view, a saved search or the columns the one the file is really in, and for files dropped on a button the first one's; with no file under the cursor, the pane's folder |
| `%N` | Name of the file under the cursor (`%P%N`: the full path) |
| `%O` / `%E` | The name without extension / the extension |
| `%S` | Each selected file, each a quoted parameter |
| `%L` | A text file with the selected paths, one per line, in Windows' ANSI code page as in Total Commander (a name that does not fit goes as its 8.3 short name, if there is one, else with `?` for the missing letters) |
| `%UL` / `%WL` | The same file in UTF-8 / in UTF-16 with BOM |
| `%T` | As `%P`, in the other pane |
| `%M` | Name of the file under the cursor in the other pane |
| `%%` | A `%` (for cmd variables: `%%PATH%%`) |

File names are always passed as text: a name with `&`, `%`, `!`, `;` or
quotes cannot become a command. Environment variables in the program
(`%WINDIR%\notepad.exe`) are expanded. A program written without a folder
(`build`, `git.exe`) is looked for in `PATH` first and then in the start
folder, so a file of that name in the open folder cannot stand in for the real
program, and starts by its full path: if it is a `.bat` or `.cmd` file, the
names reach cmd in the form safe for cmd. If it is not found and a name
contains `& | < > ^ % !`, the command does not start and the notice asks for
the full path. A file name starting with `-` or `/` at the start of a parameter
arrives as `.\-name`, so the program does not take it for an option.

The **buttons** sit in the sidebar, in the "Buttons" section under the
Favorites: the section's + opens the commands dialog. For the first button: +,
Ctrl+N, name and program, "Button on the bar", Enter; for an app command,
right-click "Buttons" › "Add a button…" and pick it in the palette. Settings ›
Panes › "Button bar" can put them above the panes, like Total Commander's bar,
or hide them. A button starts a user command (with the program's icon) or an
app command (with its name). Right-click a button: edit, remove from the bar,
add a button. In the commands dialog Alt+↑↓ moves the chosen button and Del
removes it.

"Import commands and buttons from Total Commander" (Settings › Keyboard) reads
the `em_` commands of `usercmd.ini` and the bar named in `wincmd.ini`: they are
added to the existing ones; buttons of commands that do not exist here are
skipped and counted.

## Claude Code

If you use [Claude Code](https://claude.com/claude-code), the pane header shows
✦ with the number of chats of the open project (the git repository, or the
folder outside git), with a dot when one was written to in the last 10 minutes.
A click, or Ctrl+Shift+J, opens the chats of every work area, from any folder:
each area (a repository, with its worktrees, or a folder outside git) is a
group, the open folder's area at the top and already open, the others closed,
most recent first. → ← or a click on its name opens and closes an area. Each
chat shows the subfolder it was started in, the git branch it worked on (when
not main or master) and the date. Typing searches every area, by branch too;
Enter resumes the chat in the terminal (`claude --resume`), the first row starts
a new chat in the folder. The chats are read from `%USERPROFILE%\.claude\projects`
without changing them. Del moves the chosen chat to the Recycle Bin, after a
confirmation: its file, the folder beside it with the same name (often the
larger part), its file history and its temporary files. To move more than one,
select them with Shift+↑↓, as with files; Ins or Ctrl+click adds or removes
one, Esc deselects them all. A chat written to in the last 5 minutes is not
moved, as it may still be open.

Ctrl+P, or the pin at the right of the row, pins a chat: it stays in the
“Pinned” group at the top of the list, whatever folder you open it from. Ctrl+E,
or the box, archives it: it goes to the “Archived” group at the bottom, closed,
and no longer counts in the ✦; a search still finds it. The same key puts it
back in its area. With several chats selected they act on all of them. This order
is HugeCommander's own: the chats' files do not change.

**Images and videos of the chat.** F3 on a chat in the list, or the icon at the
right of its row, opens a window with the images, videos and audio whose whole
path Claude wrote, or that it sent. It starts from the latest and moves to new
ones by itself while Claude works: keep it beside the terminal. N and P go
through all the files; if you are looking at an earlier one, an enlarged one or
a playing video, it stays there. An image made again under the same name is
updated. Files on network servers (`\\server\…`) are not listed. For the latest
chat of the project there is also a command in the palette (Ctrl+Shift+P).

From the terminal `HugeCommander.exe --chat <chat id>` opens it, in the window
already open if there is one.

"Clean up after deleted chats", in the command palette (Ctrl+Shift+P), looks
for the temporary files and file history of chats that are no longer there,
says how many folders they are and how much space they take and, after a
confirmation, moves them to the Recycle Bin. Those touched in the last day are
left alone.

Settings › Claude Code sets the color of the counter and changes a few of
Claude Code's own settings: how long it keeps terminal chats, the language of
its answers, updates, the commit signature and memory across sessions. Each
change first shows the line it will write to its `settings.json`; the file as
it was stays in `settings.json.bak` and Ctrl+Z puts it back. "Open
settings.json" opens the file in the editor for everything else.

## Settings, theme and language

**Ctrl+,** opens the settings (also the gear in the toolbar): ↑↓ choose,
Ctrl+↑↓ change section, ← → change the value, Space or Enter toggle. More
than three values are in a drop-down menu: Space or Enter opens it, ↑↓ choose,
Enter confirms, Esc closes it with nothing changed. Changes
apply immediately. Ctrl+Shift+L cycles the theme System, Light, Dark.

**Appearance:** choose which theme to use when Windows is light and which when
it is dark. "Edit theme…" changes live every color (interface and syntax,
with a warning when text is hard to read), the fonts, the sizes and the row
height. Your own themes can be created, duplicated, renamed, exported and
imported; "From VS Code…" imports the themes of the installed VS Code. The
"Light" and "Dark" themes are never changed: the first edit makes a copy.

The language follows Windows (Italian or English); change it in the settings, from
the next start.

## Accessibility

- **Everything from the keyboard.** Every command has a key: F1 lists them,
  Ctrl+Shift+P searches them. What the sidebar does with the mouse is also in
  **Ctrl+D**: open favorites, saved searches, saved tabs and servers (Enter),
  move a favorite (Alt+↑↓), rename a saved search (F2), remove (Del). A right
  click on the column headers moves, widens and narrows columns without
  dragging.
- **Contrast.** In the Light and Dark themes every text reads at 4.5:1 at
  least (WCAG AA); the theme editor warns when one of your themes goes below.
  The item chosen with the keys has a blue bar on its left.
- **Windows high contrast** (Settings › Accessibility › Contrast themes): when
  it is on, HugeCommander uses Windows' colors instead of its theme.
- **Windows text size** (Settings › Accessibility › Text size): makes the
  app's text bigger, from the next start.
- **Not by color alone.** In a folder comparison a sign before the name
  (◆ only on one side, ▲ newer, ▼ older, ≠ different; the status bar says
  what the selected name's sign means); in a file comparison a sign by the
  line number and the differing parts underlined; git status as letters.
- **Animations.** Animated GIFs play by themselves only if Windows'
  "Animation effects" are on; Space or a click stops and starts them.
- **Screen readers** (Narrator, NVDA, JAWS). HugeCommander describes to Windows
  what is in the window: moving with the keys you hear the chosen item. For a
  file: the name, the visible columns, whether it is selected, its git status
  and its comparison sign; for buttons the name and the key; for dialogs the
  text and the errors; in the editor, F3 and comparisons the line. Notices and
  the status bar are announced by themselves. Text inside images and PDF pages
  is not read.

## Where your data is

HugeCommander runs on your computer and sends no data. Which files it saves and
where is described in the [privacy policy](privacy.md).

## If the program closes because of an error

The error is written to `crash.log` in the `%APPDATA%\HugeCommander` folder.
The file stays on your computer: attach it yourself, if you wish, when you
report the problem.

## Most used keys

| Key | Action |
|---|---|
| F1 | Shortcut legend |
| Tab | Switch to the other pane |
| F5 / F6 | Copy / move to the other pane |
| F7 | New folder |
| F8, Delete | Recycle Bin |
| F2 | Rename |
| Ctrl+M | Multi-rename |
| Ctrl+Z | Undo last operation |
| Ctrl+Q / F3 | Preview in pane / full window |
| Ctrl+Shift+N in the preview | Opens it in its own window |
| + · − · 0 · 1 in the preview | Images: zoom in · zoom out · whole · real size |
| Space · ← → · ↑↓ · M in the preview | Audio and video: play/pause · 5 seconds · volume · mute |
| Alt+Shift+P, Alt+Enter | Details pane (file properties) |
| Alt+F7 | Search (also `dupe:` for duplicate files) |
| Ctrl+Shift+U | Disk usage |
| Shift+F2 | Compare folders |
| Ctrl+Shift+F5 | Synchronize folders |
| Ctrl+Shift+D | Compare files |
| Ctrl+Shift+M | Three-way merge |
| Ctrl+Shift+H | Checksums |
| Ctrl+Shift+E | Safely remove drive |
| Alt+1…5 | Pane layout |
| Ctrl+T / Ctrl+W | New tab / close tab |
| Ctrl+L | Go to a path |
| Alt+↓ | Recent folders |
| Alt+L | Lock the tab |
| Ctrl+Shift+F1 | Thumbnails |
| Ctrl+Shift+F3 | Column view; ← → the column before and after |
| Ctrl+B | Flat view: the files of every subfolder |
| Ctrl+1…9 / Ctrl+0 | Put on or take off a colored tag / take them all off |
| Ctrl+S in the search | Save the search |
| Alt+A | Attributes and dates |
| Ctrl+F | Connect to an SFTP/FTP server |
| Ctrl+Shift+T | Terminal in the folder |
| Ctrl+Shift+P | Command palette, user commands included |
| Key chosen in F1 | A user command |
| Ctrl+D | Favorites |
| Ctrl+, | Settings |
