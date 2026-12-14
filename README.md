<p align="center">
  <img src="icon.svg" width="96" height="96" alt="">
</p>

<h1 align="center">tasktable</h1>

<p align="center">
  Hand-built tables that save as you type.<br>
  A small, fast desktop app that works offline and keeps your data on your own computer.
</p>

<p align="center">
  <a href="https://github.com/GaborKovesdi/tasktable-releases/releases/download/v0.1.10/tasktable_0.1.10_x64-setup.exe"><b>Download for Windows</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://github.com/GaborKovesdi/tasktable-releases/releases/download/v0.1.10/tasktable_0.1.10_universal.dmg"><b>Download for macOS</b></a>
    <br>
  <sub>Version 0.1.10 · 14 December 2026 · <a href="CHANGELOG.md">What's new</a> · <a href="https://github.com/GaborKovesdi/tasktable-releases/releases">All releases</a></sub>
</p>

---

## What it is

tasktable is a table editor for the things you keep track of by hand: projects, to-dos, contacts, a reading list. You decide the columns and their types, then type straight into the grid. Every edit is saved as you make it, so there is no save button and nothing to lose.

It runs entirely on your computer. There is no account, no server and no sync: your tables live in one file in your user profile.

## Features

- **Typed columns**: text, number, single choice and coloured tags, checkbox, date, link, file attachments and checklists.
- **Saved views**: filters (all or any), hidden columns and a default sort, each opening as its own tab. Quick filters on every column header and live search (`Ctrl+F`) narrow the grid without changing it.
- **Deadlines**: overdue and due-today highlighting, one-click postponing, recurring deadlines from daily to yearly, and early reminders. The counts show in the sidebar, in a daily list of what is due, and on the taskbar icon.
- **Keyboard first**: spreadsheet-style navigation, range selection, copy and paste to and from Excel, a fill handle, and undo (`Ctrl+Z`).
- **Notes and files**: a note on every row. Attached files are copied into the app's storage, and images, PDFs and text open right inside it.
- **Organised**: folders, an archive for finished tables, tabs that are still there after a restart, and any tab in a window of its own.
- **Yours to keep**: scheduled full backups to a folder you choose (plain JSON and the original files), one-click restore, and CSV and JSON export.
- **Your look**: light, dark or system theme, five table styles (grid, notebook, striped, minimal, compact), two interface skins, and an English or Hungarian interface.

## Install

### Windows 10 and 11

1. Download **[tasktable_0.1.10_x64-setup.exe](https://github.com/GaborKovesdi/tasktable-releases/releases/download/v0.1.10/tasktable_0.1.10_x64-setup.exe)**.
2. Run it. It installs for your user account only, so it does not ask for administrator rights.
3. Windows may say **"Windows protected your PC"**, because the installer is not code-signed. Click **More info**, then **Run anyway**.

Prefer an MSI package? Use [tasktable_0.1.10_x64_en-US.msi](https://github.com/GaborKovesdi/tasktable-releases/releases/download/v0.1.10/tasktable_0.1.10_x64_en-US.msi) instead.


### macOS

1. Download **[tasktable_0.1.10_universal.dmg](https://github.com/GaborKovesdi/tasktable-releases/releases/download/v0.1.10/tasktable_0.1.10_universal.dmg)**. It is one build for both Apple Silicon and Intel Macs.
2. Open it and drag **tasktable** into **Applications**.
3. The app is not notarized by Apple, so macOS blocks the first start. Open **System Settings → Privacy & Security** and click **Open Anyway**.

macOS support is new and has been tested far less than Windows.

## Updates

tasktable looks here for a newer version when it starts and once a day. When there is one, a note appears at the bottom of the sidebar. **Settings → Updates → Update and restart** downloads it, checks its signature, installs it and restarts the app.

Nothing is installed until you click, and you can switch the check off (**Only when I ask**). It is the only network request the app makes, and it sends nothing from your data.

## Your data

Everything stays on your computer, in your user profile:

- Windows: `%APPDATA%\com.tasktable.app\`
- macOS: `~/Library/Application Support/com.tasktable.app/`

Updating does not touch it, and neither does uninstalling unless you ask: the Windows uninstaller offers to delete it, unticked by default.

## License

tasktable is free to use. Its source code is not published; this repository holds the releases only. It is provided as is, without warranty of any kind.

Built with [Tauri](https://tauri.app), [Svelte](https://svelte.dev) and [SQLite](https://sqlite.org), with icons from [Lucide](https://lucide.dev) (ISC license).
