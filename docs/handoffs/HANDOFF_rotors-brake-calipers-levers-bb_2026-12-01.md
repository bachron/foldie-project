# Handoff: G Line rotors, brake calipers and levers, BBInfinite BSA options
**Project**: foldie-project (G Line, mini velo)
**Date**: 1 Dec 2026 (MacBook Air; session ran 30 Nov to 1 Dec)

## Goal
Answer parts questions: rotors (with Ashima), lightest hydraulic calipers and levers, Magura, BBInfinite BSA bottom brackets.

## Done this session
- `Rotor_List_160mm.md`: new section D, Ashima 160mm variants (commit `38b2e39`).
- Juin **RT01 confirmed** as the fitted G Line rotor; **price 110 per rotor, 220 a pair** (S$ assumed). Updated the rotor list, G Line current parts list, G Line build plan and combined T20/G Line list (commits `38b2e39`, `dd63b51`).
- Brake and bottom bracket research below was **answered in chat only, not saved to any parts file**. Figures are seller or maker figures, checked with Firecrawl, many from search excerpts.

## Chat-only results

### Hydraulic calipers (g each)
| Caliper | Weight | Basis | Price each |
|---|---|---|---|
| Lewis R2 | 63 | no pads or fittings | US$195 |
| Lewis SLR | 68.5 | no pads or fittings | US$129 (lewistech.store) |
| Juin ETF-A | 71 | not stated | S$200 assumed (Chapter 2 Cycle) |
| Juin JF401 (fitted set, model unconfirmed) | 75 oil / 79 DOT (Juin Facebook post, excerpt); shop says 82 | not stated | set |
| ZRace M1 X2 | 80 | with pads (Reddit) | not checked |
| Lewis SL | 82.5 | no pads or fittings | US$129 |
| Hope RX4+ | 93-109 | not stated | about US$122-160 |
| ZRace XG / L-TWOO road FM / Lewis LV-BB | 97 | XG, L-TWOO: no adapter; LV-BB: not stated | LV-BB: see below |
| Shimano Dura-Ace BR-R9270 | about 110-152 | sources disagree | not checked |

Nothing under 63g was found; the whole market was not searched. LV-BB was missed from the chat table and added afterwards.

### Magura (whole brake with lever; no caliper-only weight found)
MT8 SL 190-195g (EUR 229.90 Magura; US$319 at The Lost Co.). From The Lost Co. only: MT8 Pro 225, MT4 230, MT5 HC 245, MT5 / MT7 Pro / MT7 Raceline 255.
- **MT8 SL vs Pro (Magura pages):** both list 195g, same forged 2-piston post mount caliper, lever body and warranty. SL EUR 229.90, Pro EUR 179.90. Pads and colours differ. The Pro page contradicts itself on the blade (text aluminium, spec list carbon). A flat mount MT8 SL exists; no flat mount Pro was looked for. Rotor thickness spec 2.0mm; RT01 thickness not checked.

### Hydraulic flat-bar levers (g each)
- Lewis LV-BB 70. [Ti-Parts](https://tipartstitanium.com/products/lewis-lvbb-lightweight-bmx-xc-brake-flat-mount-2x21mm-piston-radial-master-pump) (link from owner): lever 70 + FM caliper 97 = 167g rear without hose, US$219 before cart discount, **rear only, sold out**. Lever alone not seen for sale.
- Juin JF401 lever 98 (shop, unverified). Shimano XTR BL-M9200 107 (Shimano) / ~114 (shop), US$103.50-115, sold alone. Lewis AX 109 (set US$579). Lewis EB 20-21 132 (set US$329).
- Juin C1 left out: appears to be a cable lever. Hope, Trickstuff lever-only weights not found; SRAM and Formula not properly searched.

### BBInfinite BSA, CeramiTech (US$, g)
Nickel costs more on 30mm (+10), Shimano (+10) and DUB (+20). WS2 in brackets.
| Spindle | Road 68mm | MTB 73mm |
|---|---|---|
| 30mm | 73g $175 (71g $235) | 73g $175 (71g $235) |
| DUB | 75g $190 (73g $255) | 76g $190 (74g $255) |
| Praxis M30 | 80g $200 (78g $265) | not found |
| Shimano 24mm | 89g $165 (88g $220) | 89g $165 (88g $220) |
| GXP | 94g $170 (93g $225) | 94g $170 (93g $225) |

- Correction: in the chat's MTB GXP row, "97g ABEC-7 steel" sat in the CeramiTech column. CeramiTech is 94g; 97g is the steel version.
- Road DUB has a non-SRAM DUB-style option naming EliLee and Cybrei.
- Store product data (`/products.json`) showed these as available on 1 Dec. `G_Line_Build_Plan.md` says the Shimano road model was "all sold out" (29 Nov); that may have been read from placeholder sold-out graphics. **Not edited; not checked at checkout.**

## Pending edits not yet built
- None requested.

## Not yet done
1. Earlier open items still stand: see the two 29 Nov handoffs (54T vs 46T, Garbaruk Flattop question, EliLee X310 fit measurements; AXS limit screw cause unconfirmed, freehub/cassette check, Di2 on hold).
2. If the owner wants it kept: save the brake tables into `G_Line_Brake_Comparison.md` and fix the BBInfinite stock line in `G_Line_Build_Plan.md`.
3. Weigh the fitted Juin calipers and levers when off the bike.

## Broken / failed approaches (don't repeat)
- BBInfinite product pages show one price and sold-out images in scrapes; use `https://www.bbinfinite.com/products.json?limit=250&page=1` for variant prices and availability (large result, parse the saved file).
- Magura product pages need `markdown` format to compare specs; caliper-only searches found nothing.

## Key decisions
No owner decisions this session. Recommendations given:
| Recommendation | Reason |
|---|---|
| Keep the Juin RT01 rotors | Owned; other options save little (Ashima pick if changing: Ai2) |
| Keep the Juin brake set | Savings small or unproven; LV-BB saves about 6-13g a wheel on mixed or unverified figures |
| MT8 Pro over SL if choosing Magura | Cheaper, same listed weight |
| BB: match the crank spindle; Shimano 24mm CeramiTech for X310 24mm, skip WS2 | Only if the Juin BSA24 fails the fit check; 68mm shell not verified |

## Reference (don't duplicate)
- `Rotor_List_160mm.md`, `G_Line_Brake_Comparison.md`, `G_Line_Build_Plan.md`, `G_Line_Current_Parts_List.md`.
- Build plan moves the Juin hydraulic set to the mini velo after its flat-bar conversion; the G Line gets the R1 calipers with Extralite UltraLevers 3S (cable levers).
- Repo is public: no personal details, seller names or screenshots.
- Show a recommendation under any shortlist table.

## Resume instructions
Run `git pull --ff-only`, then answer the next parts question. If asked to save the brake or BB results, take them from this file and re-check price and stock first.
