**English** · [Español](How-Do-You-Use-es)

# How Do You Use CyberPDF?

CyberPDF opens on a Start tab with your recent files. You can keep several documents open and switch between them without leaving the window.

---

## Open a document

- Press `Ctrl+O` and choose a PDF.
- Drag a `.pdf` file from Explorer into the window.
- Pass a file path on the command line: `CyberPDF.exe document.pdf`.
- Protected files ask for a password in a themed prompt.

---

## Read and move around

1. Choose **Continuous**, **Single Page** or **Two Pages** from the toolbar. On narrow windows, tools that do not fit stay accessible from the overflow button (`»`) at the right edge of the toolbar.
2. Scroll with the wheel, `Shift+Wheel` for horizontal movement, or the middle mouse button.
3. The **Hand tool** (`Alt+H`) is active by default so you can pan by dragging; switch to the **Select text** tool (`Alt+S`) next to it whenever you want to select words, lines or paragraphs. Dragging near the top or bottom edge automatically scrolls and extends selections across consecutive pages, and `Alt+L` highlights every page in the range.
4. Toggle the side panel with `F4`, the toolbar button, or the floating edge handle on the left of the page for thumbnails, bookmarks and the document outline. Drag any thumbnail up or down to reorder pages (the tab shows an unsaved dot until you save with `Ctrl+S`, and `Esc` cancels an active drag).
5. Click the page counter in the status bar, or press `Ctrl+G`, to jump to a page.

---

## Search and annotate

- Press `Ctrl+F` to open the floating search pill. Use `Aa` for match case and `ab` for whole word, then `Enter` or `Shift+Enter` to move between matches.
- Select text and press `Alt+L` to highlight it in the current color. Click or right-click the highlight button to change that color; the choice is remembered.
- Press `Ctrl+B` to bookmark the current page. Bookmarks appear in the side panel and as ribbons on thumbnails; double-click or right-click a bookmark to rename it inline.
- Highlights and bookmarks live in `%LOCALAPPDATA%\CyberPDF\annotations.json` and stay with the document.

---

## System tray and About

- Right-click the tray icon to show or hide the window, open a PDF, jump to Settings, reopen recent files, or check Help links.
- Closing the window with `×` offers a choice to minimize to tray (`Enter`) or quit (`Space`), and can remember your preference. Change this anytime in Settings.
- Hovering the tray icon displays the current document name (`CyberPDF · file.pdf`).
- Open **More -> Help -> About...** (or click the version label inside Settings) to check GitHub for updates, copy diagnostics info, or browse sibling CyberGems apps.

---

## Search settings

- Open Settings with `Ctrl+,`; the search field in the sidebar takes focus when the dialog opens, and `Ctrl+F` returns to it from anywhere in Settings.
- Type part of a setting name, description, section or option label. Accents and case are ignored, and every word must match the same setting.
- Results are grouped by section. Use `Arrow Up` / `Arrow Down` and `Enter`, or click a result, to jump to that section and focus the real control.
- `Esc` clears a non-empty query and keeps Settings open; press `Esc` again with an empty field to close Settings.
- The clear button inside the field also restores the full view and the section that was active before searching.

---

## Finish the job

- Press `Ctrl+S` (or use **Save as...**) to save a copy of the active PDF, `Ctrl+P` to print, `Ctrl+D` for document properties and `Ctrl+T` to open another Start tab.
- Combine two or more PDFs with **Merge PDFs...** from the toolbar or the **More** menu. Click any file's range pill to choose specific pages (for example `1-3, 5`), leave it empty for all pages, and drag rows (or use the up/down arrows) to reorder them. You can also right-click PDFs in Explorer to use the grouped **Open with CyberPDF** and **Merge with CyberPDF** actions (under **Show more options** on Windows 11); merging opens a single combined document with the thumbnails side panel already open so you can inspect or reorder pages before saving with `Ctrl+S`. Closing a merged or reordered tab (or exiting the window) with unsaved changes prompts you to **Save...**, **Discard**, or **Cancel**. Document outlines (bookmarks) and local highlights stored in `annotations.json` are not carried over into the merged PDF.
- Change theme or language in Settings, or set CyberPDF as your default PDF reader. Theme and language apply immediately.
- The last page, zoom and rotation come back when you reopen the document.
- With session restore on (default), the app relaunches with the same window size and open tabs. Turn it off in Settings to always start on the Start tab.

See [Keyboard Shortcuts](Keyboard-Shortcuts) for the full list.
