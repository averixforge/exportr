# Exportr — Universal AI Chat Exporter

**Export ChatGPT, Claude & Gemini conversations to Vector PDF, Native Word (`.docx`), Markdown, Obsidian, HTML, JSON & ZIP — converted 100% locally on your computer.**

- Website & Guides: [exportr.averixforge.com](https://exportr.averixforge.com)
- Pricing: [Free forever · Pro $14.99 one-time](https://exportr.averixforge.com/pricing) (no subscription)
- Privacy Policy: [exportr.averixforge.com/privacy](https://exportr.averixforge.com/privacy)
- Lost License Key: [exportr.averixforge.com/recover](https://exportr.averixforge.com/recover)
- Support Email: [support@averixforge.com](mailto:support@averixforge.com)

> This is the **public documentation, bug tracker, and feature-request repository** for Exportr by AverixForge. Use [Issues](https://github.com/averixforge/exportr/issues) to report a broken AI layout or request a feature, or [Discussions](https://github.com/averixforge/exportr/discussions) for questions and ideas.

---

## Why Exportr

Exporting AI chats often strips LaTeX equations, collapses tables in Word, produces blank PDFs on long conversations, or asks you to upload private threads to a third-party server. Exportr runs directly in Chrome's Side Panel beside your chat and preserves:

- **LaTeX math** (KaTeX rendered cleanly in Vector PDF & HTML; raw `$...$` / `$$...$$` kept in Markdown & Obsidian)
- **Formatted tables** (genuine OOXML `<w:tbl>` tables in `.docx`, clean pipe tables in Markdown)
- **Syntax-highlighted code blocks** with language tags
- **Long & virtualized threads** (loads all turns before exporting; prints vector PDFs that never go blank)
- **Reasoning / Thinking blocks & Claude Artifacts** (optional toggle)
- **Images embedded offline** (optional **Images** switch; turn it off for strictly zero network requests)
- **RTL scripts** (Arabic & Hebrew right-to-left layout in Word, HTML, and PDF)

---

## Free vs. Pro

| Feature | Free ($0 forever) | Pro ($14.99 one-time) |
|---|---|---|
| Platforms: ChatGPT, Claude & Gemini | Yes | Yes |
| Markdown (`.md`), Plain Text (`.txt`), JSON (`.json`) | Yes | Yes |
| Copy to Clipboard | Yes | Yes |
| Context Handoff (Full Transfer) | Yes | Yes |
| Print-Perfect Vector PDF (4 themes, TOC, Header/Footer) | Live preview | Full export |
| Native Word (`.docx`) with real tables & shaded code | Live preview | Full export |
| Obsidian Markdown (YAML frontmatter, callouts, tags) | Live preview | Full export |
| Standalone Offline HTML & Multi-Format ZIP | Live preview | Full export |
| Selective Turn Export (pick exact turns) | — | Yes |
| Advanced Context Handoff (Compact & Continuation Brief) | — | Yes |
| Custom Filename Templates & Thinking/Metadata Toggles | — | Yes |

Pro is a **one-time purchase ($14.99 USD, no subscription)** handled by Paddle (Merchant of Record) with a 14-day refund guarantee. License keys (`EXPORTR-...`) are verified **100% offline** via Ed25519 public-key cryptography.

---

## Privacy Architecture

- **0 bytes of conversation text** are ever transmitted to AverixForge or any third party.
- **No accounts, no analytics, no telemetry, no remote fonts, no CDNs.**
- When the **Images** switch is on (default), Exportr fetches pictures already present in your open chat from the chat platform's own image servers so they can be embedded offline in PDF, Word, HTML, and ZIP files. Turn **Images** off and Exportr makes **zero network requests**.
- See [docs/privacy-verification.md](./docs/privacy-verification.md) to verify this yourself in Chrome DevTools.

---

## Reporting Bugs & Requesting Features

- **Broken chat layout or missing formatting?** [Open a Bug Report](https://github.com/averixforge/exportr/issues/new?template=bug_report.yml) — a public share link reproducing the issue helps us fix it fastest. Please do **not** paste private or sensitive conversations.
- **Want a new platform, format, or workflow option?** [Open a Feature Request](https://github.com/averixforge/exportr/issues/new?template=feature_request.yml) or upvote existing ideas.
- **Billing, refunds, or lost license key?** Visit [exportr.averixforge.com/recover](https://exportr.averixforge.com/recover) or email `support@averixforge.com`.

---

*Not affiliated with OpenAI, Anthropic, or Google. ChatGPT, Claude, and Gemini are trademarks of their respective owners.*
