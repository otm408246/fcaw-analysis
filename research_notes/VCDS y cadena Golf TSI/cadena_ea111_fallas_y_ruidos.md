# EA111 1.4 TSI (Golf Mk5/Mk6) timing chain failures and other abnormal engine noises — mechanical reference

Scope notes for the report writer:
- Car in question (coordinator update): Golf Mk6, model year 2013, 6-speed MANUAL; probably 160 hp twincharger (CAVD/CTHD), possibly 122 hp CAXA. DSG noises were therefore dropped and manual-gearbox noise sources added.
- Evidence labels used below: **[opened]** = I read the page or PDF; **[snippet]** = seen only in a search-result summary, page not opened or blocked (treat as weaker); **[forum]** = anecdotal owner report; **[not EA111]** = source is about another engine and is only used for method.
- Several forum pages returned 403 (Briskoda, AudiWorld, Honest John, vwwatercooled, JustAnswer, autohints). Their content is only quoted at snippet level.

---

## 1. How the EA111 1.4 TSI timing drive is built, and which parts were revised

### Takeaway
One toothed ("silent") chain runs from the crankshaft to both camshafts, tensioned by a hydraulic tensioner with only an internal spring for start-up, plus a separate oil-pump chain with a mechanical tensioner; the intake cam carries a vane-type adjuster. VW revised the chain, the camshaft adjuster (03C 109 088 B → E) and, in 2015, the whole chain/sprocket/guide set; repair kits 03C 198 229 B / C are the reference revisions.

### Cited Findings
- The 1.4 TSI EA111 was produced 2005–2015, covers at least 22 engine codes, and was replaced by the belt-driven EA211. — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Layout: metal-toothed silent chain; three sprockets (one crankshaft, two camshaft); hydraulic tensioner pressing on a plastic tensioner guide; a second guide; oil pressure holds the chain tense "whilst an internal spring guarantees minimum tension during the engine start-up phase". — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- "A second chain and a mechanical tensioner transmit motion from the crankshaft to drive the oil pump." — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Intake camshaft variator adjusts up to 20° of camshaft position (= up to 40° at the crank/valve events). The inlet sprocket (adjuster) bolt has a LEFT-HAND thread. — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF); same text in [PMM article, opened](https://pmmonline.co.uk/technical/ways-to-fix-timing-chain-rattle/)
- The chain is "in theory, maintenance-free if the engine is regularly serviced with quality lubricants. However, its inherent weak point is the original chain wearing and elongating." — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Tensioner design: the plunger is free-moving, with no ratchet/lock as on other designs; without oil pressure it does not tension the chain. — [Za Rulem (zr.ru) "8 problems of the 1.4 TSI CAXA", opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/) (trade magazine, not OEM)
- Camshaft adjuster revision: OE 03C 109 088 B (and F) superseded by 03C 109 088 E (febi 45084 / SWAG 30 94 5084). "The manufacturer expressly prescribes fitting the new version"; after fitting, update the engine ECU software and reset learned values. The adjuster is NOT included in the chain kit febi 40672. — [febi BGI-300633, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300633_D.PDF)
- febi's stated reason: "an inexactly manufactured camshaft adjuster, which results in premature chain wear" on 1.4 and 1.6 TFSI engines, giving rattling at cold start or while driving. — [febi BGI-300633, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300633_D.PDF)
- febi part numbers for the early-style set: timing chain kit febi 40672 (OE ref. 03C 109 158 A S1), chain febi 40390, chain tensioner febi 36484, adjuster febi 45084. — [febi ProTips 40672, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/PROTIPS40672_GB.PDF)
- Kit allocation by engine number (febi BGI 300903, 11/2024; engines listed: CAVA, CAVD, CAXA, CKMA, CMSB, CNWA, CTHA, CTHD, CTKA). The table itself only gives CAX_ engine-number ranges:

  | Engine number | Timing chain kit (febi / SWAG) | Oil-pump chain kit | Replace oil-pump drive? |
  |---|---|---|---|
  | CAX_001000 – CAX_011199 | 181349 / 33 10 8200 | — | No |
  | CAX_011200 – CAX_102045 | 184036 / 33 10 9258 | 178827 / 33 10 4707 | Yes |
  | from CAX_102046 | 184036 / 33 10 9258 | — | No |

  — [febi BGI 300903, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300903_D.PDF)
- The same febi bulletin says the manufacturer's chain diagnostic steps apply only if repair kits 03C 198 229 B or 03C 198 229 C have NOT already been fitted, so the service history must be checked first (Spanish text included in the PDF: "sólo deben aplicarse si no se ha instalado ningún kit de reparación con referencia 03C 198 229 B o 03C 198 229 C"). — [febi BGI 300903, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300903_D.PDF)
- Aftermarket listings give febi 184036 and Vaico V10-10010-BEK as equivalents of 03C 198 229 C. — [Autodoc/Winparts listings, snippet](https://www.winparts.co.uk/engine-parts-accessories/timing-and-belts/timing-chain/c1175/timing-chain-kit-184036-febi/p1634303.html)
- 2015 redesign: FAI's bulletin TB0034 states VW Group redeveloped the timing chain, the sprockets including the VVT hub, and the guide rails for the 1.4 FSI / 1.4 TSI / 1.6 FSI in 2015; the newer kit (FAI TCK87LVVT) can be retro-fitted in place of the earlier design. — [FAI TB0034, snippet (Issuu page had no body text; PDF mirror returned 503)](https://issuu.com/faiauto/docs/tb0034_tck87lvvt___tck87vvt)
- FAI installation advice: replace chain AND VVT hub together, never mix old and new-design parts; replace the oil control valve with the VVT hub. — [IAAF/FAI, snippet](https://iaaf.co.uk/news/fai-offers-timing-chain-kit-installation-advice)
- TPI cited on a forum: TPI 2009810/19 (dated 09.11.11) covers 160 PS engines up to engine number CAV 213442 and replaces adjuster 03C 109 088 B with 03C 109 088 E, 6–8 hours labour; TPI 2027916 also named with no detail. — [Scirocco Central thread, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- N205 solenoid (camshaft adjuster valve) part number quoted by the same owner: 03C 906 455 A; retaining bolt Torx T30, 10 Nm. — [Scirocco Central thread, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- motorreviewer calls it a "roller" chain; febi calls it a toothed silent chain. — [motorreviewer, opened](https://www.motorreviewer.com/engine.php?engine_id=6); contradicted by [febi FTEC138](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF) (febi, a parts manufacturer, is the better source)

### Inferences
- A model-year-2013 engine sits between two revisions: after the cam-adjuster change (088 E, TPI dated Nov 2011, engine-number break CAV 213442 for the 160 PS) and after the 2012 chain-quality fix (section 2), but before the 2015 redesigned chain/sprocket/guide set. So it likely left the factory with the improved adjuster and non-burred chain, but not with the final-design drive. Only the engine number and the service history (whether kit 03C 198 229 B/C was fitted) can confirm this.
- The febi engine-number table only lists CAX_ numbers. I found no equivalent published break for CAV_/CTH_ twincharger engines other than the forum-quoted CAV 213442 for the adjuster.

### Gaps
- VW SSP 359 / SSP 405 could not be retrieved; the layout description comes from febi's technical article, not from VW directly.
- No OEM document found stating what distinguishes kit 03C 198 229 B from C, nor production dates for the engine-number breaks.
- No source found for a revised tensioner part number or for the oil-pump chain revision details.

---

## 2. Root causes and typical mileage (including a 2013 build)

### Takeaway
VW itself attributed the problem to a supplier's worn stamping tools (out-of-tolerance link holes and burrs → abrasive wear → elongation); a ratchet-less tensioner and an imprecise early cam adjuster make it worse. Reported failure mileages range from under 100,000 km to about 130,000 km, and replacement chains fitted in 2013 have failed again, so a 2013 car at 13 years old is not exempt.

### Cited Findings
- VW's explanation (via Auto Bild): a supplier used stamping tools beyond their wear limit for a period, producing faulty chains; the chain stretches and can then jump. VW did not give exact production dates. — [Auto Bild, 01.06.2018, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- Detail of the defect: hole spacing in the links out of tolerance plus small burrs causing abrasive wear; VW put the number of bad chains in the "low hundreds" (April 2012) and the defect is "understood to have been corrected on post-2012 engines"; VW never identified affected production dates or engine codes. — [AustralianCar.Reviews, opened (secondary, citing Auto Bild April 2012)](https://www.australiancar.reviews/?p=47948)
- febi: "Worn tools used during production have left behind metal burrs on the chain links. This leads to premature wear on the chain." — [febi ProTips 40672, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/PROTIPS40672_GB.PDF)
- Mechanism of the noise: the tensioner "overcompensates" for the slack of the elongated chain; the length change may alter valve timing. — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Tensioner: free-moving plunger without oil pressure; chain can jump several teeth on cold starts when oil pressure builds late, or when a MANUAL car is parked in gear on a slope or pushed instead of using the handbrake. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)
- Owner theory: the tensioner loses its oil if the sump is drained completely at an oil change; the chain can then jump during cranking before pressure returns ("mostly happens after oil changes"). Prevention suggested: 5–10k service interval, prefill the filter. — [SEATCupra.net "Lucifer's guide", opened, forum/single source](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)
- Mileage data points:
  - "can stretch after about 60,000 miles" (~97,000 km). — [motorreviewer, opened](https://www.motorreviewer.com/engine.php?engine_id=6)
  - "sometimes well under 100,000 km". — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)
  - Golf Plus 1.4 TSI 2008, 130,000 km, cold-start metallic noise ~5 s, chain elongation (claim filed Oct 2023). — [OCU public complaint, opened](https://www.ocu.org/reclamar/lista-reclamaciones-publicas/presupuesto/CPTES01899363-06)
  - Jetta 1.4 TSI: chain replaced 2013, cam adjuster 2015, second chain needed by 2018 at 78,000 km total and nine years old. — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
  - Stretching "often as early as 60,000–100,000 km"; CTHD (revised, c. 2012/2013, reinforced pistons, improved tensioners) can still stretch, especially on LongLife intervals. — [autohints engine pages, snippet only (403)](https://www.autohints.com/engine/15564)
- VW's own website claimed the chain should last "up to 500,000 km". — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- Honest John's view that chain problems are "confined to the first generation of 1.4TSI engines in Golf Mk Vs, not Golf Mk VI". — [Honest John, snippet (403)](https://www.honestjohn.co.uk/askhj/answer/42945/has-volkswagen-admitted-that-there-is-a-fault-with-the-1-4-tsi-engine-); contradicted by Mk6-era cases above and by febi's bulletin listing CAVD/CTHD/CAXA

### Inferences
- For a 2013 car the manufacturing-defect explanation (burred chains before 2012) is less likely than ordinary wear: age (13 years in Dec 2026), oil-change history and short trips. The Auto Bild case shows a chain installed in 2013 lasting only about five years, so "late" parts are better but not durable for life.
- No source gives a statistically based mileage for 2013 builds. The practical range from the sources is roughly 60,000–130,000 km, with wide scatter.

### Gaps
- No primary data linking LongLife intervals, low oil level or short trips to failure rates; these are stated as contributing factors by aftermarket/enthusiast sources only.
- No source specifically tracking failure rates of 2012–2013 engines.

---

## 3. Symptoms, fault codes, and what an abnormal starter phase means

### Takeaway
The classic sign is a metallic rattle for a few seconds after a cold start that later becomes continuous; fault codes are cam/crank correlation types (P0016, P1340, P3008, P000A, P0341). An odd sound during cranking fits a chain slapping before oil pressure reaches the ratchet-less tensioner, but it can also be starter, ring gear or battery.

### Cited Findings
- febi: worn chain gives "a noticeable metallic noise ... after the engine starts and during operation"; codes that may be stored when the emissions lamp lights: P000A (intake cam adjustment too slow), P0016 (cam/crank incorrect allocation), P1340 (cam/crank incorrect allocation), P3008 (cam sensor signal out of tolerance). — [febi BGI 300903, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300903_D.PDF)
- Three distinguishable sounds described by a 160 PS owner: (1) sharp rapid ticking at top right of the engine for 2–3 s on cold start = early-type camshaft adjuster; (2) chain clatter during start and initial running = sticking hydraulic tensioner; (3) continuous chain clatter with lumpy running, engine light and cam/crank sync codes = stretched chain. — [Scirocco Central, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- CAXC case: cold-start rattle that got worse, louder rattle at switch-on, fault P0341; on opening, the old chain was loose, guides and pins worn, and it was "almost a link longer" than the new one. — [audi-sport.net thread, opened, forum](https://www.audi-sport.net/xf/threads/423921/)
- Rattle of 1–2 s on cold start is the warning sign; concern rises if it lasts beyond about 3 s or persists warm; later come check-engine light, rough running, power loss; P0016/P0017, sometimes P0011. — [skanyx (Spanish-language blog), opened](https://skanyx.com/es/blog/timing-chain-replacement-cost)
- Auto Bild: rattle after cold start lasting a few seconds; damaged cam adjusters or tensioners also produce noise. — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- After fitting a new kit the engine "will rattle on initial start-up for a few seconds until the fresh oil has circulated" (shows a short rattle is tied to an empty tensioner). — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Audi A1 CAXA starting/running fault cured by replacing a "quite stretched" chain and correcting timing. — [Audi Owners Club, snippet, forum](https://www.audiownersclub.com/forums/topic/24519-audi-a1-2011-14-tfsi-caxa-starting-running-issue/)
- Starter-side causes of noise while cranking: slow pinion disengagement from dirt/clutch dust ("pasting") gives increased noise; damaged pinion or worn/missing ring-gear teeth give grinding; a starter that stays engaged after the engine fires spins much faster than normal (whirr); misfire or kickback from wrong ignition/injection timing can destroy the freewheel. — [Hella Tech World, starter damage assessment, opened](https://www.hella.com/techworld/en/technical/car-electronics-and-electrics/starting-and-charging-system/starter-damage-assessment/)
- ZF: rattling/chattering from the flywheel/clutch area at start is often blamed on the dual-mass flywheel but is actually caused by a weak battery, high-resistance connections or a defective starter; cranking speed below about 300 rpm causes excessive DMF vibration. — [ZF Aftermarket service information, opened](https://aftermarket.zf.com/app/controller/ti/download/Binary/b3a61f70-1004-11ec-a2de-00505690da53.pdf)

### Inferences
- Hella's point that wrong valve timing causes kickback on the starter links the two topics: a chain that has jumped a tooth can make cranking itself sound uneven, on top of chain slap. This is my inference from the sources, not a statement in them.
- Cranking that suddenly sounds faster and "lighter" with a no-start would suggest lost compression (jumped chain, bent valves). No source retrieved states this for the EA111; treat as general mechanical reasoning.

### Gaps
- No source found describing the code "000022" for this engine (000022 is the VAG decimal form of P0016; not verified in a source here).
- No recording-based or OEM description of what cranking sounds like with a slack chain on this engine.

---

## 4. Risk of skipping or breaking, and urgency

### Takeaway
It is an interference engine: a jumped chain brings valves and pistons together. Sources agree a rattle that is getting longer or louder means stop driving and inspect; the cost difference is roughly 700–2,300 € for a chain job versus 3,000–6,000 € after a jump.

### Cited Findings
- A stretched chain changes cam timing so that valves and pistons can collide, typically requiring a rebuild or replacement engine. — [AustralianCar.Reviews, opened](https://www.australiancar.reviews/?p=47948)
- Wear grows until the tensioner runs out of travel, then valves can meet pistons; repair is expensive. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)
- "A jumped chain can cause engine damage, which greatly increases repair costs." — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- EA111 is an interference engine; estimated damage after a jump 3,000–6,000 €. — [skanyx, opened](https://skanyx.com/es/blog/timing-chain-replacement-cost)
- The CAXC owner stopped driving once the rattle worsened and advises replacing chain and tensioner as soon as a start-up rattle gets worse. — [audi-sport.net, opened, forum](https://www.audi-sport.net/xf/threads/423921/)
- Parking a manual car in gear on a slope, or push-starting, can make the chain jump because the tensioner has no lock. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)

### Inferences
- For this manual car, practical risk reduction until repair: use the handbrake rather than leaving it in gear on slopes, do not push- or tow-start, avoid repeated cranking if it will not start, and keep the oil level at maximum. These follow from the zr.ru tensioner description.

### Gaps
- No data on how often chains actually break (as opposed to jump) on this engine.

---

## 5. Mechanical checks without a scan tool

### Takeaway
The definitive mechanical checks are (a) whether the camshaft locking tool fits with the crank at TDC and (b) VW's chain-wear angle measurement (tool T10550) through the cam end covers. I found no published tensioner-extension limit in millimetres for the EA111.

### Cited Findings
- Static timing check: remove No.1 spark plug, find TDC with a dial gauge and adaptor, check the holes at the rear of the camshafts, insert the crankshaft locking pin, then fit the camshaft clamp at the rear of the cams. "If the camshaft clamp cannot be installed, the engine timing is incorrect." — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Tools listed: dial gauge and adaptor, camshaft clamp, camshaft and crankshaft counter-hold tools, tensioner locking pin, crankshaft locking pin (VW tool numbers are not given in the article). — [PMM/febi, opened](https://pmmonline.co.uk/technical/ways-to-fix-timing-chain-rattle/)
- Chain-wear measurement with minimal strip-down (Laser 6965, equivalent to VAG T10550/1, /2, /3): remove the cover plates at the camshaft ends, fit the exhaust-camshaft holding disc, mount an inclinometer on the crankshaft pulley, turn the crank clockwise to 40 Nm and zero, then anti-clockwise to 40 Nm and read the angle; that angle is the stretch and is compared with the manufacturer's limit. Access requires removing the right front wheel and wheel-arch liner. Engine codes listed include CAXA, CAVA, CAVB, CAVC, CAVD, CAVE, CTHA, CTHB, CTHC, CTHD, CTHE, CTKA, CDGA, CKMA, CMSB. — [Laser Tools 6965 instructions, opened](https://lasertools.toolconnection.co.uk/items/pdf/products/6965_Instructions.pdf)
- Direct comparison after removal: old chain nearly one link longer than new when hung side by side; worn guides and pins. — [audi-sport.net, opened, forum](https://www.audi-sport.net/xf/threads/423921/)
- Stethoscope localisation and tensioner-piston check, from a VW of America tech tip that covers 1.8/2.0 engines only: isolate a cold-start rattle with a stethoscope; if it comes from the upper timing cover the cam adjuster may not be locking; remove the plug in the timing cover, turn the engine until the tensioner piston is fully extended and count visible splines, seven or more = replace chain. — [VW TT 10-18-01, opened, NOT EA111](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf)
- Scan-tool proxy (covered by the other researcher): a new chain on a CAXC read about 6.1–6.3 on the intake cam value without rattle, so the owner did not treat the reading as conclusive; physical inspection confirmed it. — [audi-sport.net, opened, forum](https://www.audi-sport.net/xf/threads/423921/)
- Cam-adjuster solenoid check: exercising N205 by output test or pulsing it with 12 V reduced a 2–3 s ticking for some weeks on one car. — [Scirocco Central, opened, forum/single source](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)

### Inferences
- A sensible no-scan-tool sequence: oil level and condition; cold-start recording with the bonnet open; stethoscope on the timing cover (right side of engine) versus gearbox bellhousing versus turbo; then the TDC/cam-clamp fit test; then the T10550-type angle measurement or cover removal.

### Gaps
- The numeric limit for the T10550 angle and any tensioner-plunger extension limit for the EA111 were not found (the Laser document refers the user to manufacturer data).
- Whether the EA111 timing cover has an inspection plug like the EA888 was not confirmed; forum mentions of an "inspection port" were in EA888 threads.
- VW tool number T10171A was not confirmed in any opened source.

---

## 6. Official VW actions (bulletins, goodwill, class actions)

### Takeaway
Germany had a goodwill (Kulanz) policy announced in 2012 that VW later narrowed; TPIs exist for the camshaft adjuster. I found no recall or class action specific to the EA111 1.4 TSI chain in Australia, China, the US or Latin America.

### Cited Findings
- Germany 2012: VW admitted the chain defect and announced it would cover at least 50% of parts and labour even for cars older than six years, "for all EA111 TSI engines from the start and without mileage limit". By 2018 a VW spokesperson said that promise applied only to cars already out of warranty at the time. Auto Bild logged 435 new complaint cases on VW Group cars from the start of 2017. — [Auto Bild, 01.06.2018, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- Goodwill example: VW paid about two-thirds of roughly €4,000 for a 2013 chain replacement plus a 2015 cam adjuster; the second chain (~€1,600) in 2018 was not covered. — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- Workshop testers can read at least four values containing "Kettenlängung" (chain elongation); VW says they are used only on customer complaint. — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- TPI 2009810/19 (09.11.11) for the 160 PS adjuster; TPI 2027916 named without detail. — [Scirocco Central, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- Spain: VW España reportedly refunded the parts (950 €) to a Golf V TSI 140 CV owner after a complaint. — [Autofácil, snippet](https://www.autofacil.es/volkswagen-golfcaso-resuelto/)
- Spain 2023: VW España's reply to the OCU claim did not address cost sharing and declined mediation/arbitration. — [OCU, opened](https://www.ocu.org/reclamar/lista-reclamaciones-publicas/presupuesto/CPTES01899363-06)
- Australia: the Mk6 Golf recall list contains nothing on the 1.4 TSI chain; the site notes the 118TSI CAVD "may be affected" by stretched chains. — [AustralianCar.Reviews, opened](https://www.australiancar.reviews/?p=47948)
- Australia: owners refer to service campaign 24S4 (October 2010), an ECU update for a knock-sensor calibration issue on the 118TSI, related to piston failures, not the chain. — [vwwatercooled forum, snippet, forum](https://vwwatercooled.com.au/forums/f112/golf-118-tsi-engine-failures-service-campaign-24s4-44540-93.html)
- US timing-chain class action settlement (coverage to 10 years/100,000 miles) concerns EA888 1.8/2.0 engines, not the 1.4 TSI. — [Top Class Actions, snippet, NOT EA111](https://topclassactions.com/lawsuit-settlements/consumer-products/auto-news/870586-volkswagen-timing-chain-class-action-settlement-final-approval/)
- China: searches returned only unrelated 1.4 TSI recalls (fuel-rail bolts 2021; Beetle high-pressure pump cam 2015), none for the chain. — [Autohome news, snippet](https://www.autohome.com.cn/news/202107/1182407.html)

### Gaps
- No evidence found of any campaign, extended warranty or class action for the EA111 chain in Mexico or elsewhere in Latin America.
- TPI texts themselves were not obtained; numbers come from one forum thread.

---

## 7. Repair: parts, labour, cost, oil

### Takeaway
A proper repair is the full kit (chain, tensioner, guides, sprockets), usually with the revised cam adjuster, oil-pump chain where specified, water pump, seals, oil and coolant. European quotes run from about 700 € at an independent to 2,300 € at a dealer; I found no reliable EA111-specific price in Mexican pesos.

### Cited Findings
- Procedure and parts per febi: drain oil and coolant; remove auxiliary belt and water pump, crank pulley, timing cover and SUMP (for the oil-pump chain); fit new cam sprockets with new bolts, crank sprocket, guides, tensioner, chain; "replace or refit the oil pump drive chain and tensioner as required"; new timing-cover gasket, O-ring, crank seals, sealant on the sump, new crank pulley bolt, new water pump, fresh oil, filter and coolant. — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Torques: cam sprockets 40 Nm (inlet, left-hand thread) and 50 Nm (exhaust), then +90° after rotating the engine twice and rechecking timing; crank pulley bolt 150 Nm + 180°. — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Oil-pump chain: must be replaced on engines CAX_011200–CAX_102045, not on the other ranges. — [febi BGI 300903, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300903_D.PDF)
- Cam adjuster: fit the new version 03C 109 088 E, then ECU software update and reset of learned values. — [febi BGI-300633, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/BGIF300633_D.PDF)
- Dealer quote, Spain 2023: 2,321.11 € incl. VAT for a Golf Plus 1.4 TSI; includes two chains, guide rails, tensioners and several sprockets, about 30 parts. — [OCU, opened](https://www.ocu.org/reclamar/lista-reclamaciones-publicas/presupuesto/CPTES01899363-06)
- Spain, independent-level estimate for 1.2/1.4 TSI EA111: 700–1,400 € total (kit 300–450 €, labour 400–950 €); labour across TSI engines 5–15 h. — [skanyx, opened](https://skanyx.com/es/blog/timing-chain-replacement-cost)
- Germany: about 1,600 € for a chain replacement (2018). — [Auto Bild, opened](https://www.autobild.de/artikel/vw-steuerketten-kulanz-2892135.html)
- EU estimate 1,200–2,000 € (Octavia 1.4 TSI). — [au7o.io, snippet](https://au7o.io/es/known-issues/skoda-octavia)
- UK: about £1,200 at a dealer for chain and tensioner. — [SEATCupra.net post, snippet, forum](https://www.seatcupra.net/forums/goto/post?id=4540495)
- Labour: 6–8 h quoted in the TPI for adjuster replacement. — [Scirocco Central, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- Mexico, generic (not engine-specific) web guides: 3,000–6,000 MXN, 5,000–12,000 MXN, or 8,000–16,000 MXN for a compact car. — [saberactualizado, snippet](https://saberactualizado.com/negocios/cuanto-cuesta-cambiar-la-cadena-de-distribucion/); [onemarketing, snippet](https://onemarketing.es/cuanto-cobran-por-cambiar-la-cadena-de-distribucion-en-mexico/); [todosobreautos, snippet](https://www.todosobreautos.com/cadena-distribucion-que-es-cuando-cambiarla/)
- Mexico parts: MercadoLibre listings of 1.4 TSI chain kits at roughly 1,750–7,400 MXN. — [MercadoLibre listing, snippet](https://listado.mercadolibre.com.mx/kit-de-distribucion-1.4-tsi)
- Oil: 5W-30 or 5W-40, 3.8 L, 10,000-mile interval. — [motorreviewer, opened](https://www.motorreviewer.com/engine.php?engine_id=6). Owner advice: 5–10k interval with 0W-40. — [SEATCupra.net guide, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)

### Inferences
- The Mexican figures are low-quality content-farm numbers for generic engines; a TSI job that requires sump removal, water pump and locking tools will sit at or above the top of those ranges. Real quotes are needed.

### Gaps
- No US cost data: I found no US-market source for this engine.
- No source retrieved that states the VW 502 00 / 504 00 approval for this engine; the writer should not cite a spec from these notes.
- No reliable Latin American workshop quote specific to the EA111 1.4 TSI.

---

## 8. Other EA111 1.4 TSI noise sources and how to tell them apart (manual gearbox)

### Takeaway
The closest mimics of chain rattle are the camshaft adjuster (2–3 s tick, top of engine), the twincharger's supercharger clutch in the water pump (squeak or tick at low rpm under throttle), and the flywheel/clutch (rattle at idle that changes with the clutch pedal). Pressing the clutch pedal is the quickest discriminator for this car.

### Cited Findings
- Camshaft adjuster: sharp ticking at the top right of the engine for 2–3 s on cold start, intermittent, on a 160 PS built week 43/2009 used on 5-mile trips. — [Scirocco Central, opened, forum](https://sciroccocentral.co.uk/forum/viewtopic.php?p=97069)
- Supercharger magnetic clutch (twincharger only): the clutch is in the water pump assembly; squeak or ticking at low rpm with the supercharger struggling to engage; affected 2010–2011 builds; upgraded pump with modified clutch material standard from 2011 onward; one poster had it return after a replacement. — [SEATCupra.net guide and thread, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)
- Squealing when pressing the throttle at low revs, or loss of low-end power, points to the pump/clutch; the whole pump must be replaced. — [autohints/autoscore engine pages, snippet](https://autoscore.pro/engine/1.4-tsi-twincharged-ea111)
- Water pump impeller suggested as a cause of ticking; replace with the chain tensioner. — [SEATCupra.net thread, opened, forum/single reply](https://www.seatcupra.net/forums/goto/post?id=4706460)
- Pistons (CAVD and early engines): cracking between the rings, damaging rings and bores; symptoms lumpy idle, stutter, misfire, oil consumption; revised pistons from 2012, standard on CTHE/CTHF. — [SEATCupra.net guide, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)
- Pistons on CAXA: detonation on low-octane fuel or non-standard ECU maps breaks ring lands; reinforced pistons were produced. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)
- Injectors and coils: early injectors dripped and had a narrow spray; a faulty 2010 coil-pack batch; misfires in the 90TSI/118TSI "may be due to problems with the injectors". — [SEATCupra.net guide, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/); [AustralianCar.Reviews, opened](https://www.australiancar.reviews/?p=47948)
- Turbo wastegate: shaft-bushing wear lets the valve stick, boost control is lost, check-engine light and poor running. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/). "Poor acceleration, often caused by a wastegate problem". — [motorreviewer, opened](https://www.motorreviewer.com/engine.php?engine_id=6)
- Wastegate rod rattle test (holding the rod with a finger or tool stops the noise; grease or clips cure it) comes from 1.5 TSI and non-VW sources. — [SEATCupra.net 1.5 TSI thread, snippet, NOT EA111](https://www.seatcupra.net/forums/threads/the-dreaded-turbo-actuator-rattle-1-5tsi.473718/post-5074156)
- Flywheel/clutch on a 1.4 TSI manual: very noisy diesel-like rattle at cold idle that stops when the clutch pedal is pressed and returns when released; dealer blamed the dual-mass flywheel; replies note not all 1.4s have a DMF (depends on PR codes) and also suggest the release bearing. — [Briskoda thread, snippet (403), forum](https://www.briskoda.net/forums/topic/323951-erattic-window-noisy-engine/)
- DMF-area noises at start, driving and switch-off are often caused by peripherals: weak battery, bad earths, defective starter (cranking below ~300 rpm), or misfire/mixture faults that give "rattling or bucking during acceleration when under high engine load". — [ZF Aftermarket, opened](https://aftermarket.zf.com/app/controller/ti/download/Binary/b3a61f70-1004-11ec-a2de-00505690da53.pdf)
- Starter/ring gear: see section 3. — [Hella, opened](https://www.hella.com/techworld/en/technical/car-electronics-and-electrics/starting-and-charging-system/starter-damage-assessment/)
- Exhaust flexi: can look normal at rest and visibly separate under load. — [SEATCupra.net post, snippet, forum, engine not confirmed](https://www.seatcupra.net/forums/goto/post?id=2358438)
- PCV: restrictive breather; high crankcase pressure pushes oil past the turbo seals; revised breather on CTHE from 2012. — [SEATCupra.net guide, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)
- Intercooler (water-cooled) and turbo coolant-pipe leaks: coolant can seep unseen into the intake or evaporate on hot parts. — [zr.ru, opened](https://www.zr.ru/content/articles/934470-8-problem-dvigatelya-1.4-tsi-se/)
- Radiator: plastic end tanks separate from the core at about three years, causing leaks. — [SEATCupra.net guide, opened, forum](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)

### Inferences (differential table, built from the findings above)
| Noise | When | Where | Discriminator |
|---|---|---|---|
| Chain/tensioner | 1–5 s after cold start, later continuous | Timing cover, right side of engine | Independent of clutch pedal; cam/crank codes |
| Cam adjuster | 2–3 s sharp tick, cold | Top right of engine | Stethoscope on upper cover |
| Supercharger clutch (twincharger) | Low rpm when throttle applied | Water pump, belt side | Follows supercharger engagement, not cold start |
| DMF / release bearing | Idle, start and stop | Bellhousing | Changes when clutch pedal pressed |
| Starter / ring gear | Only while cranking or just after | Starter, gearbox side | Stops once starter disengages |
| Misfire (coil, injector, piston) | Under load | Engine, exhaust note | Flashing lamp, stutter, oil use |
| Wastegate | Light throttle, overrun | Turbo | Holding the rod changes it |

### Gaps
- No EA111-specific source found for cracked exhaust manifolds, engine-mount noise, or diverter-valve flutter.
- Whether a 2013 Golf 1.4 TSI manual has a DMF was not confirmed (forum says it depends on PR code).

---

## 9. The "glu glu glu" gurgling when accelerating

### Takeaway
A liquid gurgle that follows engine revs is most often air in the cooling system heard at the heater core behind the dashboard, usually because coolant is low; on this engine the known coolant-loss routes are the water pump (with supercharger clutch on the twincharger), radiator end tanks, the water-cooled intercooler and turbo coolant pipes. I found no 1.4 TSI-specific owner thread or bulletin for this exact symptom.

### Cited Findings
- Gurgling behind the dash described by owners as air in the coolant or heater matrix, which can make the pump cavitate; one traced it to the heater circuit auxiliary pump. — [SEATCupra.net posts, snippet, forum](https://www.seatcupra.net/forums/goto/post?id=5093734)
- Golf sloshing-water sound: low coolant, air in the system, or a blocked A/C evaporator condensate drain; a weak expansion-tank cap can admit air. — [wheelsjoint, snippet (403)](https://www.wheelsjoint.com/volkswagen-golf-makes-sloshing-water-sound-causes-and-how-to-fix-it/)
- Gurgling read as an airlock that pressurises the system and pushes coolant past the header-tank cap. — [Honest John, snippet](https://honestjohn.co.uk/askhj/answer/15949/passat-imperfect)
- Bleeding on the CAXA/CAXB/CAXC: fill conventionally, then run the "additional cooling pump" via engine-ECU actuator test at a specified rpm for a specified time (values hidden in demo). — [vis4vag, opened](https://diagnostics.vis4vag.com/en/engines/petrol/1-4-90-92-kw-tsi-caxa-caxb-caxc/engine-cooling-bleeding-deaeration)
- Modern VAG systems often need vacuum filling and a tester-run bleed routine; a poor bleed leaves the pump partly airlocked. — [Snap-on technical focus, snippet, general VAG](https://www.snapon.com/EN/UK/Diagnostics/News-Centre/technical-focus/mastering-coolant-bleeds-on-modern-VAG-cooling-systems)
- Coolant-loss routes on this engine: intercooler and turbo coolant pipes (zr.ru), radiator end tanks (SEATCupra guide) — see section 8.
- A burble that is exhaust rather than liquid: misfire or mixture faults give "rattling or bucking during acceleration when under high engine load". — [ZF Aftermarket, opened](https://aftermarket.zf.com/app/controller/ti/download/Binary/b3a61f70-1004-11ec-a2de-00505690da53.pdf)

### Inferences
- Confirmation order: (1) coolant level cold, against MIN/MAX; (2) is the sound inside the cabin behind the dash (coolant/heater) or from the engine bay/exhaust (misfire, exhaust leak, boost leak); (3) look for pink/white dried coolant at the water pump, radiator ends, turbo pipes; (4) bleed properly; (5) if the level keeps dropping with no external leak, pressure test and a chemical CO2 block test for head gasket, and check the intercooler. Steps 4–5 are standard practice; I did not retrieve a VW-specific source for the block test.
- Because the chain job on this engine includes removing the water pump and draining coolant, a gurgle after any previous chain or pump work would point to an incomplete bleed.

### Gaps
- No Spanish-language or Latin American forum thread found describing "glu glu" on a 1.4 TSI.
- The Hella coolant-pump leak sheet found is for the CZCA (EA211) Scirocco and was not used.
- No data on head-gasket failure frequency on the EA111 1.4 TSI.

---

## 10. Ruling out the EA211

### Takeaway
A 2013 Golf Mk6 1.4 TSI is an EA111 with a chain; belt-drive advice for the Mk7 (EA211) does not apply.

### Cited Findings
- EA111 1.4 TSI built 2005–2015, then replaced by "the current belt-driven EA211 series". — [febi FTEC138, opened](https://cdn.partsfinder.bilsteingroup.com/pf-document/FTEC138_GB.PDF)
- Laser's chain-wear tool lists Golf 2007–2016 1.4 with the CAX/CAV/CTH codes. — [Laser 6965, opened](https://lasertools.toolconnection.co.uk/items/pdf/products/6965_Instructions.pdf)

### Gaps
- Exact engine code of the user's car is unknown; it is stamped on the block and printed on the data sticker (spare-wheel well / service book).
