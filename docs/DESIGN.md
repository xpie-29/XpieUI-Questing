# XpieUI: Questing (Retail) — Design (draft, waiting on Xpie)

**Status:** v0.1 draft, 2026-12-22 · **Owner:** Xpie · **Not ready to build.** The sections marked **TO DECIDE** need Xpie's input first.
**Addon:** folder `XpieUI-Questing`, title "XpieUI: Questing", `## Dependencies: XpieUI-Core`
**Repo:** `xpie-29/XpieUI-Questing`

## 1. Purpose

Make talking to quest givers and reading quests nicer, while **keeping Blizzard's own quest window** and its look, including the quest-type parchment changes. It should feel as if Blizzard simply updated the quest window. The family rules apply: it looks like Blizzard made it, no outside libraries, beside rather than over.

## 2. Background

- Xpie's earlier retail addon (XpieHUD) had a planned quest-window feature that replaced DialogueUI.
- Xpie has also used "the original quest addon for XpieUI" in game. **It's a reference, not something to copy:** Xpie liked some of it and disliked some of it.
- From the earlier plan:
  - **Wanted:** keep the native quest window; hide the rest of the UI while it's open; saved scale and position; keyboard controls (number keys pick dialogue lines, Esc closes or declines, Space accepts or confirms); a grey or dark background on the native quest UI, which is easier on the eyes in long sessions.
  - **Not wanted:** DialogueUI's camera, "Gameplay" and "Accessibility" extras; DialogueUI's dark theme.

**Every item above is from the old plan and must be re-confirmed by Xpie** (§4).

## 3. Known constraints (any design)

- **Never take over the quest frames.** Hook and adjust Blizzard's QuestFrame, GossipFrame and related frames; don't replace them.
- **Keyboard:**
  - Use override bindings only while the quest or gossip window is open, and only out of combat (Core's `Keys` and `RunOutOfCombat`).
  - Release them on close.
  - Never block typing in chat or edit boxes.
- **Hiding the UI:**
  - Prefer fading UIParent children Blizzard allows, or `UIParent`'s own hide path (as the game does for cinematics), over hiding protected frames one by one.
  - Never during combat.
  - Always restore on close, on combat start, and on `/reload`.
- **Settings:** a page under XpieUI in Options > AddOns, built with Core's `Settings` helpers.

## 4. TO DECIDE (Xpie)

1. **From the original quest addon: what to keep, what to drop.** List the likes and dislikes.
2. **Where is the original addon's code** (XpieHUD repo, XpieUI-Forever, other), so Claude Code can read it as a reference?
3. **Which windows:**
   - the quest dialog (accept, progress, turn-in)
   - NPC gossip menus
   - quest log
   - the map's quest panel
4. **The rest of the screen while talking:** leave it, dim it, hide it, or hide only parts (which)?
5. **Quest text:** all at once or revealed gradually; text size; the parchment and background look.
6. **Keyboard:** confirm number keys, Space and Esc. Add anything else, such as cycling rewards or reading the next page.
7. **Scale and position:** saved for the quest window only, or for each window?
8. **Anything new** since the old addon.

## 5. Out of scope (until Xpie says otherwise)

Camera changes, voiceover or text-to-speech features, and a replacement quest frame.
