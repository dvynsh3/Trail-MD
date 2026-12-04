# Trail MD

> A markdown notes app for people who take notes in meetings: the line you are typing shows its syntax, everything else looks like a finished page.

[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/licence-GPL--3.0--or--later-blue)](LICENSE)

**Try it:** https://dvynsh3.github.io/Trail-MD  ·  **Status:** early version  ·  **Platform:** browser (desktop-first)

## What it does
- **Write:** headings, bold, italic, strike, quotes, lists and tasks show as formatted text; the line with your cursor shows the raw markdown.
- **Search:** Ctrl+F finds in the open note with every match highlighted; Enter and Shift+Enter move between matches.
- **Fold and outline:** fold any heading, fold all from the right-click menu, and jump around from the Outline panel in the sidebar.
- **Files:** sections, a Bin that keeps deleted notes for a week, drag to reorder, rename in place, and a collapsible strip.
- **Links between notes:** `[text](note.md)` opens that note; links to notes that do not exist are dimmed.
- **Bin preview:** deleted notes can be previewed read-only until you restore them.
- **Per-window history:** arrows in each window banner go back and forward through the files you opened there.
- **Auto links:** typing `name.md` and a space turns it into `[name](name.md)`; Ctrl+Z undoes it.
- **Two windows:** open a second note next to the first; new files open in the window you last clicked.
- **Keep your notes:** notes are saved in your browser as you type, and listed under Recent.
- **Backups:** a copy is taken every 4 minutes if something changed (up to 15, covering the last hour), then one per day for 20 days. Exporting with backups puts them under a `# Backup` heading at the bottom; importing that file restores them.
- **Templates:** meeting notes, to-do and roadmap.
- **Tables:** click a cell and type; Tab moves between cells and adds rows, right-click for row and column options.
- **Callouts and more:** all 13 Obsidian callout types, footnotes, tags, wiki links, highlights, Mermaid diagrams and maths.
- **Move out:** export as .md (Ctrl+E), PDF (formatted page with margins, through the print dialog) or Word (.docx); import by browsing, pasting or dropping a file anywhere.
- **Small screens:** below 900px the file list becomes a menu and only the active window shows.
- **Look:** light and dark, with the logo switching to match.

## Quick start
1. Open the live site.
2. Click **+ New**, or drop a .md file onto the page.
3. Expected result: your note opens and saves as you type.

## Known limits
- Notes live in this browser only. Cloud sign-in (Google Drive, OneDrive, Mega) is under development.
- Mermaid diagrams and maths load from a CDN, so they need an internet connection. Everything else works offline.
- Foldable callouts, inline maths and cloud sign-in are not built yet.

## Privacy and data
Everything stays in your browser (`localStorage`). No analytics, and nothing is sent to the author.

## Licence
[GNU GPL v3.0 or later](LICENSE). Copyright (C) 2026 dvynsh3.

## Install as an app (PWA)
Trail MD is a progressive web app: it works offline after the first visit and can be installed from Chrome, Edge or on Android (Install in the address bar or menu). On desktop Firefox it still caches itself for offline use, but Firefox cannot install web apps. Installed copies can also be set as the handler for `.md` files. Files: `manifest.webmanifest`, `sw.js` and `icons/`. When you publish a new version, bump `CACHE` in `sw.js` so people get it.

## Developing
The CodeMirror 6 bundle (state, view, commands) is built into `index.html`, so the app is one file plus `docx.js` (only needed for Word export). To rebuild it: `npm i @codemirror/state@6.4.1 @codemirror/view@6.26.3 @codemirror/commands@6.5.0 esbuild`, bundle with esbuild as an IIFE that sets `window.CM`, and paste the result into the first script tag.

## Sample notes
`samples/` holds the notes that ship with the app (Welcome, an Obsidian syntax test and a feature tour). They are also built into `index.html` and will be removed in the first major version.
`docx.js` is the offline build of the docx library used for Word export.
