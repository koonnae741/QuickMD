## QuickMD 3.0.0: Native Rust Markdown reader for Windows

![QuickMD Hero](https://raw.githubusercontent.com/koonnae741/QuickMD/main/docs/images/quickmd-hero.png)

QuickMD 3.0 replaces the previous WebView2-based architecture with a pure Rust rendering engine. It runs directly on the Win32 API without an embedded browser, Node.js, or background services.

### Changes in this release

* **Pure Rust rendering engine:** Replaced WebView2 and Wry with `tao`, `softbuffer`, `tiny-skia`, and `cosmic-text`. The application no longer requires `WebView2Loader.dll` or the Microsoft Edge runtime.
* **Large document layout:** Introduced a two-tier layout engine that measures the initial viewport on load and hydrates offscreen blocks dynamically. Includes row culling for tables and item culling for lists, allowing smooth scrolling on documents with over 300,000 lines.
* **Offline math and diagrams:** Added a native Knuth TeX box shaper for mathematical formulas and a Sugiyama layout engine for Mermaid diagrams. Clicking a diagram opens an interactive pan and zoom viewer.
* **Thai text handling:** Integrated ICU dictionary word segmentation with vertical clearance for vowels and tone marks to prevent character clipping.
* **Local security bounds:** Enforces a 32MB limit on document and image loading, restricts diagram graph sizes, and blocks UNC path lookups to prevent NTLM credential leaks.
* **Windows installer:** Built a 64-bit MSI package that registers file associations for `.md`, `.markdown`, `.mdown`, and `.mkd` files along with an Explorer context menu entry.
* **Default `.md` UI & hardened launch security:** Added an auto-hiding "Set as Default .md" button (Welcome screen and About modal) backed by Windows `UserChoiceLatest` detection, tightened percent-encoded UNC/device path rejection (including double-encoded UNC and drive-relative paths), removed `.svg` from shell launch allowlists, and enforced System32 path resolution for external commands.
* **Character-level text selection & native right-click menu:** Implemented pixel-exact character selection (single-block drag, double-click word, triple-click block, I-beam cursor, Callout/Table/Code/Thai ZWSP-clean copy) and a theme-aware right-click context menu (`Copy`, `Copy Link Address`, `Copy Code Block`, `Select All`, `Copy Raw Markdown`).
* **Crash, DoS & parser hardening:** Fixed non-ASCII Shields.io badge UTF-8 panic, bounded nested HTML `<a>` recursion and `PixmapCache`/Math/Mermaid limits, cached Lightbox Mermaid renders and ICU Thai word segmentation, fixed HTML `<th>`/`<br>`/attribute parsing, synced Ctrl+F highlights across `InlineCode`/`CodeBlock`/`Callout`, fixed About modal default-app button hitbox, and upgraded the MSI installer (`AllowSameVersionUpgrades`, `OpenWithProgids`, `Applications\QuickMD.exe`).
* **Support QuickMD button:** Added a subtle Quiet Luxury `Support QuickMD` button (Welcome screen and About modal) and GitHub `.github/FUNDING.yml` sponsorship link while preserving 100% air-gapped zero-telemetry behavior.

### Verification and checksums

* **Installer:** `QuickMD-3.0.0-windows-x64.msi`
* **File size:** 4,759,552 bytes (4.54 MB)
* **SHA-256:** `467A9A9A8D04DB24A52CA38B55AC5BF02948D2DD34F0612EAA471118580F54AA`

* **Standalone binary:** `QuickMD3.exe`
* **File size:** 7,600,128 bytes (7.25 MB)
* **SHA-256:** `340FCDE3E5D27758E3CE39CED996CDC73AC892E768D5D0DF98AEDAE11C53BC0B`
* **Target:** `x86_64-pc-windows-msvc`
