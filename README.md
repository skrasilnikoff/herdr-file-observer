# Explorer for Herdr

A [Herdr](https://herdr.dev) mod: a file browser for the folder your focused pane is in. It's fast, has a
right-click menu, and opens files in the programs they belong to.

![The right-click menu on a folder, with git colors in the tree](preview.png)

## What it does

- Shows the focused pane's folder as a tree and follows you when you switch panes, tabs or spaces. Each
  folder remembers which subfolders you had open.
- **Fast:** local folders are read in-process, in a few milliseconds per folder. Open folders reload together
  when files change, once per burst of changes.
- **Git marks:** modified files are yellow, new ones green, deleted or conflicted ones red. A folder gets a dot
  when something inside it changed.
- **Click** a file to preview it read-only, with syntax highlighting. **Double-click** opens it in its default
  program.
- **Right-click** a file or folder: Open, Open with… (Windows), Open in Zed, Reveal in Explorer/Finder, Open
  terminal here, New file, New folder, Copy path, Copy relative path, Copy name, Rename, Delete. Right-click
  empty space (or **⚙** in the header) for the same menu on the shown folder.
- Header buttons: new file, new folder, collapse all.
- Delete moves things to the Recycle Bin or Trash. In a space on another machine it deletes permanently, and
  the dialog says so.
- New file accepts `a/b.txt` and creates folder `a` too.
- Drop files from your file manager onto a folder, or the panel, to copy them there.
- Keys, once you've clicked into the tree: `↑`/`↓` (or `j`/`k`) move and preview, `→`/`Enter` open, `←`
  closes or goes to the parent, `Shift+Enter` opens in the file's program, `F2` renames, `Del` deletes,
  `Esc` closes the preview.
- Spaces on other machines work too, through `sh` there. Opening files in programs and dropping files in are
  local only.

## Install

Tell your coding agent:

```
Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/prodBirdy/herdr-explorer
```

Or by hand:

```sh
git clone https://github.com/prodBirdy/herdr-explorer
cp -R herdr-explorer/mods/explorer ~/.config/herdr-app/mods/
```

The first time Herdr sees it, it docks it on the right of your layout. To use it in place of the shipped
Files panel, clone the `main` layout (`herdr-app do layout.clone '{"name":"main","as":"my-layout"}'`) and
change the `files` block's `"mod": "files"` to `"mod": "explorer"`.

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
