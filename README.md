# Herdr File Observer

A [Herdr](https://herdr.dev) file browser for the folder your focused pane is in. It's fast, has a
right-click menu, and opens files in the programs they belong to.

This is a fork of [prodBirdy/herdr-explorer](https://github.com/prodBirdy/herdr-explorer). Upstream's tree,
git coloring of files **and parent folders**, preview, and right-click menu are unchanged. The additions
below are what this fork adds. The Herdr mod folder is still `explorer`.

![The right-click menu on a folder, with git colors in the tree](preview.png)

## What's different from upstream

| | Upstream | This fork |
|---|---|---|
| Drag a row into a terminal | no | yes — pastes the quoted absolute path, does not press Enter |
| Expanded folders after Herdr restart | forgotten | restored from `localStorage` (`explorer.open`) |
| macOS junk (`.DS_Store`, `._*`, Finder dirs) | listed | hidden; other dotfiles stay visible |
| `mod.json` `place` | `"right"` (auto-docks a second column) | `"none"` (you put it in a layout) |

## What it does

- Shows the focused pane's folder as a tree and follows you when you switch panes, tabs or spaces. Each
  folder remembers which subfolders you had open, including after Herdr restarts.
- **Fast:** local folders are read in-process, in a few milliseconds per folder. Open folders reload together
  when files change, once per burst of changes.
- **Git marks:** modified files are yellow, new ones green, deleted or conflicted ones red. A folder gets a
  dot when something inside it changed.
- **Hides** `.git`, macOS Finder junk (`.DS_Store`, AppleDouble `._*`, `.Trashes`, …). Names like `.cursor`,
  `.tasks`, and `.gitignore` stay in the tree.
- **Click** a file to preview it read-only, with syntax highlighting. **Double-click** opens it in its
  default program.
- **Right-click** a file or folder: Open, Open with… (Windows), Open in Zed, Reveal in Explorer/Finder, Open
  terminal here, New file, New folder, Copy path, Copy relative path, Copy name, Rename, Delete. Right-click
  empty space (or **⚙** in the header) for the same menu on the shown folder.
- Header buttons: new file, new folder, collapse all.
- Delete moves things to the Recycle Bin or Trash. In a space on another machine it deletes permanently, and
  the dialog says so.
- New file accepts `a/b.txt` and creates folder `a` too.
- Drop files from your file manager onto a folder, or the panel, to copy them there.
- **Drag a row into an agent terminal** to paste its quoted absolute path. Enter is not pressed.
- Keys, once you've clicked into the tree: `↑`/`↓` (or `j`/`k`) move and preview, `→`/`Enter` open, `←`
  closes or goes to the parent, `Shift+Enter` opens in the file's program, `F2` renames, `Del` deletes,
  `Esc` closes the preview.
- Spaces on other machines work too, through `sh` there. Opening files in programs and dropping files in are
  local only.

## Install

Tell your coding agent:

```
Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/skrasilnikoff/herdr-file-observer
```

Or by hand:

```sh
git clone https://github.com/skrasilnikoff/herdr-file-observer
cp -R herdr-file-observer/mods/explorer ~/.config/herdr-app/mods/
```

This fork sets `"place": "none"`, so Herdr does not dock a second column. Put it in a layout yourself
(for example replace the shipped Files panel: clone `main`, then set that block's `"mod"` to `"explorer"`).

Upstream: [prodBirdy/herdr-explorer](https://github.com/prodBirdy/herdr-explorer).

## What it touches

- **Programs:** `git` (status, read-only, with no locks); `explorer`, `rundll32` (Open with…) and
  `powershell` (rename, create, delete, copy) on Windows; `open`/`xdg-open`, `osascript` or `gio` (Trash)
  and `sh` elsewhere; `zed` if you pick Open in Zed.
- **Files:** reads the folders and files you browse. Changes them only when you rename, create, delete or
  drop something.
- **Network:** none.

## Develop

```sh
herdr-app check mods/explorer
```

[`RECIPE.md`](RECIPE.md) is the full brief for rebuilding the mod from an empty folder.

## License

[MIT](LICENSE). Started from Herdr's shipped `files` mod.
