# XpieUI: Questing — Handoff for Claude Code

**Date:** 2026-12-22 · **Owner:** Xpie · **Repo:** `xpie-29/XpieUI-Questing`, local `C:\Users\xanec\Documents\Projects\XpieUI-Questing`

## Status: NOT READY for feature work

`docs/DESIGN.md` is a draft with open decisions (§4 "TO DECIDE"). **Don't build features until Xpie has answered them and this file is updated.**

## What you may do now

1. **Scaffold only** (branch `scaffold`):
   - the addon folder `XpieUI-Questing/` with the TOC below
   - `Core.lua` with `XpieUI:NewAddon("questing", { title = "XpieUI: Questing", needs = 1, savedVariables = "XpieUI_QuestingDB" })`
   - an empty settings page under XpieUI in Options > AddOns
   - `CLAUDE.md` with the family rules (from XpieUI: Core's design)
   - `tests/` running on Core's harness by sibling path (`..\XpieUI-Core\tools`)
   - **Done when:** it loads with Core and `/xui questing` opens its page.
2. **Research notes** in `docs/DEV.md`, checked against the 12.1.7 UI source with file and line references:
   - QuestFrame and GossipFrame: how they open, close and lay out; which parts are protected.
   - The quest-type parchment and background textures (campaign, daily, important, legendary and so on).
   - Safe ways to hide or fade the rest of the UI during dialogue, and how the game does it for cinematics.
   - Override bindings while a frame is open: what's allowed, and what breaks in combat.
   - Once Xpie says where the **original quest addon** is: read it and summarize its structure and features in DEV.md, as a **reference only, no copying**.

```
## Interface: <same as XpieUI-Core's TOC>
## Title: XpieUI: Questing
## Notes: Small improvements to Blizzard's own quest and dialogue windows.
## Author: Xpie
## Version: @project-version@
## Dependencies: XpieUI-Core
## SavedVariables: XpieUI_QuestingDB
## X-XpieUI-MinAPI: 1
```

## Family rules (short form)

- Looks like Blizzard made it: Blizzard art, templates and font objects; no outside libraries.
- Beside, not over: hook Blizzard's quest frames, never replace them.
- Use Core (`NewAddon`, `Lib`, `Settings`, `Keys`, `RunOutOfCombat`). If you need something shared, build it in Core alongside this addon. Never copy it here.
- Tooling and harness come from `..\XpieUI-Core` by sibling path.
