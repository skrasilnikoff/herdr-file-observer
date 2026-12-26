# Explorer

A file browser panel for the focused pane's folder. It lists folders in milliseconds and shows git status
colors. Click a file to preview it, double-click to open it in its default program, and right-click for a
menu: open with, reveal in Explorer/Finder, terminal here, new file/folder, copy path, rename, delete.

![Explorer](preview.png)

## What you see

**The panel**: one column on `background` with a 1px `border` and radius 10. Base type is 13px, `foreground`.
Top to bottom:

- **Header**, 36px, 12px left and 6px right padding, 4px gaps, a 1px `border` line under it: `Files`
  semibold, then the shown folder's last name in 12px `dim` (truncating), then four 14px icon buttons
  (4px padding, radius 5, `hover` background, icons in `muted`): `plus` (new file), `folder-plus` (new
  folder), `minus` (collapse all), `settings` (the folder menu). The icons are the shipped
  `mods/workspace-chrome/*.svg`.
- **Tree**, scrolling, 4px padding. Rows are 24px, radius 5, with 8px + 14px per depth level on the left,
  8px on the right and 6px gaps. A row is `hover` under the pointer and `selected` when selected. It holds:
  a 12px chevron (`dim`, right or down) for folders or a 12px spacer, then a 14px folder icon (`accent`) or
  file icon (`muted`), then the name (truncating). On the right are `…` (11px `dim`) while a folder loads,
  then the git mark in 11px. Files show `M`, `A`, `D` or `U`; folders show `•`. The name and mark are
  colored `ansi3` for modified, `ansi2` for added or untracked, and `ansi1` for deleted or conflicted. A
  folder takes the most urgent mark inside it (U > D > M > A). Folders are listed first, then names in
  natural, case-insensitive order.
- Messages in place of rows (12px `dim`, 8px padding): `Loading files…`, `Empty folder`, `No folder`, or the
  listing error. With more than 1000 entries in a folder or 5000 in all: `Showing up to 1000 entries per
  folder and 5000 in all` (11px).
- **Preview** (once a file is clicked), taking the lower half of the panel. First a 28px bar with a `border`
  line above and below, 12px padding and 12px type: the relative path in `muted` (truncating), `Open ↗`
  (local spaces) and `✕`, both `dim` and `foreground` on hover. Under the bar, a read-only `Editor` at
  12px in the terminal font with syntax colors from `ansi1`–`ansi6`, `dim` and `muted`. Files over
  400,000 characters are cut off with `… (file truncated)`. A binary or unreadable file shows a `dim` line
  saying double-click opens it.

**The menu**: a popup at the pointer, 250px wide, on `popover` with 5px padding and 12.8px type. Each item is
30px, radius 7, 8px padding and 9px gaps: a 14px `muted` icon from `workspace-chrome`, the label, and a hint
in 11px `dim` on the right (`Double-click`, `F2`, `Del`). Groups are separated by a 1px `border` line with
4px above and below. The keyboard item is `selected`; the hovered one is `hover`. The popup's height is
10 + 30 per item + 9 per separator.

- A file: Open · Open with… (Windows only) · Open in Zed │ Reveal in Explorer (Finder on macOS, "file
  manager" on Linux) · Open terminal here │ New file… · New folder… (in its folder) │ Copy path · Copy
  relative path · Copy name │ Rename… · Delete.
- A folder: Open in Explorer · Open in Zed · Open terminal here │ New file… · New folder… (inside it) │
  copies │ Rename… · Delete.
- Empty space or `settings`: the shown folder's menu without Rename and Delete.
- In a space on another machine, Open, Open with, Reveal and Zed are left out, and Delete reads
  `Delete permanently`.

**The dialog**: centered, 440×200 (440×170 for delete), on `popover` with 18px padding and 10px gaps. It shows
a title (`Rename`, `New file`, `New folder`, `Delete`) in 15px semibold with `Esc` in 11px `dim` on the
right. Under it, a 12px `muted` line: `In <folder>` (plus `· a/b.txt creates folder a too` for new ones), or
`Move to the Recycle Bin: <path>?` (`… and everything in it` for folders). Then a 36px input (radius 9,
`accent` border, `background`). Rename preselects the name up to its extension. An error shows in 12px
`blocked`. At the bottom right, 32px buttons, radius 8: `Cancel` (`raised`, `input` border) and the action
(`solid`, or `blocked` for Delete; dimmed to 0.6 while it runs).

## How it behaves

- It shows the focused pane's `cwd` (`panes()`), else `focused().cwd`, else the active space's folder. On a
  space with a `machine`, everything runs there. When that location changes, it keeps the old one's open
  folders, selection and previewed file in memory and restores them when you come back. Open folders are also
  written to `localStorage` key `explorer.open` (capped at 200 folders per root and 40 roots) and restored
  after a Herdr restart.
- Local listing uses `fs/promises` `readdir(path, { withFileTypes: true })`. If that throws (outside the
  home folder, for example), it falls back to PowerShell `Get-ChildItem` on Windows or an `sh` glob loop
  elsewhere. Remote spaces always use the `sh` loop, or PowerShell when the machine has no `sh`. Listings skip
  `.git`, macOS Finder junk (`.DS_Store`, `.AppleDouble`, `.LSOverride`, `.Spotlight-V100`, `.Trashes`,
  `.fseventsd`, `.TemporaryItems`, `.VolumeIcon.icns`, `.apdisk`, `.localized`) and AppleDouble `._*` names.
  Other dotted names stay visible.
- A refresh lists the root and every open folder in parallel and renders, then runs git: `rev-parse
  --show-toplevel`, then `--no-optional-locks -c core.fsmonitor=false status --porcelain=v1 -z --no-renames
  --untracked-files=all`. Git paths are matched to the shown folder by prefix, ignoring case and slash
  direction on Windows.
- Refreshes happen on a 10 s timer, on `watchFolder(root)` (local only, at most one reload per 250 ms), and
  when another copy sets the shared key `explorer.changed`. A refresh asked for during another reruns once
  that one finishes.
- Click: a folder opens or closes; a file is selected and previewed. A double-click (`click_count >= 2`)
  opens the file in its program. A right press selects the row and opens the menu (it stops propagation so
  the background menu doesn't open too).
- Keys on the focused tree: `down`/`j`, `up`/`k` move and preview files; `right`/`l`/`enter` open a folder
  or preview a file; `left`/`h` close an open folder or select its parent; `shift-enter` opens externally;
  `f2` renames; `delete` deletes; `escape` closes the preview. `mod.json` has `"focusable": true`, so
  `pane.go` can reach it.
- The menu and dialog are copies of this same mod opened with `openOverlay`, with `props().mode` set to
  `"menu"` (`kind: "popup"`) or `"ask"` (`kind: "dialog"`). They do the work themselves. After a change the
  dialog sets `explorer.changed` to `{t, select}`; the tree reloads, opens the folders leading to `select`
  and selects it. Failures show a `notify` error toast (menu) or the line in the dialog.
- Actions on Windows: open = `explorer <path>`; reveal = `explorer /select,<path>` (a folder:
  `explorer <path>`); Open with = `rundll32 shell32.dll,OpenAs_RunDLL <path>`; Zed = `zed <path>`. Rename,
  create, delete and copy run `powershell -NoProfile -NonInteractive -Command` with a script block and
  single-quoted arguments (curly quotes doubled too). Create uses `[IO.Directory]::CreateDirectory` and
  `[IO.File]::Create` and refuses existing paths. Delete uses `Microsoft.VisualBasic.FileIO.FileSystem` with
  `SendToRecycleBin`. Copy is `Copy-Item -LiteralPath … -Recurse`.
- macOS/Linux: `open` / `xdg-open`, `open -R`; delete through Finder (`osascript`) or `gio trash`, else
  `rm -rf`; rename, create and copy with `mv`, `mkdir -p`/`: >` and `cp -R` in `sh`.
- Terminal here runs `terminal.open {folder, place: "right"}`. Copy items use `cx.write_to_clipboard`.
- Dropping files (`on_drop`) on a folder row or the tree copies them in (local only).
- Each row with an absolute path is a `drag_paths` source. Dropping it on a terminal pastes the quoted path
  and does not press Enter. Remote rows pass `{ on }` so the path stays on that machine.

## Built from

- `mods/explorer/`: `main.js` (the default export picks Tree, Menu or Ask by `props().mode`), `fsops.js`
  (listing, path joining, file actions, the `explorer.changed` signal), `menu.js` (items and the popup),
  `ask.js` (the dialog), and four icons: `chevron-down`, `chevron-right`, `file`, `folder`.
- `mod.json`: `{ "place": "none", "size": 340, "focusable": true }`.
- `herdr`: `spaces`, `panes`, `focused`, `exec`, `readTextFile`, `watchFolder`, `theme`, `settings`,
  `window`, `props`, `shared`, `setShared`, `openOverlay`, `closeOverlay`, `notify`, `run`, `checking`.
  `localStorage` key `explorer.open` holds expanded folders across restarts.
- `gpui-base`: `Editor`, `EditorState`, `InputState`, `Input`.

## Watch out

- Spawning PowerShell per folder costs about 500 ms on Windows. Only use it as the fallback.
- Don't `closeOverlay` before a menu action runs: the popup copy goes away and its work can be cut short.
  Run the action, then close.
- `explorer.exe` exits with code 1 even when it worked, so ignore its exit code.
- Pass Windows paths with backslashes to `explorer` and `rundll32`.
- The editor only has syntect's default grammars, so `main.js` maps ts/tsx/toml/ps1/… to the closest one.
- Git's toplevel uses forward slashes while a pane's `cwd` uses backslashes, and the drive letter's case can
  differ. Normalize both, or the marks never match.
- Rows aren't virtualized, so the 1000/5000 entry caps keep big trees responsive.

## Done when

- `herdr-app check mods/explorer` passes.
- On a git repo, the tree appears right away, then modified files turn `ansi3` and their folders get a dot.
- Double-clicking a `.pdf` or `.xlsx` opens it in its program; right-click → Reveal opens Explorer/Finder on
  it.
- Right-click → Rename… with `a.txt` selects `a`; typing `b` and Enter renames the file, and the tree selects
  `b.txt`.
- New file `x/y.txt` in an empty folder creates both and opens `x` with `y.txt` selected.
- Delete puts the file in the Recycle Bin/Trash.
- Switching to another pane's folder and back restores the open folders and the preview.
- After `app.restart`, the same folder still has those subfolders open.
- `.DS_Store` and `._*` names are absent from the tree; `.cursor` and `.gitignore` are still listed.
- Dragging a row onto a terminal pastes its quoted path and does not send Enter.
