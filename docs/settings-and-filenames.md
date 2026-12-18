# Settings, Filename Templates & License Management

Open **Settings** via the gear icon in the top-right bar of Exportr Studio.

## Custom Filename Templates (Pro)
Customize how every exported file is named using placeholders:

| Token | Example output |
|---|---|
| `{date}` | `2026-12-18` |
| `{time}` | `14-30` |
| `{platform}` | `chatgpt`, `claude`, or `gemini` |
| `{title}` | Sanitized chat title (e.g. `Fourier_series_intuition`) |

- **Default template:** `{date}_{platform}_{title}` → `2026-12-18_chatgpt_Fourier_series_intuition.md`
- **Custom example:** `AI-{platform}-{title}-{date}` → `AI-claude-Architecture_Review-2026-12-18.docx`
- Illegal filesystem characters and Windows reserved names are automatically sanitized.

## Obsidian Tags (Pro)
Enter comma-separated tags (default: `ai-chat`, e.g. `ai-chat, research, coding`). Exportr writes them directly into the YAML frontmatter `tags:` list of every Obsidian Markdown export.

## Floating Quick-Export Button
Toggle **Floating quick-export button** off if you prefer using only the Chrome toolbar icon and Side Panel. Takes effect immediately on open AI tabs without reloading.

## Managing Your Pro License
- **Switch or remove a key:** Go to **Settings → Switch** → paste a new `EXPORTR-...` key or click **Remove** to return to Free.
- **Lost key:** Visit [exportr.averixforge.com/recover](https://exportr.averixforge.com/recover) and enter your purchase email.
- **Multiple personal browsers/devices:** Paste the same `EXPORTR-...` key into Exportr on your personal Chrome profiles (offline verification, no account login required).

## Revoking Privacy Consent
Click **Settings → Revoke consent** at any time. Exportr immediately unmounts the floating button, stops reading pages, and returns to the first-run Privacy Disclosure screen.
