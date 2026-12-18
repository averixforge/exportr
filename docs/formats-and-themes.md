# Export Formats, PDF Themes & Formatting Reference

## Free Formats (Forever)
- **Markdown (`.md`)**: Clean headings, fenced code blocks with language tags, pipe tables, nested lists, blockquotes, and raw `$...$` / `$$...$$` LaTeX math.
- **Plain Text (`.txt`)**: Clean readable transcript (`[You]` / `[ChatGPT]` / `[Claude]` / `[Gemini]`) with no Markdown symbols.
- **Structured JSON (`.json`)**: Versioned canonical AST (`schema: "exportr.conversation"`, `schemaVersion: 1`) for scripts, backups, or data pipelines.
- **Copy to Clipboard**: Copies the currently selected text format (Markdown, Obsidian, TXT, or JSON — falls back to Markdown when previewing binary formats).

## Pro Formats ($14.99 One-Time)
- **Print-Perfect Vector PDF**:
  - Opens Exportr's local `print.html` view and prints through Chrome's native PDF engine — **selectable vector text**, bundled KaTeX math fonts, syntax-highlighted code, and page breaks that respect tables & code blocks. Never goes blank on 40–100+ turn threads.
  - **4 Themes:**
    1. **Clean Light** — crisp sans-serif modern report
    2. **Academic Serif** — warm paper editorial serif ideal for research & math
    3. **Minimal** — clean monochrome print layout
    4. **High-Contrast Code** — dark code-first theme
  - **Layout Toggles:** `Contents` (auto-generated Table of Contents), `Header` (chat title), and `Footer` (page numbers).
  - **Pro Tip (Remove Chrome Date/URL):** In Chrome's Print dialog → **More settings** → uncheck **Headers and footers** and check **Background graphics** so code shading & tables print cleanly.
- **Native Word (`.docx`)**:
  - Genuine OOXML document with real editable bordered tables (`<w:tbl>`), Word Heading styles, shaded monospace code blocks, lists, embedded images, and automatic **Right-to-Left (RTL)** layout for Arabic and Hebrew paragraphs, headings, and table cells.
  - *Math note:* Equations in `.docx` render as clean readable Unicode text (matrices and `cases` keep rows, `\tag` and `\ce` chemistry are formatted), rather than Word's native OMML equation objects. Use Vector PDF or HTML if you need full KaTeX typesetting.
- **Obsidian Markdown (`.md`)**:
  - YAML frontmatter (`title`, `platform`, `url`, `exported_at`, `tags`), `> [!question]` / `> [!abstract]` turn callouts, collapsed `> [!note]-` thinking blocks, and raw `$...$` / `$$...$$` LaTeX preserved.
  - Pair with our free MIT companion vault: [averixforge/exportr-obsidian-vault](https://github.com/averixforge/exportr-obsidian-vault).
- **Standalone HTML (`.html`)**:
  - Single self-contained `.html` file with bundled CSS, KaTeX fonts, and syntax highlighting — opens cleanly offline with Wi-Fi turned off.
- **Multi-Format ZIP (`.zip`)**:
  - Exports `.md`, `.docx`, `.html`, and `.json` together under one shared base filename in a single click.

## Include Toggles (Studio Toolbar)
- **Thinking** *(Pro)*: Includes or excludes collapsed reasoning/thinking sections from ChatGPT, Claude, and Gemini.
- **Timestamps** *(Pro)*: Includes turn timestamps when present on the page.
- **Metadata** *(Pro)*: Toggles the top metadata header block (source platform, URL, export date).
- **Images**: On by default. Downloads pictures already present in your chat from the platform's own image servers so they embed offline inside PDF, Word, HTML, and ZIP files. Turn **Images** off and Exportr makes **zero network requests**.
