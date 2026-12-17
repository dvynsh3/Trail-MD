# Changelog
## v0.1.0 (2026-11-29)
First version: live-preview markdown editor, one or two windows, recent files, toolbar, templates, in-browser backups, export to .md and PDF.

## v0.5.6 (2026-12-16)
Line numbers sit on the baseline of the first row of each line (headings included, wrapped lines use their first row), very long words now start on the first row of a list item and wrap there instead of leaving it blank (list markers float in the left padding).

## v0.5.5 (2026-12-15)
Numbered lists no longer slide off the left edge (hanging indent fixed), list markers and alignment stay in preview on the cursor line (Backspace at the start of the content turns the line into plain text), heading fold arrows only show on hover and hide the line number under them, line numbers use the editor's own gutter again so they line up with every line while the text column stays put, scroll position restore is exact and no longer drifts when windows rebuild, links open on click (new tab or note) and no longer blank the windows, Delete all files moved to the bottom of the section menu.

## v0.5.4 (2026-12-07)
Line numbers sit in the margin and no longer change the text width (smaller digits), checkboxes tick with one click, wrapped list lines align under the text with nesting and solid / hollow / square bullets, scrollbars fade out when idle, scrolling past the last line, Enter in a numbered or lettered list renumbers the rest (and respects the starting number), scroll position is kept per line when windows are rebuilt, bold-italic (***text***) renders, links open in a new tab on click and Ctrl+click edits them.

## v0.5.3 (2026-12-06)
Sharper high-resolution logo, circular favicon, only two bundled notes (Walkthrough and Sample, added to the Sample section for existing users), "Remove section" in the section menu, numbered strip buttons back to rounded squares.

## v0.5.2 (2026-12-05)
First launch shows an empty start screen with a larger logo and a new-file link, bin previews are greyed with a trash icon and an icon restore button, red delete items in menus, focused-file outline back, circled numbers in the collapsed sidebar, double-click a dimmed note link to create that note, icon-only Window/Inline toggle, Esc leaves the backups page, the one-file backup view can be downloaded and edited, no more flicker on the redo button when opening search.

## v0.5.1 (2026-12-04)
Installable offline app (manifest, service worker, icons). Backups are now per window, bin files can be previewed read-only, back and forward arrows in window banners, typing name.md becomes a link (Ctrl+Z undoes it), logo shown when no window is open, real font names with Calibri added, split buttons highlight as one, right-click menu reordered and padded, Ctrl+/ toggles the shortcuts popup, favicon with a dark outline, hamburger icon fixed, saving is debounced and selection changes no longer rebuild the whole preview.

## v0.5.0 (2026-12-02)
Files sidebar with sections, Bin (7 days), drag to reorder, custom sort, resize and collapse strip, rename and context menus; same file in both windows with live mirroring; backups open beside a single window without changing it when another file opens; font picker; split buttons (right-click for options) with shortcuts in hover text; table size grid and column alignment; toggling bold/italic/code; wrap selection by typing a symbol; paste a link over selected text; links to other notes with [text](note.md); wiki links removed; favicon; unified window focus.

## v0.4.5 (2026-12-01)
Backups open beside the note inside the same window when only one window is open, backup cards render as a scaled-down live preview, Edit makes a card editable like the main editor and clicking outside ends editing, Enter in the file name moves to the top of the note, line numbers re-measure after layout changes, smaller callout toolbar icon.

## v0.4.4 (2026-12-01)
Fixed the blank bar at the bottom of the page (Mermaid rendered its working area inside the page, now offscreen and cached), Ctrl+P exports PDF, Ctrl+Enter adds a table column, shortcuts popup (status bar link or Ctrl+/), undo and redo buttons disable when there is nothing to undo or redo.

## v0.4.3 (2026-11-30)
Arrow keys into a table from its left and right edges, scroll and cursor kept when toggling line numbers or view, Tab and Shift+Tab renumber list items, list type changes apply to one nesting level, search X sits where the search icon was, PDF with 25.4mm margins printed from a hidden frame so the page behind the print dialog is untouched.

## v0.4.2 (2026-11-30)
The editor library is now inside index.html, so a missing cm.js can no longer leave a blank page.

## v0.4.1 (2026-11-30)
Cursor visible inside tables, clicking between cells keeps focus, arrow keys enter and leave tables, tables centred, default table has Column1-3, line numbers stay aligned around tables, list type change handles nesting and numbering, search count inside the box, banner buttons centred, Backups submenu in the right-click menu, PDF with real page margins matching the preview.

## v0.4.0 (2026-11-29)
Editable tables in preview, callout button and type menu, Word-style fold arrows, consistent icons, right-aligned dropdown cards with labels, formatted PDF export, .docx export, tabs insert real tabs (4 wide), dropped files no longer paste into the note, outline follows the focused window, translucent cursor line so selections show, seeded sample notes.

## v0.3.1 (2026-11-29)
Works when opened straight from a folder in Firefox (cm.js is now a plain script). Below 900px wide the file sidebar becomes a menu button and only the active window shows.

## v0.3.0 (2026-11-29)
Search in file, heading folding, outline panel, daily backups, backups restored on import, icon buttons and One file view in backups, narrower single-window text, PDF export renders the whole note, clickable task boxes, plain links.

## v0.2.0 (2026-11-29)
Editor bundled offline (cm.js), Mermaid and maths blocks, footnotes, coloured callouts. Dark by default, split heading and list buttons with icon menus, right-click and menu button, table and link preview, wiki links, tags, highlights, callouts, status bar, new Import and Export cards, backup Download and Edit buttons, list continuation and indent with Tab.
