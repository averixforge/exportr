# Troubleshooting & FAQ

### 1. Chrome prints dates, URLs, or page titles in my PDF margins
In Chrome's Print dialog, expand **More settings**:
- Uncheck **Headers and footers**
- Check **Background graphics** (so shaded code blocks and table headers print)
- Set **Destination** to **Save as PDF** and **Margins** to **Default**
Exportr's own clean header, footer, and page numbers are controlled inside Exportr Studio and `print.html`.

### 2. Exportr says it can't reach the page or shows 0 messages
- Make sure you are inside an actual conversation (not the empty ChatGPT/Claude/Gemini home screen).
- If the tab was open for a long time before installing/updating Exportr, reload the tab once (`Ctrl+R` / `Cmd+R`) and click the refresh icon in Exportr Studio.

### 3. A very long chat only exported part of the conversation
Exportr automatically scrolls virtualized chats to load older turns before exporting and restores your scroll position afterward. On a slow connection, scroll once to the top of the thread so every message finishes hydrating, then click Refresh in Exportr Studio and export again.

### 4. My Pro license key says "could not be verified"
- Copy the **entire** key starting with `EXPORTR-` (Exportr automatically strips email line wraps and extra spaces, but a truncated key will fail signature verification).
- If it says **"different AverixForge product"**, that key belongs to TalkForge or Nodbeam rather than Exportr.
- Re-send a clean copy anytime at [exportr.averixforge.com/recover](https://exportr.averixforge.com/recover).

### 5. ChatGPT, Claude, or Gemini changed their layout and something is missing
AI sites update their DOM frequently. [Open a Bug Report](https://github.com/averixforge/exportr/issues/new?template=bug_report.yml) with the platform, export format, and (if possible) a non-sensitive public `/share/` link that reproduces it — we ship layout fixes quickly!

### 6. Still stuck or have a billing / refund question?
Email **support@averixforge.com** (we read every email, usually within one business day). Refunds within 14 days are handled via Paddle — see [exportr.averixforge.com/refund](https://exportr.averixforge.com/refund).
