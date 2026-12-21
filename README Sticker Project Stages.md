# README Sticker: Project Stages

A Stickies-style desktop note app where every sticker is backed by a live `.md` file. Built with Tauri for Windows, macOS and Linux.

The work is split into 8 stages. Each ends with something you can run and test, so you are never building blind for long.

## Stage 0: Planning and setup

**Goal:** a working empty project on all three OSes.

- Finalize name, license and repo structure
- Install Rust, Node and the Tauri CLI
- Create the Tauri project (frontend: Vite plus plain TypeScript or React)
- Set up Git, linting and formatting
- Decide storage: plain `.md` files in a chosen folder, plus a small `config.json` for window state

**Done when:** `npm run tauri dev` opens a blank window on your machine.

## Stage 1: Single sticker window

**Goal:** one sticker that looks and behaves like a Stickies note.

- Frameless window with a custom title bar (drag to move, resize from edges)
- Float-on-top toggle
- Window shade (double-click the title bar to collapse and expand)
- Six colors and an opacity/translucency option

**Done when:** you have one good-looking note you can move, resize, color, shade and pin.

## Stage 2: Markdown core

**Goal:** the note actually works as a README.

- Open a `.md` file via picker or drag-and-drop
- Markdown rendering with GitHub-style CSS and code highlighting
- Edit/preview toggle with a simple editor
- Clickable checkboxes that write back to the file
- Auto-save (no save button)
- File watcher for live reload when another editor changes the file

**Done when:** you can open a real `README.md`, tick a checkbox, and see the change in the file.

## Stage 3: Multi-sticker manager

**Goal:** many stickers, each independent.

- Create (+) and close stickers
- Each sticker keeps its own file, color, size, position and shade state
- Save and restore all stickers on app restart
- Closing a sticker never deletes its file

**Done when:** you can open 3 stickers, quit, relaunch, and everything returns exactly as it was.

## Stage 4: System integration (MVP complete)

**Goal:** it feels like a real desktop app.

- Tray/menu bar icon: show all, hide all, new sticker, quit
- Find in note (Cmd/Ctrl+F)
- Keyboard shortcuts (new, close, toggle edit, toggle float)
- Single-instance handling

**Done when:** the app runs quietly from the tray and handles everyday use. This is the MVP.

## Stage 5: Packaging and release (still part of MVP)

**Goal:** other people can install it.

- Build installers: `.msi`/`.exe`, `.dmg`, `.AppImage`/`.deb`
- GitHub Actions workflow building all three OSes on each tag
- Test on a real machine for each OS (Linux transparency and Wayland quirks, macOS signing and notarization, Windows SmartScreen)
- Write the project's own README with screenshots

**Done when:** v0.1.0 is published on GitHub Releases with three downloadable installers.

## Stage 6: Version 2, convenience features

- Quick capture hotkey (selected text becomes a new sticker)
- Global show/hide hotkey
- Auto-start on login
- "Open with Sticker" file association for `.md`
- CLI: `sticker README.md` and `sticker .`
- Import/export, drag-and-drop images, spell check, font controls
- Table of contents for long READMEs

## Stage 7: Version 3, developer power features

- Git-aware stickers (pin to a repo, show the branch)
- Remote READMEs from GitHub URLs
- Custom themes and colors, config file
- Auto-update
- Click-through mode
- Optional sync across devices

## Suggested timeline (part-time, solo)

| Stage | Rough effort |
| --- | --- |
| 0: Setup | 1-2 days |
| 1: Sticker window | 3-5 days |
| 2: Markdown core | 5-7 days |
| 3: Multi-sticker | 4-5 days |
| 4: System integration | 3-4 days |
| 5: Packaging | 3-5 days |
| **MVP total** | **about 4-5 weeks** |
| 6 and 7 | 3-4 weeks each |

## Biggest risks to watch

- **Linux transparency and always-on-top** behave differently across desktop environments (Wayland especially), so test early in Stage 1.
- **macOS code signing** can slow down release, so plan for it in Stage 5.
- **Checkbox write-back** while a file watcher is running can cause loops, so ignore the app's own writes in Stage 2.
