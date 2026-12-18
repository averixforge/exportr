# Verifying Exportr's Local-First Privacy in Chrome DevTools

You do not have to take our privacy promise on faith — you can inspect every network request Exportr makes in under 60 seconds.

## 1. Open DevTools on the Exportr Studio Side Panel
1. Open any conversation on **ChatGPT**, **Claude**, or **Gemini**.
2. Open the **Exportr** side panel.
3. Right-click inside the Exportr side panel and choose **Inspect**.
4. Switch to the **Network** tab and enable **Preserve log**.

## 2. Export a Conversation
- **With `Images` OFF** (toggle in the Studio toolbar):
  - Preview all formats (Markdown, PDF, Word, Obsidian, HTML, JSON, TXT, ZIP), activate a Pro key, and export.
  - Expected result: **0 `http://` or `https://` requests** — 0 bytes sent or received.
- **With `Images` ON** (default):
  - Export a chat containing images to PDF, Word, HTML, or ZIP.
  - Expected result: Exportr only fetches the image URLs already present in your open chat from the chat site's own image servers (`images.openai.com`, `*.oaiusercontent.com`, `*.googleusercontent.com`, `*.gstatic.com`) so they can be embedded offline into your exported file. No conversation text, cookies, or telemetry are sent to AverixForge or any third party.

## 3. Offline License Verification
Exportr Pro keys (`EXPORTR-<payload>.<signature>`) are signed with Ed25519 at purchase time and verified entirely inside your browser against a bundled 32-byte public key. You can disconnect Wi-Fi completely and activate a valid key offline.

Full policy: [https://exportr.averixforge.com/privacy](https://exportr.averixforge.com/privacy)
