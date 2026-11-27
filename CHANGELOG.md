# Changelog

All notable changes to **QuickMD** are documented in this file.

## [3.0.0] — Maintenance, Security & Selection Overhaul (2026-11-27)

### Added
- **Character-level native text selection:** Replaced block-only selection with exact glyph-coordinate hit-testing (`SelectableLine`) across paragraphs, headings, blockquotes, callouts, code blocks, lists, checklists, and tables.
  - Supports partial word/sentence dragging inside a single block, double-click word selection, triple-click block selection, I-beam (`CursorIcon::Text`) hover feedback, and drag-over-link disambiguation (click opens link, drag >= 5px selects text).
  - Cleanly strips Thai `\u{200B}` (ZWSP) word-break hints on copy and preserves `\t`/`\n` table/list/code structure plus full `Callout` title & body extraction.
- **Native right-click context menu:** Added theme-aware floating context menu (`Copy`, `Copy Link Address`, `Copy Code Block`, `Select All`, `Copy Raw Markdown`) that preserves active text selection on right-click and closes automatically on outside click, `Esc`, scroll, or resize.
- **Native Support QuickMD button & GitHub Sponsoring:** Added Quiet Luxury `Support QuickMD` pill with vector heart icon to the Welcome screen and About modal (opens Stripe checkout strictly on explicit click, zero background network calls), plus `.github/FUNDING.yml` and README support sections.
- **Regression test coverage:** Added `test_audit_hardening_selection_and_context_menu` verifying UTF-8 badge safety, nested HTML recursion bounds, HTML `<th>`/`<br>` conversion, double-encoded UNC/drive-relative path blocking, Mermaid edge-explosion rejection, character-level selection, context menu hitboxes, and About modal `SetDefaultMdBtn`.

### Security
- **Badge color UTF-8 panic fix:** Guarded `parse_badge_color` hex slicing with `hex.is_ascii()` so 6-byte non-ASCII Shields.io color strings never trigger a process-aborting UTF-8 boundary panic.
- **HTML recursion bound:** Added `MAX_HTML_CELL_DEPTH = 16` in `format_html_cell_to_markdown` to prevent stack overflow on deeply nested `<a>` tags inside HTML tables.
- **Memory & CPU DoS caps:**
  - Converted `PixmapCache` to bounded FIFO eviction (entry count & byte budget) and capped `badge_cache` at 256 entries.
  - Lowered `native_math` `MAX_DIMENSION` from `16_384` (~1.07 GB) to `4_096` (64 MB max RGBA).
  - Added parser limits (`512` nodes / `2,048` edges) and bounded cluster BFS iterations in `native_mermaid`.
  - Eliminated `O(N²)` worst-case scanning on unclosed `[[` wikilinks in `preprocess_markdown`.
- **Local path & protocol hardening:** Iteratively percent-decodes up to 3 passes in `resolve_safe_local_path` to catch double-encoded UNC (`%255C%255C...`), blocks Windows drive-relative paths (`C:file.md`), and handles `http://`/`https://` scheme detection case-insensitively.

### Fixed
- **About modal `Set as Default .md` button:** Allowed `HoverTarget::SetDefaultMdBtn` through `Painter::hit_test` while modals are open and blocked background text selection behind open modals.
- **HTML table & attribute parsing:** Preserved `<th>` table headers (removed hardcoded `"Video N"` labels), ordered `<br>` matching before `<b>` with exact tag boundaries (fixing `<br>` -> `**` and `<iframe>` -> `*`), enforced attribute name boundaries (preventing `data-src=` matching `src=`), and fixed ` ``` ` vs `~~~` fence ordering.
- **Search & keyboard shortcuts:** Added Ctrl+F highlight rendering inside `InlineCode`, `CodeBlock`, and `Callout.title` in sync with match counters; prioritized copying selected document text over search query on `Ctrl+C`; prevented `Ctrl+A` from erasing the search query; capped manual search typing at 120 chars; synced viewport on `Ctrl+W` search close; refreshed `default_md_state` and modal spring animation on `F1`.
- **UI & packaging polish:** Fixed 1-character truncation overshoot in `draw_ui_text_line_clipped`, clamped RGB un-premultiplication in `blit_pixmap_to_softbuffer`, added `shape_until_scroll` in `render_badge_pill`, cleaned up `Applications\<exe>` on `unregister_associations`, updated `doc_layout::layout::tests::huge_code_block_uses_arithmetic_fast_path`, and updated `installer/quickmd.wxs` with `AllowSameVersionUpgrades="yes"`, `OpenWithProgids`, and `Applications\QuickMD.exe`.

### Performance
- **Diagram Lightbox caching:** Cached unscaled Mermaid renders in `lightbox_mermaid_cache` instead of re-rasterizing the graph on every 144Hz pan/zoom frame.
- **Thai word segmentation caching:** Cached `icu_segmenter::WordSegmenterBorrowed<'static>` via `OnceLock` in `doc_layout::shaper::thai`.

### Checksums
- `QuickMD-3.0.0-windows-x64.msi` (`4,759,552 bytes`): `467A9A9A8D04DB24A52CA38B55AC5BF02948D2DD34F0612EAA471118580F54AA`
- `QuickMD3.exe` (`7,600,128 bytes`): `340FCDE3E5D27758E3CE39CED996CDC73AC892E768D5D0DF98AEDAE11C53BC0B`

---

## [3.0.0] — Initial Pure Native Rust Release (2026-10-25)

- Replaced WebView2/Wry with a 100% pure native Rust rendering stack (`tao`, `softbuffer`, `tiny-skia`, `cosmic-text`).
- Added two-tier progressive document layout with table row culling and list item culling for 300k+ line documents.
- Added offline Knuth TeX math engine, Sugiyama Mermaid layout + interactive pan/zoom lightbox, ICU Thai word wrapping, 5 themes with 144Hz spring micro-motion, and 64-bit Windows MSI installer.
