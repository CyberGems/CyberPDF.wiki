**English** · [Español](FAQ-es)

# FAQ

---

## Why does Windows warn about the installer?

CyberPDF is not code-signed yet, so Windows has no reputation for the file and SmartScreen may warn on first run. The source is public and you can inspect it. See the [code signing policy](https://github.com/CyberGems/.github/blob/main/CODE_SIGNING.md) and the [installation guide](Installation-and-Setup).

---

## Where are my highlights and bookmarks stored?

In `%LOCALAPPDATA%\CyberPDF\annotations.json`, per document. They are local files. No account or cloud service is involved.

---

## Can CyberPDF be my default PDF reader?

Yes. Open Settings and enable the default reader option. The installer also offers to associate `.pdf` files.

---

## Does it keep several documents open?

Yes. Each PDF opens in a tab. Use `Ctrl+Tab` to switch, `Ctrl+W` to close a tab and `Ctrl+T` to open a new Start tab.

---

## Is there a portable build?

Yes. Download the portable ZIP from [Releases](https://github.com/CyberGems/CyberPDF/releases/latest), extract it and run `CyberPDF.exe`. Settings stay beside the executable.

---

## Why is it so small and fast?

Pages render in horizontal bands straight into the bitmap the window draws, with one serialized PDFium render thread and explicit discard of stale renders. The full reasoning and measurements are in [docs/architecture.md](https://github.com/CyberGems/CyberPDF/blob/main/docs/architecture.md).
