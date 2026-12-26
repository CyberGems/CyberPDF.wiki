**English** · [Español](FAQ-es)

# FAQ

---

## Why does Windows warn about the installer?

CyberPDF is not code-signed yet, so Windows has no reputation for the file and SmartScreen may warn on first run. The source is public and you can inspect it. See the [code signing policy](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md) and the [installation guide](Installation-and-Setup).

---

## Where are my highlights and bookmarks stored?

In `%LOCALAPPDATA%\CyberPDF\annotations.json`, per document. They are local files. No account or cloud service is involved.

---

## Does CyberPDF connect to the internet?

Once, if the automatic update check is on: three seconds after startup it asks GitHub for the latest release. The request carries no document content and no identifier of yours, only the app version in its User-Agent. Turn it off in Settings and nothing is requested at startup. Everything else — reading, rendering, highlights, bookmarks — happens on your machine. The [privacy policy](https://github.com/CyberGems/CyberPDF/blob/main/PRIVACY.md) lists every file the app writes and the one request it can make.

---

## Can CyberPDF be my default PDF reader?

Yes. Open Settings and click **Set CyberPDF as default PDF reader**; if Windows currently locks `.pdf` to another app, Windows Default Apps opens so you can confirm in one click. The installer also keeps `.pdf` association checked by default.

---

## How do I check for updates or inspect diagnostics?

Open **More -> Help -> About...** (or click the CyberPDF logo on the left of the title bar, or **Check for Update...** in the tray menu). The About dialog checks GitHub Releases, lets you copy system diagnostics in one click, and links to the rest of the CyberGems suite.

---

## Does closing the window minimize to tray or quit?

The first time you close the window, CyberPDF asks whether to minimize to the system tray or quit completely, and lets you remember that choice. Right-click the tray icon and choose **Exit** at any time to close completely, or change the default under **Settings -> When closing the window**.

---

## Does it keep several documents open?

Yes. Each PDF opens in a tab. Use `Ctrl+Tab` to switch, `Ctrl+W` to close a tab and `Ctrl+T` to open a new Start tab.

---

## Is there a portable build?

Yes. Download the portable ZIP from [Releases](https://github.com/CyberGems/CyberPDF/releases/latest), extract it and run `CyberPDF.exe`. Settings stay beside the executable.

---

## Why is it so small and fast?

Pages render in horizontal bands straight into the bitmap the window draws, with one serialized PDFium render thread and explicit discard of stale renders. The full reasoning and measurements are in [docs/architecture.md](https://github.com/CyberGems/CyberPDF/blob/main/docs/architecture.md).

---

## Does merging PDFs keep bookmarks or highlights?

No. Merging uses PDFium's `FPDF_ImportPages`, which preserves vector content, fonts, images, page sizes and rotations accurately without extra dependencies, but does not merge document outlines (bookmarks) or local highlights stored in `%LOCALAPPDATA%\CyberPDF\annotations.json`.
