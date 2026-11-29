# Handoff: G Line BB and rotors, mini velo flat-bar shifting, AXS limit screw
**Project**: Foldie Project
**Date**: 29 Nov 2026

## Goal
Answer parts questions on the G Line and the mini velo, and tidy the global Claude instructions.

## Done this session
- **G Line rotors corrected** (commit `22a96d9`): Juin 160mm **Centerlock**, not 6-bolt (owner). Probably the RT01, **model unconfirmed**: 101g at 160mm per Juin's Instagram and bzsportcycles.com; other sellers list 105-107g. Updated the G Line parts list, build plan, upgraded build, brake comparison, combined T20/G Line list and rotor list.
- **Global instructions** (`bachron/dev-migration`, `mac-setup/user-CLAUDE.md`): merged the iMac's 18 Nov web tool order with the new "Claude in Chrome only when needed, set up without asking" rule, kept the blocked-sites rule, pushed and installed on both Macs.

## Answered in chat only (not saved to any parts file)
- **Juin BSA24 BB** (seen at Riders Arena): BSA threaded, for 24mm spindles. Not for DUB, 30mm or Praxis M30; GXP only if the BB supports it or has the adapter. The shop item was not compared with the fitted one, and no price was taken.
- **Carbon-Ti SC3 6-bolt + Centerlock adapter**: about 80g + ~20g = ~100g, so about 2g a pair lighter than a 101g rotor. Adapter bolts/lockring weight not checked.
- **Mini velo flat-bar shifter**: pick is the **Shimano SL-RS700** (right only if 1x). AliExpress US search showed about US$39.49, **variant not confirmed**: https://www.aliexpress.us/item/3256806322101843.html . Avoid Shimano MTB 11-speed shifters (different cable pull). The owner's earlier Claude research was not found in the repo, this Mac's saved sessions or a Notion search.
  - Third party: microSHIFT R11 SL-R761 (Performance Bike lists it discontinued) or Centos SL-A11 thumb (fit per an eBay seller). SL-M11 is MTB.
- **E-shifting options**: Wheeltop EDS OX 2.0 (first pick, MTB derailleur, check 451 clearance), L-TWOO eR9/eRX, Archer D1x, Di2, SRAM AXS 12-speed. Prices are old notes or search excerpts. See also `T20_Build_Options.md` (Shifter / Rear Derailleur).
- **Di2 11-speed**: Shimano's 2026-2027 chart v2.9 (road/gravel, BT-DN110 table, text copy) lists RD-R8050, SW-M8050 L/R, SC-MT800, BT-DN110. For 11-32 it must be **RD-R8050-GS** (28-34T); SS is 25-30T. Chart: https://productinfo.shimano.com/pdfs/product/thisyear/2026-2027_Compatibility_v029_en.pdf . Not priced.

## Not yet done (open items)
1. **Di2 is on hold**: the owner does not want the non-removable (BT-DN110 internal) battery. The same chart table lists the external SM-BTR1 on BM-DN100; not priced, availability not checked. SM-BCR2 does not charge SM-BTR1 (forum source); SM-BCC1 charger is from general knowledge, unverified.
2. **SRAM AXS limit screw** will not screw in to restrict it to 11 gears. Cause **unconfirmed**. Advised: do not force it. Waiting on derailleur model, cassette, which bike, and a photo.
3. **AXS cassette fit**: owner will check whether the hub takes an AXS-compatible cassette. Need the freehub body (XDR or HG) photo or hub model. The G Line list says SMC 12-speed XDR wheelset (not physically confirmed this session); the mini velo has an 11-32 Shimano-style cassette, so probably HG.
4. If Di2 is revisited: SC-MT800 port count conflicts (BetterShifting and retailers say 3; an automated read of Shimano's dealer manual said 2). Whether SW-M8050 needs an E-Tube setting change was not clear from the chart text (a forum post says it does).
5. `Rotor_List_160mm.md`: some rows and notes still reflect the old "G Line is 6-bolt" assumption (a note at the top says so).
6. Any published tracker/hub page was **not** updated or checked after the rotor correction.

## Broken / failed approaches (don't repeat)
- Rotor advice (Galfer 6-bolt for the G Line) was wrong because the repo said 6-bolt. The mini velo is still listed with 6-bolt Carbon-Ti rotors; confirm before advising on swaps.
- The local `mcp__firecrawl__*` server refused searches (VPN/proxy, no API key). The connector Firecrawl worked.

## Key decisions
| Decision | Rationale |
|---|---|
| Keep the Juin Centerlock rotors (recommendation) | Lighter options save little (about 24g a pair at most, measured vs claimed) |
| Di2 paused (owner) | Battery is not removable |
| Mechanical SL-RS700 is the fallback | Keeps the Ultegra derailleur, no battery |

## Reference (don't duplicate)
- `G_Line_Current_Parts_List.md`, `G_Line_Upgraded_Build.md` (mini velo spec and brake swap plan), `Rotor_List_160mm.md`.
- Previous G Line handoffs: brakes and chainring choice (28 Nov).

## Resume instructions
Ask which AXS derailleur, cassette and bike the limit-screw problem is on, and for a photo of the bare freehub body (or hub model). Then check cassette, chain and derailleur compatibility. Show a recommendation under any shortlist table.
