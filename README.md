![prisme: open source document editor with terminal](assets/banner.jpg)

# prisme

An open source document editor with a terminal: one folder, seen as rendered Markdown, drawn Mermaid diagrams and LaTeX compiled to PDF, with an editor and a terminal beside it. Read your docs, make quick fixes, and run your shell, CLI or agent right next to them. LaTeX needs nothing installed: prisme comes with its own TeX.

**Website:** [prisme.kuritzu.de](https://prisme.kuritzu.de) · **Download:** [latest release](https://github.com/kritzerenkrieg/prisme/releases/latest)

prisme was called maido up to 0.4. Its first start takes over maido's saved tabs, settings and caches.

---

## Why prisme

Most of what an agent or a CLI writes ends up as Markdown, LaTeX or a diagram. prisme is for reading that well: open a folder, watch documents update as files change on disk, and keep a terminal one keystroke away. It reads first and edits second, and it stays small.

## Features

### Reading
- **Rendered Markdown** with code highlighting, an outline, tabs and links between documents. Only the blocks that changed are redrawn, so live reload stays smooth, and what changed is flashed so you see what an agent just did.
- **Math** with KaTeX: `$…$`, `$$…$$` and `math` fences, typeset only when a document has any.
- **LaTeX with nothing to install.** `.tex` documents are compiled to PDF with your own TeX, or the TeX that comes with prisme when you have none, again on every save and while you type, and are coloured in the editor. The bundled TeX works offline from the first compile, with the common packages, BibTeX and its usual styles, and biblatex through BibTeX. Build files stay in prisme's cache, never beside your document, and a document cannot write outside its output folder (except with your own LuaLaTeX, which a document only gets once you allow it for the folder). See the [guide](GUIDE.md#latex).
- **Mermaid built in.** Diagrams in fenced blocks or `.mmd` files, with zoom, pan and export to PDF, PNG or JPG.
- **Pictures and PDFs** open as tabs too. PDFs are drawn page by page, only the pages near the view, with zoom, selectable text, page steps and autoscroll.
- **Themes and sizing.** System, light or dark; serif or sans; text size and page margins. Zoom documents, PDFs and terminals (also by touchpad pinch), and scale the whole interface from 50 to 200%.

### Working
- **More than one folder.** Add folders to a workspace; each sits under its own highlighted header in the Explorer, and quick open, search and live updates cover them all. Recent folders are one click away in *File > Open recent*.
- **An Explorer you can use.** Create, rename, cut, copy, paste and trash files from the tree; hidden and ignored files on demand.
- **A terminal beside the docs.** Real PTY sessions in your workspace folder. Paths in the output are clickable, and code blocks have a "send to terminal" button. An agent is just a program in a terminal.
- **An editor for quick fixes.** CodeMirror with a live preview beside it, scroll-synced, loaded only when you start editing. Saves never overwrite a change made on disk behind your back.
- **Find your way.** Quick open (`Ctrl+O`), a command palette (`Ctrl+Shift+P`), full-text search across the workspace, and find in the document with `3 of 12` counting and jump to a match by number.
- **Git, simply.** One panel for what changed, commit and sync (commit, pull, push) over your own `git`, and compare any file with its last commit.
- **Compare.** A diff window for files or pasted text, side by side or inline, also rendered for Markdown.
- **Follow mode.** Switch to each document as it changes on disk, to watch an agent work.
- **Print and export** to PDF: documents, diagram files and PDFs.
- **Updates.** Released builds check once a day; the AppImage, Windows and macOS builds update themselves.

### Small
- **Light on memory.** Tauri 2 and Svelte 5, with parsing, highlighting, search and terminals done in Rust. Mermaid, KaTeX, the editor and the terminal load only when used.
- **Safe by default.** Documents are sanitized, remote images ask first, and nothing outside the workspace is touched. See [`SECURITY.md`](SECURITY.md).

## Usage

```sh
prisme              # open the last folder you had open (or ~)
prisme .            # open the current folder
prisme ~/notes      # open a folder
prisme README.md    # open a file
```

### Keys

| Key | Action |
|---|---|
| `Ctrl+O` | Quick open a file |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+Shift+F` | Search in the workspace |
| `Ctrl+F` | Find in the document |
| `Ctrl+E` | Switch between viewer and editor |
| `Ctrl+S` | Save |
| `` Ctrl+` `` | Show or hide the terminal |
| `` Ctrl+Shift+` `` | New terminal |
| `Ctrl+=` `Ctrl+-` `Ctrl+0` | Font size: bigger, smaller, normal |
| `Ctrl+P` | Print, or print to PDF |
| `Ctrl+W` | Close the tab |

Every command and shortcut is in the [guide](GUIDE.md).

## Install

Download the [latest release](https://github.com/kritzerenkrieg/prisme/releases/latest), or build it yourself below.

| Platform | Package |
|---|---|
| Linux (x86-64) | `.deb` or AppImage |
| macOS (Apple silicon and Intel) | universal `.dmg` |
| Windows (x64) | installer (`-setup.exe`) |

The packages on the Releases page check for updates once a day, and the AppImage, Windows and macOS ones update themselves; a build you make yourself does not check. prisme is tested on Linux first; macOS and Windows are not tested yet.

## Build

Requires Rust, Node, pnpm and Tauri's platform libraries (on Debian and Ubuntu: `libwebkit2gtk-4.1-dev` and friends).

```sh
pnpm install
pnpm dev        # development
pnpm build      # release binary, no bundle
pnpm release    # also builds the packages
```

The first build downloads prisme's TeX and compiles the starting package cache that ships with it, which takes a few minutes.

## Learn more

- [`GUIDE.md`](GUIDE.md) lists every command and shortcut.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) explains the design, and [`ARCHITECTURE.mmd`](ARCHITECTURE.mmd) draws it. Open it in prisme.
- [`SECURITY.md`](SECURITY.md) is the threat model.

## License

[MIT](LICENSE)
