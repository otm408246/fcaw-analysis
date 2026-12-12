# Diagnosing timing-chain stretch, cam adjuster and abnormal noises with VCDS on the VW EA111 1.4 TSI (CAXA / BMY / BLG / CAVD / CTHD) — Golf Mk5/Mk6

Scope note for the report writer. Car per coordinator update: Golf Mk6, model year 2013, 6-speed manual, most likely 160 hp twincharger (CTHD/CAVD), possibly 122 hp CAXA; ECU Bosch MED17.5.5. DSG checks skipped.
Access note: several of the best forum pages (Briskoda, drive2.ru, volkswagenforum.co.uk, forum.obdeleven.com, motor-talk.de, mhhauto) returned HTTP 403/402/406 to direct fetch. Facts taken from them come from search-engine result extracts and are tagged **[snippet only]**; everything else was read directly. Engine applicability is tagged on every figure. Legend: **[1.4 EA111]** = stated for CAXA/CAVD/CAVA/BMY etc.; **[other engine]** = EA888 1.8/2.0 TSI, EA113 2.0 TFSI, VR6, 2.5 R5, etc.; **[generic]** = Ross-Tech standardized group list (not engine-specific).

---

## 1. Which measuring blocks / advanced measuring values show camshaft timing on the EA111 1.4 TSI? (incl. KWP groups vs UDS names on a 2013 MED17.5.5)

### Takeaway
The standardized VAG petrol groups are 091 (intake cam adjustment: rpm, N205 duty %, specified °KW, actual °KW), 093 (cam adaptation = "phase position" bank 1 intake, °KW) and 094 (adjuster short-trip test); VW's own naming for the same values is "IDE00182 / MVB 93/3 Camshaft adaptation intake bank 1, phase position", "IDE00178 / MVB 91/3 … specified value", "IDE00179 / MVB 91/4 … actual value" — but that official text is for EA888 1.8/2.0. On the EA111 1.4 TSI the evidence is contradictory: published auto-scans show the Golf-platform MED17.5.5 ECUs (03C 906 016 xx CAXA; 03C 906 027 xx CAV) use classic `.clb` label files (i.e., numbered groups, no ASAM/UDS dataset), yet several owners report group 093 on the 1.4 is either missing, or shows a single large number (~100–118°) rather than a near-zero adaptation, while others (Tiguan CAXA/CAVA) read a near-zero value by picking the parameter by name in "Advanced Measuring Values". The owner must therefore try both routes and sanity-check what the field actually is.

### Cited Findings
**Standardized group definitions [generic — Ross-Tech list for all VAG petrol ECUs, not 1.4-specific]**
- Group 090 variants: "Camshaft adjustment Intake" (rpm; ON/OFF status bank 1/2; adjustment °KW) or "Continuous camshaft adjustment Exhaust Bank 1" (rpm; duty cycle %; specified °KW; actual °KW). — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)
- Group 091 "Continuous camshaft adjustment, Intake Bank 1": field 1 rpm [1/min]; field 2 duty cycle [%]; field 3 adjustment specified [°KW]; field 4 adjustment actual [°KW]. (Non-continuous variant: rpm; load; adjustment %; ON/OFF.) Group 092 = same for bank 2 (not present on a 4-cyl). — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)
- Group 093 "Camshaft adaption values": 2-bank variant = rpm; load; phase position bank 1 [°KW]; phase position bank 2 [°KW]. "Continuous" variant = phase position intake B1, intake B2, exhaust B1, exhaust B2 [°KW]. Footnotes: value = "deviation from the correct position (shift of camshaft position sensor on shaft), 0 = position OK"; "the phase position is displayed only when phase adaptation has been successfully concluded". — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)
- Group 094 "Intake camshaft tests (short trip)": continuous variant = rpm; phase position intake [°KW]; test result bank 1; test result bank 2. Result texts: "Test ON", "Test OFF", "Syst. OK", "Syst. Not OK". Group 096 = same for exhaust (EA111 1.4 has intake-only adjustment). — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)

**Official VW naming of the values (ODIS IDE numbers ↔ MVB) [other engine: EA888 1.8/2.0, engine codes CPKA, CPRA, CPPA, CPLA, CCTA, CBFA, DGUA, CCTB, CZRA; VW of America Tech Tip 10-18-01TT, 19 Oct 2018]**
- "Check IDE00182 or MVB 93/3 Camshaft adaptation intake bank 1, phase position at idle. The timing should show 0° +/-5°. Also check IDE00178 or MVB 91/3 Camshaft adjustment intake bank 1, specified value and IDE00179 or MVB 91/4 Camshaft adjustment intake bank 1, actual value. Specified and actual should match at idle within 0.5°." (Exhaust equivalents: IDE00184 phase position, IDE00174 specified, IDE00175 actual.) — [VW Tech Tip 10-18-01TT, NHTSA copy](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf)

**What the 1.4 TSI hardware does (so the fields can be interpreted) [1.4 EA111 twincharger — VW Self-Study Programme 359]**
- Continuous inlet-camshaft vane adjuster, "adjustment range is a maximum 40° crank angle"; inlet-only. Hall sender G40 "scans four teeth cast on the inlet camshaft"; with G28 it is used "to recognise the ignition TDC of the first cylinder and the position of the inlet camshaft … and for adjusting the camshaft". If N205 fails "the inlet camshaft is held in the 'late' position. A loss in torque results." If G40 fails the engine keeps running but cannot be restarted and the cam is held late; if G28 fails the engine stops. ECU named in SSP: Bosch Motronic MED 9.5.10 (early BMY/BLG). — [VW SSP 359, 1.4l TSI Engine with Dual-charging](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)

**Which protocol / label file the Golf-platform 1.4 TSI ECUs use (auto-scan evidence) [1.4 EA111]**
- 2010 Scirocco 1.4 TSI CAVD, manual: `Address 01: Engine (CAV) Labels: 03C-906-027-CAV.clb; Part No SW: 03C 906 027 AT HW: 03C 906 027 F; Component: MED17.5.5 G 5859; Coding: 0000072`; no "ASAM Dataset" line. — [Scirocco Central thread t=29323](https://www.sciroccocentral.co.uk/forum/viewtopic.php?t=29323)
- 2011 Golf Plus, Engine (CAV): `Labels: 03C-906-027-CAV.clb; SW 03C 906 027 BB; HW 03C 907 309 B; MED17.5.5 … 9257; Coding 0000077`; no ASAM dataset/ROD line. — [vagcode.info log 331](https://vagcode.info/en/brands/volkswagen/golf/521/log-331.html)
- Golf Plus 09/2010 CAXA: `03C 906 016 AJ, HW 03C 907 309 A, MED17.5.5 G 6711, Coding 0000077, label 03C-906-016-CAX.clb`. — [dieselschrauber t=27232](https://community.dieselschrauber.org/en/viewtopic.php?t=27232)
- Golf 6 2011 CAXA: `Labels 03C-906-016-CAX.clb; SW 03C 906 016 BM; HW 03C 907 309 A; MED17.5.5 01 9325; Coding 0000072`. — [vwts.ru topic 240256](https://vwts.ru/forum/topic/240256/)
- A Golf Mk6 1.4 (2012) scan on drive2 is indexed under the same `03C-906-016-CAX` label **[snippet only]**. — [drive2.ru/l/8533029](https://www.drive2.ru/l/8533029/)
- 2007 Touran 1.4 TSI twincharger: `03C 906 032 F, MED17.5.1`; Ross-Tech distributor refers to "MWB 230" basic setting → numbered groups in use. — [Ross-Tech forum thread 40665](https://forums.ross-tech.com/index.php?threads/40665/)
- For contrast, a UDS engine ECU shows an explicit line such as `ASAM Dataset: EV_ECM18TFS0208V0906264F 001004` (2016 Golf) **[snippet only]**. — [Ross-Tech forum thread 7382](https://forums.ross-tech.com/index.php?threads/7382/)

**Is group 093 usable on the 1.4 TSI? — conflicting owner reports [1.4 EA111]**
- Russian how-to for CAXA 122 hp: "the usual group 093 measurement … works only on the 1.4 150 hp, 1.8 and 2.0"; on CAXA use Engine electronics → measuring-value selection ("Выбор измерения величин") → parameter **"Camshaft adaptation intake bank 1: phase position"**, read in degrees. Readers complained the name was missing in their VCDS (e.g. 2012 Golf 1.4 CAXA with VCDS 19.6); one commenter said the Russian-labelled field carries code 00182. — [avtopol-msk.ru](http://www.avtopol-msk.ru/kak-proverit-sostoyanie-cepi-grm-na-1-4-tsi.html)
- Spanish copy of that method: parameter "Adaptación árbol de levas admisión banco 1: posición de fase", code 00182; group 093 "solo funciona en 1.4 150cv, 1.8 y 2.0". User "movial" (Altea XL 1.4 TSI 125 hp CAXC, 2010, 103,000 km, VCDS 12.12) could not reach the field at all; nobody in the thread confirmed the method on a CAXA/CAXC. — [Forocoches thread 9522492](https://forocoches.com/foro/showthread.php?t=9522492)
- motor-talk user: the check "goes via Messwertblock 93 … exactly THIS channel the CAXA does not have" (he had seen it on the 2.0 TSI) **[snippet only]**. — [motor-talk t6132906 p.7](https://www.motor-talk.de/forum/welche-baujahre-genau-sind-von-dem-steuerketten-drama-betroffen-t6132906.html?page=7)
- Golf Plus CAXA owner: "on the contrary, group 093 is open and the parameters as in the video are inactive. 093 shows 100.08" **[snippet only]**. — [vw-golfclub.ru archive t-44745 p.9](http://vw-golfclub.ru/forum/archive/index.php/t-44745-p-9.html)
- OBDeleven forum: a **2013 1.4 TSI 160 hp** owner reports channel "093 – Camshaft adjustment adaptation" shows nothing except "Phase position bank 1 intake" = **116.68°**; another poster saw ~**118°** on a 2008 Golf Mk5 1.4 TSI and wondered whether it is a different channel; thread unresolved **[snippet only]**. — [forum.obdeleven.com thread 12997](https://forum.obdeleven.com/thread/12997/093-camshaft-adjustment-adaptation)
- 2013 Tiguan CAXA owner with a VCDS clone could not find the channel; he was told "no channel with that name exists" in the Russian UI and to use the English version; a **CAVA (1.4 TSI 150 hp twincharger)** owner reads it under engine → additional (advanced) measurements → "адаптация распредвала впуск 1" = **−2.16**. — [avtoadapter.ru t=3138](https://avtoadapter.ru/forum/viewtopic.php?t=3138)
- Octavia Mk2 owner: "the 93rd group really is an indirect measurement — relative to the initial value" **[snippet only]**; a drive2 Octavia A5 1.4 blog: "group 93 gives everyone different phase deviations and they are rather indirect"; no documented replace-at limit found **[snippet only]**. — [drive2.ru/l/2580656](https://www.drive2.ru/l/2580656/), [drive2.ru/l/7332805](https://www.drive2.ru/l/7332805/)
- CarPort forum, Golf V 2008 CAXA with P0016: a member "thinks" these blocks can't be read on a normal TSI (unverified opinion); another notes measuring blocks depend on ECU software and "are no longer listed in the repair documentation". — [CarPort forum topic 2221](https://forum.carport-diagnose.de/topic/2221-pr%C3%BCfen-der-steuerkette-mit-gef%C3%BChrter-fehlersuche/)

**VCDS mechanics for picking values**
- "Advanced Measuring Blocks/Values" is available when a label file exists for the module; you pick up to 12 values from up to 12 different groups from a selection dialog by their text names; has [Log] and [Turbo]. — [Ross-Tech tour: adv-meas-blocks](https://www.ross-tech.com/vag-com/tour/adv-meas-blocks.html)

### Inferences
- **Answer to the coordinator's 2013-ECU question:** every Golf-platform (PQ35) 1.4 TSI MED17.5.5 scan found — CAXA 2010–2012 and CAV 2010–2011 — uses a `.clb` label file and shows no ASAM dataset, which is the signature of a KWP2000-on-CAN ECU with numbered groups, not UDS. A 2013 Golf Mk6 (end of the same generation, same ECU family, same part-number roots 03C 906 016/027) is therefore most likely accessed by **classic groups 001–2xx**; I did not find a 2013 Golf Mk6 CTHD scan to prove it. How to tell in 30 s: in the VCDS auto-scan, an `ASAM Dataset: EV_ECM…` line under Address 01 = UDS (select by name only); a `Labels: 03C-906-0xx-….clb` line with no ASAM line = classic groups (both [Meas. Blocks – 08] by number and [Adv. Meas. Values] by name work).
- **Parameter names to look for, both cases:**
  - Classic groups (KWP): 091 → "Camshaft adjustment intake bank 1: duty cycle / specified / actual"; 093 → "Phase position bank 1 intake" (a.k.a. "Camshaft adaptation intake bank 1: phase position"); 094 (Basic Settings) → adjuster test.
  - UDS / name list: "Camshaft adaptation intake bank 1: phase position" (IDE00182); "Camshaft adjustment intake bank 1: specified value" (IDE00178); "Camshaft adjustment intake bank 1: actual value" (IDE00179). Spanish VCDS: "Adaptación árbol de levas admisión banco 1: posición de fase". Russian: "адаптация распредвала впуск (банк) 1: положение фазы". IDE numbers are confirmed by VW only for EA888; the 00182 code on a CAXA is single-source (avtopol/Forocoches comments).
- The 100–118° readings in "093" on 1.4 TSI cars cannot be a deviation-from-nominal (the adjuster's whole range is 40 °KW). Most plausible: on these EA111 ECUs that field is an absolute cam reference angle/edge position, or mis-labelled. **This means the popular "0 to −3/−5 °" rule cannot be applied blindly to a 1.4 TSI — first check whether the value shown is near zero or ~100+.** If it is ~100+, the only use is trend comparison on the same car (and before/after a chain job); no source gives a nominal for it.
- Whether a near-zero adaptation value is available appears to vary by ECU software/label (Tiguan CAXA/CAVA: yes by name; some Golf/Altea CAXA/CAXC: not found).

### Gaps
- No Ross-Tech-published label listing for 03C-906-016-CAX.clb / 03C-906-027-CAV.clb was found, so the exact field text of groups 090–094 on these ECUs is unverified; the Briskoda threads that probably contain it (topics 432610, 525530) were not readable.
- No 2013 Golf Mk6 CTHD auto-scan found; CTHD label-file name unconfirmed.
- No authoritative explanation of the ~100–118° value in group 093 on the 1.4 TSI.

---

## 2. Reference values and limits for the phase-position value (all figures collected, with engine and source)

### Takeaway
There is **no official VW °KW limit for the EA111 1.4 TSI** in anything found; VW's prescribed check on this engine is physical (guided function "Steuerkette prüfen" with special tool T10550). The only 1.4-specific figures are forum/blog rules of thumb: "0 to −2 OK, −3 = replace" (Russian blog, CAXA), "0 to −4 acceptable, −6 = borrowed time" (UK forum, 1.4 TSI), and one CAVA reading of −2.16 with no verdict. The only *official* number (0° ± 5° at idle, and specified = actual within 0.5°) is a VW of America Tech Tip for EA888 1.8/2.0.

### Cited Findings
| Figure | Engine it was stated for | Source quality | Source |
|---|---|---|---|
| 0 to −2° "can be driven"; **−3° = chain needs replacement** | **1.4 TSI CAXA 122 hp** (param by name) | single author's practice, no VW source | [avtopol-msk.ru](http://www.avtopol-msk.ru/kak-proverit-sostoyanie-cepi-grm-na-1-4-tsi.html); copied in [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492) (unconfirmed by any user there) |
| "should be no more than 3 degrees at idle" for "Camshaft adaptation intake bank1: phase position" | 1.4 TSI CAXA context | **[snippet only]**, exact post not located (surfaced with the CAXA chain threads) | [drive2 CAXA chain thread](https://www.drive2.ru/b/528222154609658386/) |
| "acceptable range … 0 to −4 KW"; "when you start seeing −6 KW or higher, the chain is on borrowed time" | **1.4 TSI** owner thread | forum, **[snippet only]** (page paywalled) | [volkswagenforum.co.uk thread 47999](https://www.volkswagenforum.co.uk/threads/1-4-tsi-timing-chain-still-rattling.47999/) |
| "once you get closer to 6° of adjustment consider doing the chain/tensioner" | 1.4 TSI owner on OBDeleven forum | forum, **[snippet only]** | [OBDeleven thread 7632](https://forum.obdeleven.com/thread/7632/checking-timing-chain-deviation) |
| "cars are driven with −4 to −6°, but this is a lottery" | not stated (TSI chain threads) | forum, **[snippet only]** | [Briskoda topic 432610](https://www.briskoda.net/forums/topic/432610-timing-chain-vcds-measurement/) |
| Normal −1° to +1°; fault (P0016) threshold > ±3° warm idle | "1.4/2.0 TSI" (workshop marketing blog, unsourced) | low | [kfz-dietrich blog P0016/P0017](https://kfz-dietrich.com/blog/fehlercode-p0017-vs-p0016-korrelations-fehler/) |
| Deviation > 3–5 °KW / > ±4–5° critical | EA888 (blog says for 1.4 TSI "only a chain-length check") | low | [kfz-dietrich blog Steuerkette prüfen](https://kfz-dietrich.com/blog/steuerkette-tauschen-werkstatt-vag-motoren/) |
| **0° ± 5° at idle** (IDE00182 / MVB 93/3); specified vs actual (MVB 91/3, 91/4) within **0.5°** at idle | **EA888 1.8/2.0** (CCTA, CBFA, CPLA…) | **official VW Tech Tip** | [VW 10-18-01TT](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf) |
| Tensioner: "seven or more splines visible → chain must be replaced" | EA888 1.8/2.0 (has inspection plug; **EA111 1.4 has none**) | official VW Tech Tip | [VW 10-18-01TT](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf) |
| Max allowed −3 (= "3 teeth or more visible on the tensioner") | 1.8 / 2.0 TSI | forum **[snippet only]** | [Mofler / clubseatexeo](https://mofler.com/clubseatexeo/foro/t/29481-cadena-distribucion-tsi) |
| 0° ideal; noises from −4°; "from −8 °KW Audi speaks of elongation" | Audi S3 2.0 TFSI (EA113) | forum **[snippet only]** | [a3quattro.de thread 6982](http://www.a3quattro.de/index.php?page=Thread&threadID=6982) |
| "0 ± 6" at idle (Bentley manual quote); "within 6° of zero" rule | Audi V6/2.7T etc. | forum **[snippet only]** | [Audizine 647034](https://www.audizine.com/threads/cam-timing-vcds-vagcom-block-90-93.647034/) |
| "0–3° OK, 4° prepare, 5° do it" | engine not verified (appeared in Mk5 GTI / Golf MkV threads → probably 2.0 TFSI/TSI) | forum **[snippet only]** | [mk5golfgti.co.uk topic 129446](https://www.mk5golfgti.co.uk/forum/index.php?topic=129446.0) |
| "close to/beyond −4 to +4° → stretched beyond spec or jumped a tooth"; "lower than −5 … means stretched" | CPLA 2.0 TSI Gen3 / mixed | forum **[snippet only]** | [VWVortex CPLA thread](https://www.vwvortex.com/threads/use-vcds-to-check-for-timing-chain-stretch-cpla-engine.9285465/) |
| "more negative than −5.0° is a strong indicator" | 2015–16 Jetta 1.4 TSI = **EA211 belt engine — exclude** | parts-seller SEO page | [go-parts P0016 Jetta](https://www.go-parts.com/garage/obd-p0016-volkswagen-jetta-2015-2016) |
| "0 to −2.5° factory spec / like new" | Audi (unsourced blog) | low | [europarts360](https://europarts360.com/blogs/guide/audi-timing-chain-failure-early-warning-signs-replacement-costs) |
| ±5.0° tolerance for group 090 specified/actual; chain via blocks 208/209 | 3.2 VR6 only | forum | [TT Forum VR6 chain how-to](https://www.ttforum.co.uk/threads/detecting-3-2l-vr6-chain-stretch-with-vcds.1836951/) |
| One tooth = 7.826° (360°/46 teeth) → ~¾ link ≈ 5.9° | community estimate, engine not verified | forum **[snippet only]** | [OBDeleven thread 7632](https://forum.obdeleven.com/thread/7632/checking-timing-chain-deviation) |

**Sign convention**
- Block 093 = "deviation of the adapted angle from the engine-spec setpoint (>0 too advanced, <0 too retarded)" [other engines; forum] **[snippet only]**. — [Audizine 513474](https://www.audizine.com/forum/showthread.php/513474-Block-93-cam-phase-position-question)
- avtopol claims "plus sign = mechanical tensioner fitted, minus sign = hydraulic tensioner" [1.4 CAXA; single source, no corroboration]. — [avtopol-msk.ru](http://www.avtopol-msk.ru/kak-proverit-sostoyanie-cepi-grm-na-1-4-tsi.html)
- A 1.4 TSI owner ~30,000 km after new chain + tensioner read about **+0.3** and says the value can run "from negative (−4 … −0.0) over 0 to positive" **[snippet only]**. — [volkswagenforum.co.uk thread 47999](https://www.volkswagenforum.co.uk/threads/1-4-tsi-timing-chain-still-rattling.47999/)
- EA888 owners: many cars are slightly negative even right after a chain job **[snippet only]**. — [Audizine 805102 p.13](https://www.audizine.com/forum/showthread.php/805102-Results-of-measuring-timing-chain-stretch-via-cam-phaser-adaptation/page13)

**Official VW method / TPIs for EA111**
- Golf V 2008 CAXA with static P0016: the VW route quoted is "Eigene Prüfung / Antrieb / 01 → Steuerkette prüfen" under engine-electronics functions, performed **with special tool T10550** (a mechanical elongation gauge), not a measuring-block limit. — [CarPort forum topic 2221](https://forum.carport-diagnose.de/topic/2221-pr%C3%BCfen-der-steuerkette-mit-gef%C3%BChrter-fehlersuche/)
- Tool/TPI list from a Russian diagnostics forum: T10550 for EA111 1.2 CBZA and **1.4 CAXA**; T30121 and "TPI2036187/3 / TPI2026741" for EA111 1.2 CBZB; EA888 I/II via ELSA + TPI. — [autoprogs.ru thread 8564 p.7](https://autoprogs.ru/diagnostika-vag-audi-volkswagen-skoda-seat-remont-elektroniki-228/proverka-cepi-tsi-8564/index7.html)
- T10550 = "Timing Chain Test Tool" for 1.2/1.4 TSI chain engines (camshaft retainer T10550/1, pointer T10550/2, crank-pulley plate with gauge T10550/3 per aftermarket kit descriptions). — [VW Snap-on special tools T10550](https://vw.snapon.com/SpecialToolsDetail.aspx?itemid=50150123), [Zimber T10550 kit](https://zimber-tools.eu/en/timing-chain-elongation-testing-gauge-vag-1-2-1-4-tfsi-chain-drive-zr-36etts322-zimber-tools.html)
- "There is no regulated chain replacement on these engines; it is meant to last the engine's life" (forum) **[snippet only]**; avtopol's author nevertheless advises replacing at 100,000–120,000 km. — [vw-golfclub.ru](http://vw-golfclub.ru/forum/archive/index.php/t-44745-p-9.html), [avtopol-msk.ru](http://www.avtopol-msk.ru/kak-proverit-sostoyanie-cepi-grm-na-1-4-tsi.html)
- A healthy 093 reading does not guarantee a healthy chain: one owner had a chain jump ~20,000 km after fitting an original chain with no stretched-chain noises **[snippet only]**. — [vw-golfclub.ru](http://vw-golfclub.ru/forum/archive/index.php/t-44745-p-9.html)

### Inferences
- Practical grading for a 1.4 EA111 **if (and only if) the car exposes a near-zero adaptation value**: about 0 to −2° = no evidence of stretch; around −3° = the strictest 1.4-specific source says replace, treat as "investigate now (cold-start rattle? P0016 history?)"; −4° to −6° = stretched by every 1.4 source and at/over the official EA888 ±5° window. All of these are community thresholds; say so.
- Negative = retarded intake cam relative to crank = consistent with a longer chain on the tensioned run; a positive few tenths after a chain job is normal.
- Because the EA111 has a short single-row chain to two cams and a 40 °KW adjuster, a jump of one tooth would be far larger than these few degrees (community tooth-angle estimate 7.8° is for another sprocket count; not verified for EA111).

### Gaps
- No TPI or ElsaWin text giving a °KW limit for EA111 1.4 was found; "TPI 2022959" could not be verified at all. The T10550 pass/fail dimension itself was not found in open sources.
- Sign-convention difference between engines: only forum statements; avtopol's tensioner-type explanation is uncorroborated.

---

## 3. Conditions for a valid reading (temperature, idle, adaptation, resets)

### Takeaway
Read at fully warm idle (≈90 °C coolant), no throttle, and only after the ECU has completed phase adaptation; the value is learned (not live), so it is blank/default right after faults are stored or adaptations are lost and it drifts a little with temperature.

### Cited Findings
- [1.4 CAXA] "Warm the engine to 90 °C (!) — this is important, otherwise you get wrong readings"; start the engine, do not touch the accelerator, read in degrees. — [avtopol-msk.ru](http://www.avtopol-msk.ru/kak-proverit-sostoyanie-cepi-grm-na-1-4-tsi.html)
- [generic] "The phase position is displayed only when phase adaptation has been successfully concluded." — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)
- [other engine, EA888 official] Read "at idle". — [VW 10-18-01TT](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf)
- [other engines, forum] The values "are only calculated on engine start when the crankshaft syncs with the camshafts" **[snippet only]**; the value "reads lower when cold … get the engine up to full temperature and then measure"; one owner saw it move to −4.92° a few minutes after the first reading **[snippet only]**. — [Audizine 513474](https://www.audizine.com/forum/showthread.php/513474-Block-93-cam-phase-position-question), [Audizine 805102 p.13](https://www.audizine.com/forum/showthread.php/805102-Results-of-measuring-timing-chain-stretch-via-cam-phaser-adaptation/page13), [OBDeleven thread 7632](https://forum.obdeleven.com/thread/7632/checking-timing-chain-deviation)
- [other engine: 2010 Golf 2.5 R5, VCDS case study] "If for any reason a fault is recorded, even in history, live values will be at default … Any other adaptations such as basic settings will not work, will not engage, will not complete a test." With a P0016 stored, "camshaft advance or retard data remained at 'default' values. Basic settings also failed"; after the repair, Basic Settings for throttle, WOT and intake-camshaft adaptation passed. — [derFix "Misleading Valve Timing Faults", Aug 2020](https://automotivetechinfo.com/wp-content/uploads/2020/08/Misleading-Faults-2010-VW-Golf-Valve-Timing.pdf)
- [1.4 CAXC] Readings shifted slightly between days on the one block a user could read. — [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492)
- An OBDeleven thread titled "how to reset timing chain adaptation after chain replacement" exists (content not readable). — [OBDeleven thread 9577](https://forum.obdeleven.com/thread/9577/reset-timing-chain-adaptation-replacement)

### Inferences
- Procedure: auto-scan first and save it; do NOT clear codes before reading 093/adaptation; drive ≥15–20 min, coolant ≥90 °C (oil temp in group 134 if present), A/C and consumers off, idle, read; repeat on 2–3 different days and average.
- A reading of exactly 0.00 that never changes (reported on a 1.8 TSI in [autoprogs.ru](https://autoprogs.ru/diagnostika-vag-audi-volkswagen-skoda-seat-remont-elektroniki-228/proverka-cepi-tsi-8564/index7.html)) more likely means "adaptation not concluded / value not supported" than a perfect chain.

### Gaps
- No source states explicitly for MED17.5.5 whether clearing DTCs or disconnecting the battery zeroes the cam adaptation and how long re-learning takes; treat "reading right after a clear/battery disconnect is not trustworthy" as a precaution derived from the Ross-Tech footnote, not a documented fact.

---

## 4. Fault codes pointing to chain / adjuster trouble, and reading freeze frames

### Takeaway
P0016 (VAG 000022) is the key chain/adjuster code and on a CAXA triggers VW's "check timing chain with T10550" test plan; P1340 (004928) is the older equivalent whose Ross-Tech page explicitly lists "timing chain may have lengthened"; P0011/P000A are adjuster-performance codes; misfire codes on cold start are common on this engine but were not tied to the chain in the cases found.

### Cited Findings
- **000022 / P0016** "Bank 1: Camshaft Position Sensor (G40) / Engine Speed Sensor (G28): Incorrect Correlation": symptom MIL on; causes "timing issue" or "camshaft adjuster issue"; solutions: check timing, check cam adjusters per repair manual. Engine-specific notes on the page are for 2.0T chain engines (CCTA/CBFA spool valve, adjuster bridge) and others — **no 1.4 TSI note**. — [Ross-Tech Wiki 16400/P0016/000022](https://wiki.ross-tech.com/wiki/index.php/16400/P0016/000022)
- **004928 / P1340** "Camshaft Position Sensor (G40) / Engine Speed Sensor (G28): Incor. Correlation": causes: timing belt/chain mis-installed, "the timing chain may have lengthened", faulty G40, faulty G28; solution: "use Measuring Value Blocks (MVB) to check the timing chain" (no block numbers given), check/replace G40/G28. — [Ross-Tech Wiki 17748/P1340/004928](https://wiki.ross-tech.com/wiki/index.php/17748/P1340/004928)
- [1.4 CAXA] Golf V 2008 CAXA: stored P0016 with MIL permanently on → VW test plan "Steuerkette prüfen" with T10550. — [CarPort forum topic 2221](https://forum.carport-diagnose.de/topic/2221-pr%C3%BCfen-der-steuerkette-mit-gef%C3%BChrter-fehlersuche/)
- **P0011** "'A' Camshaft Position (Bank 1) Timing over-advanced or System Performance", **P000A** "'A' Camshaft Position Slow Response (Bank 1)", **P052A** "Cold Start 'A' Camshaft Position Timing Over-Advanced": VW bulletin says run the N205 function test + Basic Settings group 94 before replacing anything; if system OK → clear codes, change oil and filter (if >5000 miles since service), road test. [other engine: 2.5L CBTA/CBUA, VW TB 15-13-01 / 2032173]. — [VW TB 2032173, NHTSA copy](https://static.nhtsa.gov/odi/tsbs/2013/MC-10241327-9999.pdf)
- A cam adjuster that fails to lock at shut-off "will rattle and the camshaft timing will swing advanced and retarded until the oil pressure builds, causing the camshaft timing faults" — i.e. a start-up rattle + cam timing DTCs can be the adjuster, not the chain [other engine: EA888]. — [VW 10-18-01TT](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf)
- P0341 is cited by a German parts blog as a sign of chain stretch on CAXA; other blogs list P0016/P0017 (low-quality sources) **[snippet only]**. — [motorenlager.de CAXA](https://motorenlager.de/blog/caxa-motor-1-4-tfsi-probleme/)
- [1.4 CAXA] Example misfire scan, Golf 6 2011 CAXA, 123,277 km: 000768 P0300 (freq 6), 000769 P0301 (6), 000770 P0302 (5), 000771 P0303 (4), 004874 P130A "Cylinder Disabling" (2); freeze frame 1724 rpm / 29.4 % load / 50 km/h / 71 °C coolant / IAT 14 °C / 1010 mbar / 14.478 V; appeared at ≤ −15 °C ambient; compression, plugs, coils "normal"; chain suggested by forum but never confirmed. — [vwts.ru topic 240256](https://vwts.ru/forum/topic/240256/)
- [1.4 CAXC] Altea XL CAXC 103,000 km: misfires on all cylinders during cold start (~2 min), small exhaust popping when hot, timing-area noise after 5 days parked, **no DTC other than misfire counts**; no diagnosis reached. — [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492)
- Freeze-frame layout on this ECU (VCDS): RPM, Load %, Speed, Temperature (coolant), Temperature (intake air), Absolute pressure (ambient), Voltage (+ mileage/time and fault frequency/status bits on newer VCDS). Example P0016 frame (2.5L Golf): 763 rpm, 41.2 %, 0 km/h, 76 °C, 23 °C, 970 mbar, 13.970 V — i.e. set at idle shortly after start. — [derFix case study](https://automotivetechinfo.com/wp-content/uploads/2020/08/Misleading-Faults-2010-VW-Golf-Valve-Timing.pdf), [dieselschrauber t=27232](https://community.dieselschrauber.org/en/viewtopic.php?t=27232)
- VCDS misfire counters do not always match what the driver feels (1.4 TSI 160): strings of logged misfires on overrun with no fuel injected; owner's theory = detection artefact. — [Scirocco Central p=58880](https://sciroccocentral.co.uk/forum/viewtopic.php?p=58880)

### Inferences
- VCDS's 6-digit code is the decimal of the hex P-code (verified on examples above: 000022=P0016, 000833=P0341, 004928=P1340, 000768=P0300, 000665=P0299, 004265=P10A9, 004874=P130A). By that rule: P0011=000017, P000A=000010, P0321=000801, P0322=000802, P0341=000833, P0300–P0304=000768–000772, P0597=001431, P2181=008577, P10A4=004260. **008213 computes to P2015 (intake-manifold flap position sensor range/performance), not a chain code** — the task brief's "008213" should not be presented as a timing code.
- How to read a P0016 freeze frame: low rpm + low coolant temp + first seconds after start = correlation lost during cold cranking (classic stretched chain / drained tensioner / adjuster not locked). P0016 at warm cruise = more likely adjuster/N205/oil-pressure or a jumped tooth. "Intermittent/sporadic" + rising frequency counter = progressing.
- A stretched chain can exist with **no** DTC (P0016 needs several degrees of error); absence of P0016 is not a clean bill.

### Gaps
- No Ross-Tech wiki note or VW TPI specific to P0016/P0341/P0321/P0322 on the EA111 1.4 was found; P0341 ↔ chain link on this engine rests on low-quality blogs.
- The numeric correlation threshold at which MED17.5.5 sets P0016 on the 1.4 is not published in anything found.

---

## 5. Camshaft-adjuster test: Basic Settings group 094 and N205 output test

### Takeaway
The test is Basic Settings group 094 (engine warm, idling, in neutral; press brake and floor the accelerator for the whole test; result goes "Test ON" → "Syst. OK" or "Syst. Not OK"), and N205 can be clicked in Output Tests — but the documented step-by-step is from VW bulletins for other engines (2.5 R5) and generic Ross-Tech tables; nothing found documents it specifically on a CAXA/CAVD, and it will refuse to run with related DTCs stored.

### Cited Findings
- [generic] Group 094 (short trip, continuous): rpm; phase position intake °KW; result fields showing "Test ON / Test OFF / Syst. OK / Syst. Not OK". — [Ross-Tech m_blocks 090-098](https://www.ross-tech.com/vag-com/m_blocks/090-098.html)
- [other engine: 2.5L, VW TB 2032173] "The engine must be running at idle, with the transmission in park or neutral"; Basic Setting → function group "94" → Read measured values → Basic setting; "simultaneously hold the brake pedal and press the throttle pedal to 'wide open throttle' for the duration of the test"; "system status will be displayed when test is complete". — [VW TB 2032173](https://static.nhtsa.gov/odi/tsbs/2013/MC-10241327-9999.pdf)
- [other engine] N205 output/function test: valve is activated by the tester; "listen and/or feel for an audible 'click' … If audible 'click' noise is heard, the N205 is operational, and basic settings must be performed to verify full functionality of the camshaft adjustment system." — [VW TB 2032173](https://static.nhtsa.gov/odi/tsbs/2013/MC-10241327-9999.pdf)
- [other engines, forum] Ross-Tech-forum-style FAQ (3.2 VR6): intake = Basic Settings 094 (exhaust 096), engine warm and idling, click Start/ON, hold both pedals down, wait for OK/Not OK; other users report "Syst. OK" appears when revving above ~2000–2500 rpm **[snippet only]**. — [TT Forum FAQ 2014293](https://www.ttforum.co.uk/threads/faq-3-2-vr6-camshaft-adjustment-valve-n206-n318-test.2014293/)
- [other engine] Basic settings (throttle, WOT, intake-cam adaptation) do not run while a related fault is stored/history; they passed after repair and code clear. — [derFix case study](https://automotivetechinfo.com/wp-content/uploads/2020/08/Misleading-Faults-2010-VW-Golf-Valve-Timing.pdf)
- [official, EA888] Live check of the adjuster without Basic Settings: at idle, specified (MVB 91/3) and actual (MVB 91/4) "should match within 0.5°". — [VW 10-18-01TT](https://static.nhtsa.gov/odi/tsbs/2018/MC-10149892-9999.pdf)
- [1.4 EA111] N205 or G40 failure → inlet cam held "late", torque loss; adjuster range max 40 °KW. — [VW SSP 359](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)

### Inferences
- Owner procedure (manual gearbox): engine ≥80–90 °C, no stored cam/misfire DTCs, neutral, handbrake on, wheels chocked; [Basic Settings – 04] → group 094 → [Go!] → [ON]; hold brake + full throttle (the ECU controls rpm during the test); wait for field 3 to change from "Test ON" to "Syst. OK"; release. "Syst. Not OK" or test aborting = adjuster/N205/oil-supply/chain-phase problem → then compare 091 specified vs actual in a road log.
- Dynamic adjuster check by logging group 091 on a 3rd-gear pull from ~1500 to 4500 rpm: actual should track specified closely over the whole (up to 40 °KW) range and return to its rest value at idle; a lagging/stuck actual with rising N205 duty = sticking adjuster/valve or low oil pressure; actual that tracks perfectly while 093 is strongly negative = chain, not adjuster.

### Gaps
- No source confirms the exact pedal sequence, rpm, or even availability of Basic Settings 094 on 03C 906 016/027 MED17.5.5; the 0.5° idle tolerance is EA888-official only.

---

## 6. Logging with VCDS to catch the cold-start rattle and the acceleration noise

### Takeaway
Use the standardized groups (definitions below are Ross-Tech's generic list; confirm field labels on the car): 091/093 cam, 014–016 misfires, 020 knock retard, 031–033 lambda/trim, 115/118 boost, 134/130–132 temperatures; log at most 2–3 groups at once (sample rate divides by the number of groups), with [Turbo] on.

### Cited Findings
**Group contents [generic Ross-Tech standardized list]**
- 010: rpm; load; throttle angle; ignition angle. 011: rpm; coolant temp; intake-air temp; ignition angle. 014: rpm; load; misfire counter (total); misfire recognition status (activated/locked). 015: misfire counter cyl 1; cyl 2; cyl 3; status. 016: counter cyl 4 (5, 6); status. 018: rpm/load window in which misfires were recognised ("0 at all positions if none"). — [Ross-Tech m_blocks 010-019](https://www.ross-tech.com/vag-com/m_blocks/010-019.html)
- 020: ignition retard by knock control cyl 1–4 [°KW] (always actual values). 022: rpm; load; retard cyl 1; cyl 2. 023: rpm; load; retard cyl 3; cyl 4. 026: knock sensor voltages cyl 1–4. 028: knock sensor short-trip test (Test ON / Sys. OK). — [Ross-Tech m_blocks 020-029](https://www.ross-tech.com/vag-com/m_blocks/020-029.html)
- 030: O2 sensor status bits (control active / sensor ready / heater on). 031: sensor voltages, or with broadband sensors lambda actual / lambda specified. 032: lambda learning (fuel-trim adaptation) values — idle [%] and partial load [%]. 033: lambda control value [%] + pre-cat sensor voltage. — [Ross-Tech m_blocks 030-049](https://www.ross-tech.com/vag-com/m_blocks/030-049.html)
- 111: boost-control adaptation values in 4 rpm ranges. 114: specified load without/after correction; actual load; duty cycle boost pressure valve. **115: rpm; load; boost pressure specified [mbar]; boost pressure actual [mbar].** 117: rpm; accelerator position; throttle angle; boost specified. **118: rpm; intake air temp; N75 duty cycle [%]; boost pressure before throttle [mbar].** 119: rpm; N75 adaptation; N75 duty; boost before throttle. — [Ross-Tech m_blocks 110-119](https://www.ross-tech.com/vag-com/m_blocks/110-119.html)
- 130: engine-outlet temp; radiator-outlet temp; thermostat duty; result (cooling short trip). 131: engine-outlet actual; specified; radiator outlet; thermostat duty. 132: radiator-outlet specified; temp difference engine vs radiator outlet; status bits (error, thermostat active, fan stages). 134: oil temp; ambient temp; intake-air temp; engine-outlet temp. — [Ross-Tech m_blocks 130-137](https://www.ross-tech.com/vag-com/m_blocks/130-137.html)
- Fuel injection groups 101–109 and direct-injection ("BDE") groups 140–147 exist in the same index (rail pressure lives there); their field lists were not read. — [Ross-Tech m_blocks index](https://www.ross-tech.com/vag-com/m_blocks/)
- Tuner logging lists (2.0 TFSI/other) use the same numbers: 115 boost specified/actual, 015/016 misfires, 020 knock retard **[snippet only]**. — [APR VCDS logging guide](https://www.goapr.com/support/vcds_logging/), [S4wiki VCDS](https://s4wiki.com/wiki/VCDS)

**Sample rates / Turbo**
- Advanced Measuring Values: up to 12 values from up to 12 groups; "selecting a greater number of different groups will result in slower sampling"; has [Turbo] and [Log]. — [Ross-Tech adv-meas-blocks](https://www.ross-tech.com/vag-com/tour/adv-meas-blocks.html)
- With two groups the rate drops to about half, with three to about one third; [Turbo] can exceed 30 samples/s on a single group on some ECUs (2004 Touareg V8 example), while some ECUs give no more than ~3.5 samples/s on one group; on UDS ECUs tick "Group UDS requests" **[snippet only for these numbers]**. — [Ross-Tech tour: Measuring Blocks](https://www.ross-tech.com/vag-com/tour/m-blocks.html), [Ross-Tech tour: logging](https://www.ross-tech.com/vcds/tour/logging.php)
- A 1.4 TSI 160 owner logged ignition retard, ignition voltage and lambda at 0.3 s intervals. — [Scirocco Central p=58880](https://sciroccocentral.co.uk/forum/viewtopic.php?p=58880)

**Twincharger operating windows needed to read a boost log [1.4 EA111 twincharger, SSP 359]**
- Supercharger + turbo up to ~2,400 rpm at higher load (regulating flap J808 closed/partly open, manifold up to **2.5 bar absolute**); 2,400–3,500 rpm supercharger cut in only for fast acceleration; from ~3,500 rpm turbo alone (up to **2.0 bar absolute**, regulated by N75 from G31). Supercharger boost measured by G583 (intake temp G520; above 130 °C supercharger output is throttled); total boost by G31. — [VW SSP 359](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)

### Inferences (suggested log sets — group numbers are the generic standard; verify labels on the car before trusting a column)
1. **Cold-start rattle log** (engine stone cold, laptop connected, ignition on, start logging, then crank; let idle 3 min): groups 091 + 093 + 014 (or 015/016). Look for: actual cam angle (091/4) oscillating or departing from specified in the first seconds (adjuster not locked / chain slack), misfire counters incrementing only in the first 30–120 s, then check for a sporadic 000022. Also time how long the rattle lasts by ear (VCDS cannot hear it).
2. **Chain/adjuster warm log** (3rd gear, 1500→5000 rpm, full throttle): 091 + 093 (+ 001 or 002 for rpm/load).
3. **Acceleration-noise log**: run A = 115 + 118 + 020; run B = 115 + 031/033 + 015/016; run C (cooling) = 130/131 + 134. Same road, same gear (3rd or 4th), from 1500 rpm to redline, plus a part-throttle 2000–3500 rpm sweep where the twincharger hands over.
4. Interpretation: actual boost persistently below specified with N75 duty pinned high = leak/wastegate/diverter/supercharger not engaging; actual overshooting specified above ~3400 rpm = wastegate/N75 control problem (see BMY case, section 7); knock retard several °KW on one cylinder only = that cylinder (plug/injector/piston) rather than fuel; partial-load trim (032) strongly positive + lambda actual lean at idle but normal under boost = unmetered-air/exhaust leak before the probe; misfire counters rising in the same rpm window as the noise = combustion cause.
5. With 3 groups expect only a few samples/s on this ECU; for transient events log one or two groups per run and repeat.

### Gaps
- No published 1.4 TSI-specific logging guide with verified group numbers was found; group numbers for rail pressure (commonly 106/140) and the supercharger-specific groups (G583 pressure, J808 position, N421 status) on 03C 906 027 are unverified.
- Actual sample rate of MED17.5.5 KWP-on-CAN with [Turbo] not found.

---

## 7. Using VCDS to separate causes of a "glug-glug / gurgling / burbling" sound on acceleration

### Takeaway
No source describes this exact sound on a 1.4 TSI with a confirmed cause, so VCDS's role is differential: boost specified-vs-actual and P0299/P0234 for leaks/wastegate/diverter; P10A9 (N421 clutch) and P10A4 (J808 flap) plus the 2,400/3,500 rpm hand-over for twincharger faults; misfire counters, knock retard and trims for combustion/exhaust-leak causes; coolant temperatures for cooling-system air. Purely acoustic/mechanical causes (exhaust flex/heat shields, intake resonance, air in the heater matrix, mounts) leave no data and need physical tests.

### Cited Findings
**Boost leak / wastegate / diverter (N249)**
- [1.4 CAXA] Golf Plus CAXA: 000665 P0299 "Ladedruckregelung: Regelgrenze unterschritten" (MIL on; freeze frames 2835 rpm/51 %/108 km/h and 3521 rpm/56.8 %/83 km/h) and later 000564 P0234 "Regelgrenze überschritten" (3616 rpm/100 %/112 km/h); cause = sticking wastegate (lever moved only ~1 mm); VW reference **TPI 2020616/13**; fixed by turbo replacement 03C 145 702 C → 03C 145 702 LX. — [dieselschrauber t=27232](https://community.dieselschrauber.org/en/viewtopic.php?t=27232)
- [1.4 twincharger, SSP] N249 air-recirculation valve: "If the circulation valve is leaking, the boost pressure is reduced and therefore also the engine output. If the valve can no longer be operated, there will be **noise from the turbocharger** in boost mode [on lift-off]". — [VW SSP 359](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)
- [1.4 TSI 160 Scirocco] Worn wastegate pivot/bent actuator rod → turbo not building boost; perished boost-control hoses; factory peak boost ≈1.5 bar (22 psi). — [chamberofunderstanding.co.uk TSI160](https://www.chamberofunderstanding.co.uk/tag/tsi160/)
- Generic: P0299 sets when actual stays below target by a margin "usually >0.3 bar" for a time; smoke-test the intake tract; torn diverter diaphragm leaks boost **[snippet only; generic/low-quality sources]**. — [vag-wiki P0299](https://vag-wiki.com/obd/fuel-air/p0299-turbochargersupercharger-underboost), [thecarlane P0299](https://thecarlane.com/p0299-code/)

**Supercharger clutch N421 / regulating flap J808 (twincharger only)**
- 004265 "Magnetic Clutch for Supercharger — P10A9 – 000 – Stuck Closed – MIL ON" (2007 Touran 1.4 TSI, MED17.5.1; freeze frame 1059 rpm, 11.8 % load, 82 °C, 11.938 V); owner replaced water pump (carries the clutch pulley) and J808; Basic Setting for J808 "should be MWB 230, procedure currently unknown" (ignition on, engine off, Basic Settings 230, [Go!], [ON/OFF/Next], watch field 4) — owner heard J808 actuate. — [Ross-Tech forum thread 40665](https://forums.ross-tech.com/index.php?threads/40665/)
- P10A9 also reported on a Tiguan CAVA with the compressor sometimes not engaging on cold starts **[snippet only]**. — [VWVortex P10A9 thread](https://www.vwvortex.com/threads/p10a9-fault-code.8889274/)
- **P10A4** read with VCDS on a Scirocco TSI160 = regulating flap J808: MIL shortly after pulling away, **power drops sharply at ~3000 rpm** (hand-over point); cause = oil in the flap motor; cleaned, fixed. — [chamberofunderstanding.co.uk TSI160](https://www.chamberofunderstanding.co.uk/tag/tsi160/)
- SSP 359: if the J808/G584 signal fails "the regulating flap remains constantly open and the supercharger is no longer activated"; if G583/G520 fails, supercharger operation is not allowed and power is reduced in the lower rev range; N421 is fed via relay J271 and current sensor G582 and PWM-switched to ground by the ECU; if G582 fails completely the supercharger can't be activated. **Normal noises**: supercharger "whine" at 2,000–3,000 rpm under fast acceleration; magnetic-clutch "clicking" up to 3,400 rpm. — [VW SSP 359](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)
- Clutch failures concentrated in 2010–2011 builds; upgraded water pump standard afterwards (owner-written guide). — [SEATCupra.net twincharger resource](https://www.seatcupra.net/forums/resources/1-4tsi-twin-charged-fundamental-problems.67/)

**Misfire / combustion (can sound like burbling/"fluffing" at the tailpipe)**
- [1.4 BMY 140 hp] Golf Plus: misfires mainly cyl 1 and 4 in VCDS, actual boost above target >~3400 rpm, N75 at ~99.6 % duty; found dead N75, broken G71/G42 wiring ("signal implausible"), and finally cured rough running by cleaning carboned intake valves. — [dieselschrauber t=27361](https://community.dieselschrauber.org/en/viewtopic.php?t=27361)
- [1.4 TSI 160] Tailpipe "fluffing" at idle, warm-up stutter, logged misfire strings on closing throttle at 2,000–2,500 rpm; plug gap spec 0.8–0.9 mm, revised plug 03C 905 601A; ECU update under campaign 24S4 gave smoother running and removed a mid-range boost dip. — [Scirocco Central p=58880](https://sciroccocentral.co.uk/forum/viewtopic.php?p=58880)
- [CAV/CTH] Campaign 24S4 (2010) recalibrated knock control; cracked ring lands/pistons can occur "without any audible noise or knocking"; rough running + misfire codes can be an early sign **[snippet only]**. — [All Head Services blog](https://www.allhead.com.au/blogs/news/vw-1-4l-tsi-twincharger-cav-cth-engines-no-compression-cracked-pistons)
- [1.4 CAXC] "small exhaust popping (petardeos) when hot" + cold-start misfires with no DTC. — [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492)

**Mixture / exhaust-leak indicators**
- Lambda control interpretation: negative control value = ECU pulling fuel (engine rich); positive = adding fuel (lean); a value stuck at −25 % is a limit condition [2.5L case study]. Fault examples: 008568 P2178 "System too rich off idle"; 008567 on a Golf 6 CAXA = lean-mixture thread. — [derFix case study](https://automotivetechinfo.com/wp-content/uploads/2020/08/Misleading-Faults-2010-VW-Golf-Valve-Timing.pdf), [vwts.ru topic 234620](https://vwts.ru/forum/topic/234620/)

**Cooling system (gurgle from air in coolant)**
- [1.4 twincharger, SSP] Dual-circuit cooling: thermostat 1 (cylinder head) opens at 80 °C, thermostat 2 (block) at 95 °C; electric circulation pump V50 runs the turbo circuit up to 15 min after shut-off; G83 at radiator outlet, fan controlled by comparing G62 and G83; if G83 fails, G62 is substituted. The coolant pump module also carries the supercharger clutch. — [VW SSP 359](https://www.volkspage.net/technik/ssp/ssp/SSP_359.pdf)
- VCDS cooling groups 130–132/134 (engine-outlet vs radiator-outlet temperature, thermostat duty, status bits) [generic]. — [Ross-Tech m_blocks 130-137](https://www.ross-tech.com/vag-com/m_blocks/130-137.html)

### Inferences — differential table for the owner
| Suspect | What VCDS shows | What VCDS cannot show → physical test |
|---|---|---|
| Boost leak (hose, intercooler, J808 housing, PCV) | 115: actual < specified under load; 118: N75 duty high; P0299 (000665) | location of leak → smoke/pressure test of intake tract |
| Diverter N249 leaking / not operating | leaking: low actual boost; inoperative: often nothing | flutter/"chatter" on lift-off is acoustic; output test N249 (click), inspect diaphragm |
| Wastegate sticking/rattling | P0299 and/or P0234; overshoot or undershoot >3000 rpm | actuator rod travel with hand vacuum/pressure pump |
| Supercharger clutch N421 | P10A9 (004265); weak boost < 2400 rpm then normal above 3500 | clutch engagement visible/audible with bonnet open; belt |
| Regulating flap J808 | P10A4; power collapse around 2400–3500 rpm; Basic Settings 230 (unverified) | oil in flap motor — inspect |
| Misfire / plugs / coils / injectors / carbon | 014–016 counters, P0300–P0304, P130A; 020 retard | plug condition, compression/leak-down, borescope |
| Exhaust leak before/near the lambda probe (manifold-turbo joint, flex pipe) | possibly lean-looking trims at idle/low load (032/033); usually **no code** | cold-start listening, soot tracks, smoke in exhaust |
| Air in cooling system / low coolant (gurgling behind dashboard on revving) | 130/131/134: engine-outlet temp fluctuating, heater output varying; possibly thermostat codes | coolant level, bleed, pressure test, CO₂ (head-gasket) test |
| Chain/adjuster | 091/093, P0016 | T10550 gauge / visual with cover off |
| Exhaust resonance, heat shields, engine mounts, intake resonator | nothing | road test with a helper, stethoscope |

- A burble that appears exactly in the 2,400–3,500 rpm band on a 160 hp car points to the twincharger hand-over (J808 flap position/boost regulation, N249) — log 115/118 through that band. A normal car makes a supercharger whine at 2,000–3,000 rpm and clutch clicks up to 3,400 rpm (SSP), which owners sometimes misreport as faults.

### Gaps
- No owner report with a confirmed cause for a "glug/gurgle on acceleration" on an EA111 1.4 TSI was found.
- No sourced 1.4 TSI material for thermostat codes P2181/P0597, the G83 group on this ECU, or oil-pressure-switch faults (the engine has an oil pressure switch F1 and VCDS will show a warning-lamp DTC only if the ECU/cluster logs it — unsourced, treat as unknown). The exhaust-leak → fuel-trim relationship is general diagnostic reasoning, not from a 1.4-specific source.
- Supercharger-specific measuring groups (G583 pressure, J808 specified/actual position, N421 state) on 03C 906 027 not identified; "MWB 230" for J808 is single-source and its procedure "currently unknown" per the Ross-Tech distributor.

---

## 8. Published example scans / values from 1.4 TSI owners (before/after chain replacement)

### Takeaway
Very little hard before/after data exists in readable form for the EA111 1.4; the few numbers are: −3.81° then −2.84° after a chain job on an Octavia Mk2 (engine variant unverified), about +0.3° some 30,000 km after a new chain/tensioner on a 1.4 TSI, −2.16° on a running CAVA, and unexplained 100–118° values in group 093 on 1.4 TSI cars.

### Cited Findings
- Octavia Mk2 owner (TSI chain thread; engine not verified as 1.4): after replacing chain and guides "093/3 value was −3.81 degrees", later reading −2.84 **[snippet only]**. — [Briskoda topic 432610](https://www.briskoda.net/forums/topic/432610-timing-chain-vcds-measurement/)
- 1.4 TSI owner: ~+0.3 about 30,000 km after new tensioner and chain; "positive values should be fine if all parts were assembled on their marks" **[snippet only]**. — [volkswagenforum.co.uk thread 47999](https://www.volkswagenforum.co.uk/threads/1-4-tsi-timing-chain-still-rattling.47999/)
- CAVA 1.4 TSI 150 hp (Tiguan): "today it was −2.16" (advanced measuring value "adaptation intake camshaft 1"). — [avtoadapter.ru t=3138](https://avtoadapter.ru/forum/viewtopic.php?t=3138)
- Skoda Octavia II (engine unreadable, TFSI comparison): group 093 = +1.75° after warm-up; another user: 093 = 0.00 on repeated checks (1.8 TSI). — [autoprogs.ru thread 8564 p.7](https://autoprogs.ru/diagnostika-vag-audi-volkswagen-skoda-seat-remont-elektroniki-228/proverka-cepi-tsi-8564/index7.html)
- Group 093 = 100.08 (Golf Plus CAXA); 116.68° (2013 1.4 TSI 160 hp); ~118° (2008 Golf Mk5 1.4 TSI) **[snippet only]**. — [vw-golfclub.ru](http://vw-golfclub.ru/forum/archive/index.php/t-44745-p-9.html), [OBDeleven thread 12997](https://forum.obdeleven.com/thread/12997/093-camshaft-adjustment-adaptation)
- Altea XL CAXC: the only block the owner could read (213, mislabelled "steering angle") showed 0.0° engine off and 6.26° running — meaning unknown. — [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492)
- A YouTube how-to exists specifically for this: "Как проверить растяжение цепи 1.4 TSI 122 л.с. CAXA (VCDS) Вася диагност" (Dmitry Force, video ID vD_lLMrY9HE) — the source of the avtopol method; transcript not retrieved. — [video index page](https://thewikihow.com/video_vD_lLMrY9HE)

### Inferences
- The before/after pair −3.81 → −2.84 (if it is a 1.4) shows a new chain does not necessarily return the value to 0 immediately (adaptation re-learns; residual offset from sprocket/adjuster positioning), which undermines hard single-number thresholds — trend on the same car is more informative.

### Gaps
- No readable auto-scan from a confirmed-stretched EA111 1.4 with 091/093 values before and after replacement. Briskoda/drive2/SEATCupra threads likely hold them but were blocked.

---

## 9. Equivalents with OBDeleven / Carista / generic OBD2 reader

### Takeaway
OBDeleven exposes the same ECU data (Live Data → search "phase"/"camshaft" → "Camshaft adaptation intake bank 1, phase position", or measuring channel 093 on older ECUs), with the same 1.4-TSI caveat that channel 093 may show ~116° or the named value may be missing; a generic OBD2 reader only gives the P-codes, freeze frame and standard PIDs — no cam adaptation value.

### Cited Findings
- OBDeleven: Engine module → Live Data → type "phase" → "Camshaft adaptation intake bank 1, phase position" (degrees), engine warm, idle (described for newer/MQB cars) **[snippet only]**. — [OBDeleven thread 7632](https://forum.obdeleven.com/thread/7632/checking-timing-chain-deviation)
- OBDeleven on a 2013 1.4 TSI 160 hp: channel "093 – Camshaft adjustment adaptation" shows only "Phase position bank 1 intake" = 116.68° **[snippet only]**. — [OBDeleven thread 12997](https://forum.obdeleven.com/thread/12997/093-camshaft-adjustment-adaptation)
- Some users cannot find the named value ("No 'camshaft adaptation intake bank 1' @ live data"; "No Camshaft Adaptation Bank (Block 93)"); changing the ODX/data version helped some **[snippet only]**. — [OBDeleven thread 12934](https://forum.obdeleven.com/thread/12934/camshaft-adaptation-intake-bank-live), [OBDeleven thread 20788](https://forum.obdeleven.com/thread/20788/camshaft-adaptation-bank-block-93)
- Other tools suggested by a Spanish forum member for before/after comparison in a workshop: Launch, Autel, Autocom. ODIS + VAS 5054A was used by a CAXA owner for the chain check. — [Forocoches](https://forocoches.com/foro/showthread.php?t=9522492), [avtoadapter.ru t=3138](https://avtoadapter.ru/forum/viewtopic.php?t=3138)

### Inferences
- Generic OBD2 (ELM327 + Torque/Car Scanner etc.): readable = P0016/P0011/P000A/P0341/P030x/P0299, generic freeze frame, short/long-term fuel trims (PIDs 06/07), coolant temp (05), MAP (0B), timing advance (0E), lambda; **not** readable = VAG groups 091/093, per-cylinder misfire counters in VAG format, knock retard per cylinder, Basic Settings 094. Some apps that speak VAG KWP/UDS (OBDeleven, VAG-specific modes of paid apps) can read numbered groups — unverified per app.

### Gaps
- Nothing found on what Carista shows for this ECU. No source for Mode $06 misfire data on MED17.5.5.

---

## Consolidated step-by-step (synthesis of the above; every number is sourced in the sections indicated)

1. **Auto-scan, save, do not clear.** Note Address 01 lines: `Labels: …​.clb` (classic groups) vs `ASAM Dataset` (UDS). Record DTCs with freeze frames (§1, §4).
2. **Warm idle read** (coolant ≈90 °C, no throttle): group 093 or Adv. Meas. Values → "Camshaft adaptation intake bank 1: phase position". If the number is near zero → grade per §2 (1.4-specific rules of thumb: 0…−2 fine; −3 suspect/replace per strictest source; −4…−6 stretched; official ±5° is EA888 only). If it is ~100–118 → the field is not the adaptation deviation on this ECU; record it only for trend (§1).
3. **Adjuster check:** group 091 specified vs actual at idle (EA888-official tolerance 0.5°) and in a pull; Basic Settings 094 (brake + WOT, idle, neutral → "Syst. OK"); Output Test N205 (click) (§5).
4. **Cold-start log** 091+093+014 from before cranking (§6).
5. **Acceleration logs** 115+118(+020); 115+031/033+015/016; cooling 130/131+134; pay attention to 2,400 and 3,500 rpm on a twincharger (§6, §7).
6. **Physical complements** VCDS cannot replace: T10550 chain gauge (VW's actual method on EA111 1.4), smoke test, wastegate actuator test, coolant level/bleed, stethoscope (§2, §7).
