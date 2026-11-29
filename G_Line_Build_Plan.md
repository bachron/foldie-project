# Foldie Project: Brompton G Line (Upgraded) Build Plan

**Base bike:** used Brompton G Line, size S, bought as listed 18 Nov 2026 (listing and spec: `G_Line_Upgraded_Build.md`).
**Status:** in progress. Five upgrades chosen (below); more may follow.
**Separate from the HEXATI T20.** `T20_Build_Plan.md` and `T20_Build_Options.md` are unchanged. The T20 research is reused here as a menu of candidates, but only where it fits a real G Line.
**Rider priorities (carried over, confirm):** general city use, weight-conscious, Singapore sellers where possible. Child seats and their mounts are excluded from planning weights.
**Measured weight (owner, 21 Nov 2026, rough scale reading): the current G Line build is about 10 kg.** The earlier ~12.0 kg "Today" figure was my estimate and was about 2 kg too high. Method used to redo the savings: every old-part weight in the tables was scaled by 10/12 (0.83) because I cannot tell which parts were overestimated, then the new-part weight was subtracted. The new-part weights are published or quoted figures and were not scaled. Result: about **-1.5 kg (range -1.0 to -2.0 kg), finished bike about 8.5 kg (8.0-9.0 kg)**. Weigh each old part as it comes off and replace these rows with real numbers.

**Target weight:** not set yet. With the chosen upgrades the estimate is about **8.5 kg** (from the measured 10 kg).
**Weight today:** about 10 kg measured (owner, rough scale, 21 Nov 2026); the parts-list estimate of 10.9-13.1 kg (mid 12.0 kg) was too high. Full list: `G_Line_Current_Parts_List.md`. Stock G Line is ~14.8 kg (Brompton, 32.63 lb).

> **Decision rule:** a part only moves from "Candidates" to "Chosen" when you say so. Every figure below is an estimate until the part is weighed.

## Benchmarks
| Build | Weight | Note |
|---|---|---|
| Stock G Line 8-speed | ~14.8 kg | Steel frame, aluminium fork, Alfine hub gear |
| Your G Line today | ~10 kg (measured, rough) | Stock bar and pedals |
| Your G Line with chosen upgrades | ~8.5 kg (est., from measured 10 kg) | See scenarios |
| CyclingAbout lightest G Line | 9.02 kg | Ti rear triangle (~510g saved) + Silverrock Mini Bro carbon fork |
| Documented 8.3 kg G Line | 8.3 kg | No child seat, rack or mudguards |
| HEXATI Ti G Line | 7.48 kg | Full Ti treatment, 3D-printed Ti stem (HEXATI claim) |

## 1. Frameset

| Part | Current | Candidates | Status |
|---|---|---|---|
| Main frame | Steel, 2,290g | COMEPLAY/HEXATI Ti G Line, 1,351g, US$1,200-1,350 (saves ~940g; effectively a new frame) | Open, probably not now |
| Rear triangle | Steel, 1,240-1,310g | **Chosen: Silverrock carbon triangle (in the fork + triangle set, S$1,580)**, 368g + 99.5g thru-axle and accessories = 467.5g, 142mm thru-axle. Alternatives: COMEPLAY Ti 571g (US$520); tibicycles Ti 633.5g | Chosen. Check 142x12 rear hub, flat-mount rear caliper, derailleur hanger, Juin rear block |
| Fork | Juin-branded, material unconfirmed, ~600-900g (est.) | **Chosen: Silverrock carbon (in the set)**, 388g incl. thru-axle (T20 plan figure; the bare fork is listed ~225g). Others: Titanium-DX carbon 290g; EasyTi Ti ~290g (claimed) | Chosen. Needs flat mount, 100x12, 160mm rotor and 54mm tyre clearance |
| Stem (size S to M) | Steel, ~850-1,000g (est.) | **Chosen: Ti stem S$980** (Chris Yeo). Alternative: COMEPLAY Ti M stem ~S$550-750 (estimate) | Chosen. Confirm it is M height and fits the Chris King headset |

### Chosen: Ti stem + Silverrock fork and triangle set (Chris Yeo, S$)
| Item | Quote | Est. weight change |
|---|---|---|
| Ti stem | S$980 | about -290 to -550g |
| Silverrock carbon fork + rear triangle set | S$1,580 | about -1,000 to -1,450g (triangle 467.5g with axle and accessories; fork 388g with axle; vs steel triangle 1,240-1,310g and current fork 600-900g) |

Corrected 18 Nov: the Silverrock quote is the fork **and rear triangle**, not a stem, so the two items stack.
1. The bike is size S and you need M. Confirm the Ti stem is M height and fits the Chris King headset.
2. The triangle is a 142mm thru-axle rear. Confirm your SMC rear hub is 142x12 (the chat summary left rear spacing unknown), and check the Juin rear brake mount, derailleur hanger and Juin rear block.
3. Front child seat: the T20 plan found the Ti stem is the one that meets G Line geometry for the Thule Yepp Mini mount (the carbon stem did not).
4. Carbon parts have low rider-weight limits and child seats can void the warranty.

## 2. Drivetrain

| Part | Current | Candidates | Status |
|---|---|---|---|
| Crank + chainring | Juin 54T, ~480-600g (est.). **Ring size open: 54T or 46T** (see below) | Praxis Doon 335-342g + Lightworks spider 36g + Lightworks ring ~56-79g (T20 pick) | Open. Doon is M30; needs the M30 BB below. Saves ~150-250g. Price not researched for this bike |
| Bottom bracket | Juin BSA24 ceramic | BBInfinite Ceramitech M30, 80g, ~US$175 (est.) | Only if the crank changes |
| Rear derailleur + shifter | SRAM Force (AXS per chat), shifter/battery unconfirmed | None | T20 picks (Shimano XT M8100) do not fit XDR. Keep |
| Cassette, chain | 12-speed XDR, 10-36T (owner, 20 Nov) | None researched | Gearing analysis below |
| Chain tensioner | Modified Union Jack | None | Keep: stops the chain falling off when folded |

### EliLee X310 24mm on the Juin BSA24 BB (checked 29 Nov 2026)

**Result: likely to work on paper, not confirmed.** No source found names the G Line or the Juin BB with this crank.

- **Spindle:** the X310 24mm uses a 24mm titanium spindle, 94mm long, sold for Shimano-style 24mm bottom brackets ([Off The Front](https://www.offthefront.cc/blogs/news/elilee-x310-vs-x260-carbon-crankset)).
- **Width rule:** installed BB width (outer face to outer face, including any spacers on the frame) must be **93.5mm or less**. Added spacers = 93.5 minus that width ([installation guide at LightCarbon](https://www.lightcarbon.com/xxe-carbon-crank-set-installation-instructions_n79)). The titanium version also needs its special nylon washer under the drive-side arm. Tightening torque in the guide: 40-45Nm.
- **G Line shell:** 68mm, per one eBay seller's search snippet only. A normal 68mm external 24mm BB is about 90mm wide (est.), which would leave about 3.5mm of spacers.
- **Juin BB:** no specs found. Confirm both bearings are 24mm (not GXP 24/22) and measure the installed width with calipers, cranks off.
- **Also check:** chainline (X310 44.5mm; Juin crank's not recorded), ring and arm clearance to the frame, shifting on all 12 cogs, and the fold. Q-factor is 151.5mm; the Juin crank's is not recorded.
- **Spider:** sold separately. Match its bolt pattern to the ring.
- **BBInfinite option (checked 29 Nov, only needed if the Juin BB fails the checks or is being replaced):** [BSA English Shimano Road](https://www.bbinfinite.com/products/bsa-threaded-cups-shimano-road-bottom-brackets), 68mm shell, 24mm spindle, 6805 bearings. Ceramitech 89g, WS2 88g, ABEC-7 steel 91g. Page shows US$220, all sold out. The maker lists Shimano HollowTech road cranks and does not name EliLee; installed width not published. SG: [16B ceramic](https://www.16bcycle.com/collections/bbinfinite/products/bbinfinite-bb24-ceramic-bottom-bracket) US$213 as displayed and [16B steel](https://www.16bcycle.com/collections/bbinfinite/products/bbinfinite-abec-7-24mm-bottom-bracket) US$158, both unavailable (S$269 / S$199 on 25 Oct); [Bike Stop](https://bikestop.com.sg/products/bbinfinite-bottom-bracket-bsa-english-threaded-ceramictech) 24mm S$399, out of stock. Do not buy the GXP (24/22mm), MTB 73mm, DUB or M30 versions for this crank.

### Crank arm length: 170mm (owner, 29 Nov 2026)

- **New crank: 170mm.** Rider height 176cm.
- **Current Juin crank: 165mm, from the owner's memory, not checked.** Read the stamp on the back of the arm near the pedal.
- Going from 165 to 170mm: lower the saddle about 5mm; the pedal sits 5mm closer to the ground at the bottom of the stroke and the knee bends a little more at the top. Check pedal strike in corners, toe clearance, front child seat knee room and the fold.

### 46T options for the EliLee X310 (researched 29 Nov 2026)

Interface: sellers call it Easton / CINCH direct mount (Ti-Parts: "Elilee 13T"). Confirm with the seller before ordering any ring. Weights are seller figures. Chainline with each option is **not checked**.

**Direct mount, no spider**

| Ring | 46T weight | Price | SRAM Flattop | Notes |
|---|---|---|---|---|
| [Wolf Tooth Cinch](https://www.wolftoothcomponents.com/products/direct-mount-chainrings-for-easton-cinch) | 129g | US$89.95, in stock | Yes | Offset not shown |
| [PassQuest AXS Aero Cinch](https://www.offthefront.cc/products/pass-quest-aero-direct-mount-chainring-sram-axs-easton-cinch) | 144g | £64.99, UK stock | 12/13-speed | 3mm inboard offset |
| [Garbaruk Cinch](https://global.garbaruk.com/shop/dm-chainring-for-easton-cinch-840) | 115g round, 119g oval | US$78.20 | **12-speed road Flattop not listed** (lists Flattop 13-speed) | 34-50T, round or oval; offset at 46T 4.5mm round, 5mm oval; lists Easton EA90 / EC90 SL cranks only; see the Garbaruk table below |

Garbaruk [direct mount category](https://global.garbaruk.com/shop/category/1x-chainrings-direct-mount-6) (both pages, 29 Nov): no EliLee ring listed; Easton Cinch is the candidate. There is also a Race Face Cinch **MTB** ring (US$68), not checked.

Easton's own: the Flattop ring page lists 36-44T only; a retailer's Easton 46T says not Flattop compatible.

**Spider + 110 BCD ring**

| Part | Weight | Price | Notes |
|---|---|---|---|
| [EliLee carbon spider, 4-bolt or 5-bolt](https://www.offthefront.cc/products/elilee-carbon-spider-4-bolt-110-bcd) | 32g | £170, UK stock | 7.6mm chainline offset |
| EliLee alloy spider | 51g (eBay listing) | ~US$48-50 | Listing snippets only; bolt count per listing |
| [Garbaruk 110 BCD 5-bolt ring](https://global.garbaruk.com/shop/110-bcd-5-bolt-chainring-814) | 46T 85g round, 87g oval | US$66.30, 10 left | Flattop 12/13-speed listed; 46T offered |
| [PassQuest 110 BCD 4-bolt AXS ring](https://pq-bike.com/products/shimano-x110-bcd-4-bolt-aero-round-aero-narrow-wide-chainring-%E7%9A%84%E5%89%AF%E6%9C%AC) | 116g | page shows US$6, looks like a placeholder | Shimano asymmetric 4-bolt; AXS 12/13-speed |

**Garbaruk [spider-mount rings](https://global.garbaruk.com/shop/category/1x-chainrings-spider-mount-7) (checked 29 Nov).** These are rings; no Garbaruk crank spider was seen. All below offer 46T. The pages read "Not Available For Sale" with no size selected.

| Ring | Mount | Chain text on page | Price seen |
|---|---|---|---|
| [110 BCD 5-bolt](https://global.garbaruk.com/shop/110-bcd-5-bolt-chainring-814) | 5-bolt | Flattop **12 and 13-speed** | US$59.50-66.30 |
| [110 BCD 5-bolt AERO](https://global.garbaruk.com/shop/110-bcd-5-bolt-aero-813) | 5-bolt | Flattop **12 and 13-speed** | US$77.35 |
| [For Shimano GRX](https://global.garbaruk.com/shop/garbaruk-chainring-for-shimano-grx-843) | GRX cranks; BCD not stated | "Flattop", speed not stated | US$77.35 |
| [For Ultegra 8000](https://global.garbaruk.com/shop/garbaruk-chainring-for-shimano-ultegra-8000-849) | 110 BCD 4-bolt asymmetric | Flattop 13-speed only | US$112.20-114.75 |
| [For Dura-Ace 9200](https://global.garbaruk.com/shop/110bcd-for-shimano-dura-ace-9200-815) | BCD not stated | Flattop 13-speed only | US$135.15 |

#### Garbaruk chainring table: 46T and 50T (read from garbaruk.com, 29 Nov 2026)

Weights and EUR prices read with each size selected; stock changes. Add the spider's weight to the 5-bolt rings.

| Mount | Ring | Weight | Price | Stock seen | 12-speed road Flattop |
|---|---|---|---|---|---|
| [Easton Cinch direct](https://www.garbaruk.com/shop/dm-chainring-for-easton-cinch-840) | 46T round | 115g | €77.35 | 2 left | **Not listed** (13-speed only) |
| Easton Cinch direct | 46T oval | 119g | €77.35 | Made to order, 7-14 days | Not listed |
| Easton Cinch direct | 50T round | 132g | €82.45 | Made to order | Not listed |
| Easton Cinch direct | 50T oval | 128g | €82.45 | Made to order | Not listed |
| [110 BCD 5-bolt](https://www.garbaruk.com/shop/110-bcd-5-bolt-chainring-814) | 46T round | 85g | €64.60 | Made to order | **Listed** |
| 110 BCD 5-bolt | 46T oval | 87g | €64.60 | Made to order | Listed |
| 110 BCD 5-bolt | 50T round | 105g | €69.70 | 1 left | Listed |
| 110 BCD 5-bolt | 50T oval | 113g | €69.70 | Made to order | Listed |
| [130 BCD 5-bolt](https://www.garbaruk.com/shop/130-bcd-5-bolt-chainring-818) | 46T round | 70g | €62.05 | 1 left | **Not listed** (13-speed only) |
| 130 BCD 5-bolt | 46T oval | not shown | €62.05 | 1 left | Not listed |
| 130 BCD 5-bolt | 50T round | 93g | €67.15 | 2 left | Not listed |
| 130 BCD 5-bolt | 50T oval | 90g | €67.15 | Made to order | Not listed |

- **130 BCD:** no EliLee or Cinch 130 BCD spider was found in one search, so there is no confirmed way to mount it on the X310.
- Spider with 110 BCD: EliLee carbon 32g, alloy 51g (listing figure).

#### Alugear 46T (checked 29 Nov 2026)

All narrow-wide 1x, 7075-T6. Weights are Alugear's figures. **Alugear does not name EliLee**; its Cinch rings list Easton EC90 SL and EA90 cranks. They are expected to fit because sellers describe EliLee as Easton / CINCH: confirm first. All four list 12-speed SRAM Flattop.

| Ring | 46T weight | Price shown | Notes |
|---|---|---|---|
| [Round, Easton Cinch direct](https://alugear.com/products/round-for-easton-cinch-road-gravel) | 106g | US$74 sale (was US$87) | 3mm offset; 47mm chainline stated (not checked on EliLee) |
| [Oval, Easton Cinch direct](https://alugear.com/products/oval-for-easton-cinch-road-gravel) | 105g | US$74 sale (was US$87) | 3mm offset |
| [Round, 110 BCD 5-bolt](https://alugear.com/products/round-for-110-bcd-5b-road-gravel) | 83g | from US$69 sale (46T price not confirmed) | +32g carbon or +51g alloy spider |
| [Round, 110 BCD 4-bolt Shimano asymmetric 12sp](https://alugear.com/products/round-1-speed-for-12sp-110-bcd-4b-shimano-asymmetric-road) | 94g | US$84 sale (was US$98) | needs 4-bolt spider |

- **Advice updated:** the Alugear round Cinch replaces the Wolf Tooth as the direct mount pick (106g vs 129g, lower price seen, 12-speed Flattop stated), subject to interface and chainline checks.

#### Interface evidence: owner video (read 29 Nov 2026)

[Slayer of Grams, "Elilee X310 (revisit) w/ Garbaruk"](https://www.youtube.com/watch?v=g4ylBR9R7zE) (27 Apr 2025; auto captions read, video not watched). The owner says the X310 uses the normal Easton / Race Face interface, and runs a Garbaruk direct mount ring on it as the final setup; the description links Garbaruk's [Easton Cinch ring](https://www.garbaruk.com/shop/dm-chainring-for-easton-cinch-840). Tooth count reads as 44T: ring 112.6g, crank with ring 423.2g, Q 151.5mm. He notes the straight arms may affect heel clearance. **Supports the mount fit only.** Not shown by the captions: chainline, 12-speed Flattop use, 46T, BB, G Line fit, or any Alugear ring.

- 4-bolt and 5-bolt rings do not interchange. Extralite 110 BCD 46T (64g, in `C_Line_Parts_List.md`): bolt pattern and Flattop support not recorded.
- **Current advice: Alugear round Cinch direct mount** (see the Alugear section), after confirming interface and chainline.

### Chainring decision: 54T or 46T (open, 29 Nov 2026)

On the fitted 42-406 tyres with the 10-36T cassette. Wheel size is estimated.

| | 54T (stay) | 46T |
|---|---|---|
| Easiest gear (gear inches) | 28 | 24 (about 15% easier) |
| Hardest gear (gear inches) | 102 | 87 |
| km/h at 90 rpm, top gear | 44 | 37 |
| About 25 km/h at 90 rpm | near the 17T cog | on the 15T cog |
| Cost and work | None | New ring, possibly spider or crank, plus setup |

- **Advice given: 46T**, especially when carrying a child, on ramps and bridges, or if the 36T cog gets used often. Stay at 54T if mostly solo on flat roads and the 10T / 11T cogs get used often.
- 48T and 44T were also compared; the owner narrowed it to 54T or 46T.
- Before buying a 46T: find the Juin ring's mount and bolt pattern; match the chain (SRAM Flattop if fitted); check chain length, tensioner, chainline, frame clearance, shifting and the fold.

### Gearing: 54T chainring x 10-36T cassette (analysed 20 Nov, updated 21 Nov 2026)
**Chainring reopened (owner, 29 Nov 2026): 54T or 46T, to be decided** (replaces the 21 Nov choice of 54T as final). The 10-36T 12-speed cassette stays. **Tyres: Continental Contact Urban 42-406 are fitted (owner, 29 Nov 2026), so the 42-406 columns are the current ones.** The 54-406 columns are for the old Schwalbe G-One. Rolling circumference is not published for every size: the Cateye table lists 40-406 at 1,490 mm, 47-406 at 1,515 mm and 50-406 at 1,565 mm and has no 54-406 row. I used about 1,590 mm for the 54-406 (extrapolated, estimate) and about 1,505 mm for a 42-406 (interpolated, estimate); both are good to roughly 1 percent. Cogs assumed to be 10-11-12-13-15-17-19-21-24-28-32-36 (SRAM XG-1270 10-36T layout).

| Cog | Gear inches old (54-406) | Gear inches now (42-406) | km/h at 90 rpm old | km/h at 90 rpm now |
|---|---|---|---|---|
| 10 | 108 | 102 | 46.4 | 43.9 |
| 12 | 90 | 85 | 38.6 | 36.6 |
| 15 | 72 | 68 | 30.9 | 29.3 |
| 17 | 63 | 60 | 27.3 | 25.8 |
| 21 | 51 | 49 | 22.1 | 20.9 |
| 24 | 45 | 42 | 19.3 | 18.3 |
| 28 | 38 | 36 | 16.6 | 15.7 |
| 36 | 30 | 28 | 12.9 | 12.2 |

- The narrower tyre makes every gear about 5 percent lower: the same pedalling is about 5 percent slower and about 5 percent easier. The range stays 360 percent, steps of 8-14 percent.
- Cruising at 20-30 km/h at 80-90 rpm sits on the 15-21T cogs, the middle of the cassette, with either tyre.
- Top gear is 102-108 in (44-46 km/h at 90 rpm), more than a city folder uses.
- Lowest gear is 28-30 in, about the same as 34x34 on a 700c road bike. Fine for a light bike and flat Singapore riding. Much taller than the T20 plan's 48T x 11-50T (about 19 in), so expect it to be hard with a child seat and a child on a ramp or bridge. The 42-406 tyre makes it about 1.6 in easier.
- A smaller ring would move the range: with the 42-406, 50T gives 26 in low and 94 in high, 48T gives 25 in and 91 in. Ring availability and chain clearance not checked.
- Check: the Force AXS rear derailleur must be the version marked for a 36T largest cog (older Force eTap AXS derailleurs were limited to 33T). Chain length must be set for the 10-36T range with the tensioner.

## 3. Brakes
| Part | Current | Plan | Status |
|---|---|---|---|
| Calipers, levers, hoses | Juin 4-piston hydraulic (likely JF401, flat mount), ~450-600g | Move this set to the mini velo (after its flat-bar conversion); fit the mini velo's Juin R1 hybrids with Extralite UltraLevers 3S (41g/pair, 22.2mm, short-pull) | Planned. Check mount type on the mini velo, hose length, pad compound |
| Rotors | Juin 160mm Centerlock x2 (likely RT01, 101g claimed) | Keep as is | Keep. Corrected 29 Nov: not 6-bolt. A 6-bolt rotor needs a ~20g adapter |

## 4. Wheels and tyres
| Part | Current | Candidates | Status |
|---|---|---|---|
| Wheelset | SMC 12-speed XDR carbon, RHET hubs, ~1,000-1,105g | None | Keep. Do not swap with the mini velo (axles, freehub, tyre clearance) |
| Tyres | Continental Contact Urban 42-406, 710g pair (maker/T20 figure, not weighed) | Replaced the Schwalbe G-One 54-406. Other sizes: `G_Line_Tyre_List.md` | **Fitted (owner, 29 Nov 2026)** |

## 5. Cockpit and seating
| Part | Current | Candidates | Status |
|---|---|---|---|
| Headset | Chris King | None | Keep |
| Handlebar | Stock, ~280-380g (est.) | **Chosen: Schmolke carbon 31.8mm, 65-105g, provided free.** Alternatives: Darimo 79-98g, Ridea HS3C 90g | Chosen. Saves ~175-315g. Check rider-weight limit and child-seat warranty |
| Grips | Ergon (model unknown), ~85-115g | ESI foam 50-60g/pair | Check which Ergon |
| Seatpost | Hexagon Ti, ~170-240g (est.) | TPW Ti 284g, H&H Ti 311-368g, WOOdman GT2 277-307g | Probably already lighter than all candidates: weigh. M size needs a longer post |
| Saddle | Fizik carbon, ~150-220g (est.) | Berk Lupina 75-104g; Tioga Spyder Stratum 124g | Weigh first |

## 6. Small parts
| Part | Current | Candidates | Status |
|---|---|---|---|
| Pedals | Stock, ~350-420g (est.) | **Chosen: a carbon pedal sold as WOOdman on Carousell, ~S$55** (look-alike; genuine WOOdman Ultralight Carbon is 168-186g). Others: H&H Ti 215g; Aerolite Ti Road 73g (clipless, future) | Chosen. Real weight, bearings and quick-release fit unverified |
| Dropout hanger | Unknown | Ti Parts Workshop GRP-21B 48g (135mm) / GRP-22B 54g (142x12), ~S$70-82 | Open, cheap. Confirm rear axle standard |
| Rear rack | None fitted | TPW Ti G Line rack 328g; lighter Ti/carbon rack ~135-227g (your earlier plan) | Later |
| Easy wheels, kickstand, blocks | Juin | None | Keep |

## 7. Weight and cost with the chosen upgrades (mid estimates)
| Step | Change | Weight after (est.) | Cost |
|---|---|---|---|
| Today | measured, rough scale reading (owner, 21 Nov) | ~10.0 kg | S$0 |
| Schmolke carbon bar | provided (-190g) | ~9.8 kg | free |
| Carbon pedals | look-alike WOOdman (-105g) | ~9.7 kg | ~S$55 |
| Ti stem | Chris Yeo (-265g) | ~9.45 kg | S$980 |
| Silverrock fork + triangle set | Chris Yeo (-830g) | ~8.6 kg | S$1,580 |
| Tyres | Continental Contact Urban 42-406 (fitted 29 Nov) (-100g) | **~8.5 kg** | ~S$140 (est.; 42-406 price not checked) |
| **Total** | | **~8.5 kg, about -1.5 kg** | **~S$2,755** |

The range is wide (about 8.0-9.0 kg) because the stock bar, pedals, stem, fork and tyres are still unweighed. Savings by cost (redone on the 10 kg baseline): the set is the best value (~S$1,900/kg saved), tyres ~S$1,400/kg, pedals ~S$500/kg, the Ti stem by far the worst (~S$3,700/kg, and it could save as little as ~150g). Overall ~S$1,850/kg. The M stem will also be taller and a little heavier than the S figures here. Possible later: Praxis Doon crank + M30 BB (~150-250g), lighter saddle (~50-100g). Not included: the M conversion's longer seatpost.

## 8. Open decisions and next steps
- [ ] You review the T20 tables and pick further candidates (crank, saddle, rack, etc.).
- [ ] Weigh the bike, and the pedals, fork, stem, seatpost and saddle (free, and settles most open rows).
- [ ] Confirm the Chris Yeo stems are size M and fit the Chris King headset.
- [ ] Decide whether the child seat goes on this bike (affects carbon stem choice; Ti stem chosen).
- [ ] Confirm the Silverrock set fits: 142x12 rear hub, flat-mount rear caliper, derailleur hanger, Juin rear block; fork flat mount, 100x12, 160mm rotors, 54mm tyres.
- [ ] Seatpost for the M conversion: the current Hexagon Ti post may be too short; get a quote if needed.
- [ ] Check the bike: fork, shifter/battery, tyre, rotor and cassette models. Weigh the stock bar and pedals when removed.
- [ ] Look-alike pedals: check the axle thread, QR fit and real weight on arrival.
- [ ] Test ride S and M before committing to the M conversion.
- [ ] Mini velo: measure brake mount type and tyre clearance before the brake swap.

## Chosen upgrades
| Part | Replacement | Price (S$) | Weight change (est.) | Status |
|---|---|---|---|---|
| Stem | Ti stem, Chris Yeo | 980 | -150 to -380g | Chosen |
| Fork + rear triangle | Silverrock carbon set, Chris Yeo | 1,580 | -680 to -990g | Chosen |
| Handlebar | Schmolke carbon 31.8mm | free (provided) | -130 to -250g | Chosen |
| Pedals | Carbon look-alike (WOOdman style), Carousell | ~55 | -30 to -180g | Chosen |
| Tyres x2 | Continental Contact Urban 42-406 (fitted 29 Nov) (355g each) | ~140 (est., 50-406 price; 42-406 not checked) | -40 to -165g | Fitted |
| **Total** | | **~2,755** | **about -1,000 to -2,000g (mid -1.5 kg)** | |
