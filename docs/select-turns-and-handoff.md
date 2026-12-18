# Select Turns & Context Handoff

Both tools live in the **top-right icon bar** of Exportr Studio.

## Select Turns (Checklist Icon — Pro)
Instead of exporting a messy 40-turn chat when only 3 answers matter:
1. Click the **Select turns** (checklist) icon in the top-right bar.
2. Use quick filters — **All**, **AI only**, **You only**, or **None** — or click individual turns to toggle them on/off.
3. Each turn shows its author, text preview, estimated token count, and relative length bar.
4. Return to **Preview** (`< Preview`): the checklist badge (e.g. `3/12`) reminds you a filter is active, and **every export format + Context Handoff** automatically uses only your selected turns.

## Context Handoff ("Continue elsewhere", `⇄` Icon)
Move an ongoing conversation cleanly between **ChatGPT**, **Claude**, and **Gemini** without re-explaining your whole project:
1. Click the **Context handoff** (`⇄`) icon in the top-right bar.
2. Choose your **destination platform** (e.g., ChatGPT → Claude or Claude → Gemini).
3. Pick a preset:
   - **Full Context Transfer** *(Free)*: Wraps the complete transcript (or your selected turns) in a clean continuation prompt.
   - **Compact Code & Decisions** *(Pro)*: Strips fluff and preserves requirements, key decisions, tables, and the latest code blocks.
   - **Continuation Brief** *(Pro)*: Concise summary of goals, current state, and exact next step.
4. Check the live **Token Budget Meter** (`8K`, `16K`, `32K`, `128K`) to make sure your prompt fits comfortably.
5. Click **Copy handoff prompt** and paste directly into a new chat on the destination AI.
