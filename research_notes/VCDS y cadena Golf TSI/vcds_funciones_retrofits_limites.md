# VCDS on a Golf Mk5/Mk6 1.4 TSI (EA111, PQ35): functions, service procedures, retrofits, limits, tool choice, risks, and Mk7 differences

Researcher notes, compiled 2026-12-12. Scope update from the coordinator (applied throughout): the car is model year 2013 with a 6-speed MANUAL gearbox (late Golf Mk6; most likely the 160 hp twincharger CAVD/CTHD or the 122 hp CAXA). DSG DQ200 content is therefore reduced to one line, tuning limits cover the manual gearbox/clutch, and the Mk7 section includes how to tell a Mk6 (EA111, chain) from a Mk7 (EA211, belt).

Conventions used below:
- "[fetched]" = I read the page itself. "[snippet]" = the claim comes from a search-result summary and the page was not opened; treat as lower confidence.
- "SINGLE SOURCE" = only one source states the value. Coding values, channel numbers and login codes are recorded only where a source states them; none are inferred.
- Module addresses in square brackets are VCDS addresses (01 Engine, 03 ABS, 09 Central Electronics/BCM, 16 Steering wheel, 17 Instruments, 19 CAN Gateway, 37 Navigation, 56 Radio, 55 Headlight range).

---

## 1. What are VCDS's main functions and what is each used for in practice?

### Takeaway
VCDS is a Windows program plus a Ross-Tech interface that reproduces the functions of the VW factory scan tool (fault codes, live data, basic settings, output tests, adaptation, coding, security access, readiness, logging). Its stated aim is to perform the same diagnostic functions as the factory tools; it is "a tool, not an on-line service manual", so procedures still have to come from a repair manual or the Ross-Tech wiki.

### Cited Findings
- Ross-Tech's stated objective is "to allow users to perform the same diagnostic functions that are performed by the VW/Audi factory scan tools"; it also says "VCDS is a tool, not an on-line service manual." [fetched] — [Ross-Tech FAQ 1](https://www.ross-tech.com/vag-com/faq_1.php)
- Main-screen buttons: Select (control module), Auto-Scan, SRI Reset, OBD-II, Applications (Transport Mode, Controller Channels Map, EDC-15 Mileage, Optical Bus Diagnostics), Options, About. Functions listed in the manual index: Fault Codes (02), Measuring Blocks (08), Data Logging, Single Reading (09), Supported Codes (18), Readiness (15), Advanced ID (1A), Advanced Measuring Values, Acceleration Measurement, Login/Coding II (11), 7-digit PIN/SKC dialog, Basic Settings (04), Output Tests (03), Coding (07), Installation List, Adaptation (10)/Long Adaptation (0A), Security Access (16). [fetched] — [VCDS manual, main screen](https://www.ross-tech.com/vcds/tour/main_screen.php)
- Auto-Scan: "scans each controller in the vehicle to retrieve controller information" (part numbers, component IDs, coding values, workshop code, fault codes). [Save] writes the result to the VCDS\Logs directory; closing the dialog loses unsaved output; Ross-Tech recommends keeping copies of scans elsewhere. The Gateway Installation List "takes about 3 seconds to query the car's Gateway" and shows installed modules, flagging those with faults. "Clear All DTCs" is only available with a HEX interface. [fetched] — [VCDS manual, Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php)
- Measuring Blocks: up to three groups can be shown at once; data can be logged; "Add to Log" saves a snapshot to VCDS\Logs; the Graph button opens VC-Scope, "a VCDS plug-in for graphing measuring block data" with virtual gauges; an Acceleration button appears when a displayed group contains speed in km/h; "Turbo" mode greatly raises sample rate on KWP-2000/CAN/UDS engine controllers and needs a HEX interface. Sample rate: "Some ECUs may not be willing to produce more than about 3.5 samples per second when running a single group"; two groups roughly halve that, three give about a third. Safety: "If you wish to observe real-time data while driving the car, please use a second person!" and the person holding the PC should not sit in front of an active airbag. [fetched] — [VCDS manual, Measuring Blocks](https://www.ross-tech.com/vcds/tour/m-blocks.php)
- Newer UDS/ODX modules do not support the classic numbered groups; use Advanced Measuring Values and tick the values wanted. [fetched] — [Ross-Tech wiki, Checking Cruise Control using Measuring Values](https://wiki.ross-tech.com/wiki/index.php/Checking_Cruise_Control_using_Measuring_Values)
- Basic Settings (function 04): puts a module in a mode where it runs calibrations. "The most common use is recalibrating the throttle body"; bleeding the ABS hydraulic unit on some cars is another. Warning: "Failure to follow the proper procedures can result in serious damage to the vehicle." Enter the group number directly rather than scrolling. On UDS modules there are no group numbers; the basic setting is picked from a drop-down list. On UDS modules a [Clear DTCs] button can be used to clear fuel trims (save codes first). [fetched] — [VCDS manual, Basic Settings](https://www.ross-tech.com/vcds/tour/b-settings.php)
- Adaptation (function 10): "allows you to alter certain values and/or settings in control modules which support it". Read shows the stored value; Test applies a new value temporarily; Save stores it permanently. "Performing a [Save] to Channel 00 resets all adaptation values to their original factory defaults" (only on modules that support it). On UDS modules the drop-down of named channels must be used. Write down original values: "There is no other way to 'undo' or restore the original values." [fetched] — [VCDS manual, Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.php)
- Coding (function 07): "Recode is used to set various options in a Control Module." "At the very least, write down the original values, saving an AutoScan is a great way to do that." The Long Coding Helper (LCode) decodes long coding into labelled bytes/bits. VCDS lets the user keep or change the Workshop Code. [fetched] — [VCDS manual, Recode](https://www.ross-tech.com/vcds/tour/recode_screen.php)
- Security Access / Login: a numeric code that unlocks protected functions in a module. Example on this platform: code 40168 in [03] ABS enables the sensor basic settings. [fetched] — [Ross-Tech wiki, Golf (1K) Brake Electronics MK60EC1](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Brake_Electronics_(MK60EC1))
- Things a generic OBD-II scan tool cannot do but VCDS is designed for include re-aligning the immobilizer after swapping ECUs (listed in FAQ 1.10). [fetched] — [Ross-Tech FAQ 1](https://www.ross-tech.com/vag-com/faq_1.php)

### Inferences
- Practical mapping for this owner: Auto-Scan = health check and backup of every module's coding before touching anything; Fault Codes = read/clear per module; Measuring Blocks/Advanced Measuring Values + logging = diagnosis and monitoring a tuned engine; Basic Settings = calibrations after repairs (throttle body, steering angle sensor, xenon levelling); Adaptation = stored settings (service intervals, comfort options); Coding = telling a module what equipment is installed (the core of every retrofit); Security Access = unlock code needed before some of the above.
- A MY2013 Golf Mk6 sits in the transition from numbered groups (KWP-2000/CAN) to UDS named functions. Whether the engine ECU answers with group numbers (060, 066, 115...) or with named UDS values depends on the specific ECU; the owner should expect either.

### Gaps
- I could not open Ross-Tech's manual pages for Output Tests, Readiness, SRI Reset, Supported Codes or Data Logging (URLs returned 404 or were not located), so their descriptions are not quoted. The manual index confirms these functions exist. The log file format (CSV) is not confirmed from a fetched Ross-Tech page.
- No source fetched for A/C output tests or a radiator-fan output test on this specific car. Output Tests exist as a function, but which actuators the 1.4 TSI engine ECU and the Climatic/Climatronic module expose was not verified.

---

## 2. Which service procedures can be done with VCDS on this car?

### Takeaway
Service reset, throttle body alignment, ABS/ESP sensor calibrations (including steering angle sensor G85), cruise-control checks, and xenon levelling basic settings are documented for the PQ35 Golf. Several items on the question list do not apply to this car (DPF, electronic parking brake) or are restricted by the immobilizer (key matching).

### Cited Findings

Service interval reset (SRI)
- Golf Mk6 (5K): in [17] Instrument Cluster, Adaptation, "ESI: Resetting ESI". Service interval limits are changed with "SID: maximum value of distance to service" / "SID: maximum value of time to service". Some North American UDS clusters can also be reset from the MFA menu. [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks)
- Golf Mk5 (1K): service intervals are changed under [17] Adaptation-10; "Normal service resets use the SRI Reset function" (the dedicated button on the VCDS main screen). [fetched] — [Ross-Tech wiki, Golf/Jetta (1K/5M) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Jetta/Bora_(1K/5M)_Tweaks)

Throttle body alignment (TBA)
- Needed after: battery disconnect/reconnect, ECU removal, throttle body cleaned or removed, accelerator pedal removed. Prerequisites: no DTCs in the engine controller, battery at least 11.5 V, foot off the pedal, throttle body not carbonized, coolant between 5 and 95 C, engine NOT running; if faults were cleared, cycle the ignition first. [fetched] — [Ross-Tech wiki, Throttle Body Alignment](https://wiki.ross-tech.com/wiki/index.php/Throttle_Body_Alignment_(TBA))
- Drive-by-wire, KWP-2000 or CAN engine ECU: [01] Engine, Basic Settings 04, group 060, Go; press ON/OFF/Next until "ADP RUN" shows; wait about 30 seconds; switch off; Done. Drive-by-wire UDS ECU: no group number; pick "Throttle Valve Adaptation" (e.g. IDE00754) from the drop-down and wait for "Finished Correctly". [fetched] — [Ross-Tech wiki, Throttle Body Alignment](https://wiki.ross-tech.com/wiki/index.php/Throttle_Body_Alignment_(TBA))
- Ross-Tech's engine page for the 1.4 TSI twincharger (BLG) is only an outline: it lists Basic Setting sections for Throttle Body, Kick Down and Fuel Pump with no text. [fetched] — [Ross-Tech wiki, 1.4l TSI (BLG)](https://wiki.ross-tech.com/wiki/index.php/1.4l_TSI_(BLG))

Steering angle sensor G85 and other ABS/ESP calibrations (MK60EC1 ABS)
- Security Access code for all of these: 40168. [fetched] — [Ross-Tech wiki, Golf (1K) Brake Electronics MK60EC1](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Brake_Electronics_(MK60EC1))
- G85 steering angle: engine running, at least 12.0 V; turn one full turn right and left, drive straight at 20 km/h or less, stop with wheels straight. Measuring Blocks group 004 field 1 must read between -1.5 and +1.5 degrees. Security Access 40168, then Basic Settings group 060; field 2 should show "OK". The steering limit stop must then be adapted in [44] Steering Assist. [fetched] — same source
- G200 lateral acceleration: Basic Settings group 063. G201 brake pressure: group 066. G251 longitudinal acceleration (only AWD and/or Hill Hold cars): group 069. [fetched] — same source
- ABS hydraulic unit basic settings (intake valves group 025, disconnecting valves group 026) are only needed when the ABS module is replaced and fault 00003 is present; the brake system must already be bled. The page gives no ABS bleeding routine. [fetched] — same source
- [Note: on the Golf Mk7 the G85 calibration moves to address 44.] [fetched] — [Ross-Tech wiki, Golf VII](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_VII_(5G/AU))

Cruise control check
- Petrol engines: Measuring Block group 066 in [01] Engine; fields 2 and 4 show brake/clutch switches and the cruise stalk buttons as bits. Diesel uses group 006. [fetched] — [Ross-Tech wiki, Checking Cruise Control using Measuring Values](https://wiki.ross-tech.com/wiki/index.php/Checking_Cruise_Control_using_Measuring_Values)

Xenon headlight levelling
- [55] Headlight Aim Control (xenon with AFS) on the Golf has documented Coding, Adaptation, Security Access and Basic Setting sections. [fetched, existence only] — [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52))

Hill hold, TPMS
- Hill Hold Assist behaviour is altered in [03] via Adaptation; indirect TPMS is enabled in [03] via the Long Coding Helper. No channel numbers are given on the page. [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks)
- [65] TPMS (direct) has its own module on some cars; 2011 North American cars use ABS-based TPMS and have no address 65. [fetched] — [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52))

Battery coding
- Ross-Tech's battery replacement procedure involves entering the new battery's part number/vendor/serial; aftermarket batteries "may NOT have a valid Part Number, Vendor code or Serial number". [snippet] — [Ross-Tech wiki, Battery Replacement](https://wiki.ross-tech.com/wiki/index.php/Battery_Replacement)

Key matching / immobilizer
- "VCDS can match Keys to your Car, but only if you have the specific PIN Code for your particular Car." VW "stopped giving out PIN/SKC information at all in 2005"; without the SKC, "you will NOT be able to do any of the Immobilizer functions." [snippet] — [Ross-Tech key matching](https://www.ross-tech.com/vag-com/cars/key-matching.html), [Ross-Tech PIN/SKC manual page](https://www.ross-tech.com/vcds-lite/manual/pinskc.html)
- Ross-Tech's immobilizer table: used-key matching is not supported on Immobilizer 3 and 4; "Ross-Tech does not support Immobilizer 5 procedures at this time." [snippet] — [Ross-Tech wiki, Immobilizer](https://wiki.ross-tech.com/wiki/index.php/Immobilizer)
- Remote-control (central locking fob) programming and reset guides exist for the Golf 6. [fetched, title only] — [vag-coding.net Golf 6 index](https://www.vag-coding.net/vw/golf-6-5k/)

Fuel trims / readiness
- On UDS engine modules the [Clear DTCs] button inside Basic Settings can be used to clear fuel trims. [fetched] — [VCDS manual, Basic Settings](https://www.ross-tech.com/vcds/tour/b-settings.php)
- Readiness (function 15) is a listed VCDS function. [fetched] — [VCDS manual, main screen](https://www.ross-tech.com/vcds/tour/main_screen.php)

DSG (one line, not relevant to this manual car)
- For reference only: the 7-speed dry-clutch 0AM/DQ200 has a VCDS basic-settings routine (group 060 in [02]) followed by a defined adaptation drive. [fetched] — [Ross-Tech wiki, 0AM](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_(DSG/0AM))

Timing-chain related live data (cross-reference for the chain research)
- Measuring block 093 reports camshaft phase relative to the crankshaft on older (non-UDS) ECUs; newer UDS ECUs expose the equivalent as an Advanced Measuring Value. Forum threshold figures (around -4 to -6 degrees) come from other engines (EA888, 2.7T), and users report that a near-zero reading does not rule out a stretched chain. No CAXA/CAVD-specific limit was found. [snippet] — [Audizine, block 93 question](https://www.audizine.com/threads/block-93-cam-phase-position-question.513474/), [OBDeleven forum, checking timing chain deviation](https://forum.obdeleven.com/thread/7632/checking-timing-chain-deviation)

### Inferences
- Not applicable to this car: DPF regeneration (petrol engine), electronic parking brake service mode (PQ35 Golf has a mechanical handbrake), DSG adaptation (manual gearbox).
- Battery coding is probably not required on a Golf Mk6 without Start-Stop/energy management, because the documented procedure depends on a battery monitoring module; this is my inference, not a sourced statement.
- A manual 6-speed car with a 1.4 TSI has a clutch pedal switch that appears in group 066 field 2, which is useful when cruise control stops working.

### Gaps
- No fetched source gives a readiness-setting procedure, injector-specific resets, an A/C compressor output test or a radiator fan test for the 1.4 TSI EA111.
- No source confirms whether a MY2013 Golf Mk6 1.4 TSI needs battery adaptation, or in which module.
- No ABS bleeding (pump-run) routine was found for the MK60EC1; the wiki only says the system must be bled before valve calibration.
- Xenon basic-setting group numbers were not retrieved (only that the wiki page has such a section).

---

## 3. Which hardware retrofits on the Golf Mk5/Mk6 need VCDS coding, and what are the general steps?

### Takeaway
Most PQ35 retrofits follow the same pattern: fit the OEM part and wiring, register the new module in the [19] CAN Gateway installation list if it is a new module, then set the relevant bits in the long coding of the modules involved (Long Coding Helper), and clear faults. Ross-Tech documents cruise control, RNS 310/510 and trailer hitch officially; byte/bit values for the others come from community sites and vary by module part number and software version.

### Cited Findings

General rules
- Retrofits "must comply with legal or OE standards as if it was factory installed"; aftermarket plug-and-play kits rarely do. A dealer's Software Version Management (SVM) comparison may flag and "correct" retrofit coding, so keep a record of part numbers and before/after coding. VCDS cannot fix conflicts caused by installing incorrect control modules. Support requires being a registered user. [fetched] — [Ross-Tech wiki, Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Retrofitting)
- Official Ross-Tech retrofit guides for Golf 5/6 (1K/5K): cruise control, RNS310, RNS510, trailer hitch, TPMS. [fetched] — [Ross-Tech wiki, Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Retrofitting)
- A community index lists 74 Golf 6 coding guides, including retrofits: Bluetooth, multifunction steering wheel and paddles, rear-view camera, RNS 510, cruise control, LED tail lights, automatic tailgate opening, door lighting, plus OPS display on the radio, folding mirrors, hill hold, XDS, rain closing, corner lights, coming/leaving home. [fetched] — [vag-coding.net Golf 6 index](https://www.vag-coding.net/vw/golf-6-5k/)

Cruise control (GRA) stalk retrofit
- Parts: a cruise control stalk; replace the steering column control module J527 only if the existing one does not support it. Wiring from J527 to the engine ECU J623 may be missing: needed before MY2006/2007, and "from MY 2010, users reported missing wiring on cars not factory-equipped". Check pin T20/13 on J527 part 1K0-953-549-*, or pin T16/5 on 5K0-953-549-* and 5K0-953-569-*. [fetched] — [Ross-Tech wiki, Cruise Control Retrofitting (1K)](https://wiki.ross-tech.com/wiki/index.php/Cruise_Control_Retrofitting_(1K))
- Coding: update coding in [16] Steering Column Control Module, then in [01] Engine with the engine NOT running (otherwise the coding is rejected). Short-coded ECUs activate via Coding-II; long-coded ECUs activate inside Long Coding; the Long Coding Helper shows the options. Ross-Tech does not print the values. [fetched] — same source
- Short-coded engine ECUs: [01] Login-11 (or Coding-II) with 11463 activates cruise; 16167 deactivates; a "G" then appears in the component field. Long-coded ECUs: tick the CCS box in the Long Coding Helper (no "G" shown). A throttle body alignment may be required before cruise works. [fetched] — [Ross-Tech wiki, Checking Cruise Control using Measuring Values](https://wiki.ross-tech.com/wiki/index.php/Checking_Cruise_Control_using_Measuring_Values)
- SINGLE SOURCE (community site, not engine-specific): Golf 6: [01] Login 11463; [16] Coding, penultimate digit 0 = none, 1 = 6-position separate switch, 3 = 4-position on the indicator stalk; [01] Long Coding Helper byte 5 bit 5 "Cruise Control System (CCS) installed", or alternatively byte 6 bit 0. [fetched] — [vag-coding.net, Golf 6 cruise control activation](https://www.vag-coding.net/vw/golf-6-5k/golf-6-5k-cruise-control-activation-retrofit/)
- In [16] one coding bit means "Cruise Control System (CCS) with 6 Positions via separate Stalk installed". [snippet] — [Ross-Tech wiki, Golf (1K) Steering Wheel](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Steering_Wheel)

RNS 510 / RNS 310 / RNS 315 / RCD 510 head units
- RNS 510 gateway requirement: check [19] part number and software in the Auto-Scan. Listed as not compatible: 1K0-907-530-A to -J and several -K/-P software versions; 1K0-907-530-K software 0178 is compatible; any part number not in the table is considered compatible. [fetched] — [Ross-Tech wiki, RNS510 Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Navigation_System_(RNS510)_Retrofitting)
- Steps: in [19] installation list register 37-Navigation (and 56-Radio if the car had no radio); code [37] with the Long Coding Helper and enter a plausible workshop code, because a WSC of 00000-000-00000 causes fault 01042 "Control Module Not Coded". [fetched] — same source
- Optical Parking Aid with the RNS510 is supported only when the parking aid module is on the powertrain CAN (address 10); modules at address 76 are not supported. [fetched] — same source
- RNS-310 and RNS-315 do not answer at address 56; use address 37. [fetched] — [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52))

Rear-view camera
- Enable the camera bit in the long coding of the radio [56] or navigation [37]; with parking assistance fitted, also set a bit in [10]. Applies to RCD 510/330/360/440 and RNS 315/510. [snippet] — [vag-coding.net, Golf 6 rear-view camera](https://www.vag-coding.net/vw/golf-6-5k/golf-6-5k-activate-rearview-camera-retrofit/)

LED tail lights (Golf 6 GTI/R style)
- Depends on the BCM software. Hella: with the old BCM (software 03xx) "proper conversion is not possible"; a newer BCM must be fitted. Conversion is generally possible with BCM software 05xx (0537, 0541). Read the BCM software version first. [snippet] — [Hella Tech World, Golf 6 rear lamp encoding](https://www.hella.com/techworld/uk/technical/automotive-lighting/golf-6-rear-combination-lamp-encoding)
- SINGLE SOURCE for values: [09] byte 18 = 04 on 2009 (03xx) BCMs with a rear-fog workaround; byte 18 = 15 (LED) or 43 (xenon cars) on 0537/0541 and later BCMs. [snippet] — [vag-coding.net, Golf 6 LED taillights](https://www.vag-coding.net/vw/golf-6-5k/golf-6-5k-led-taillights-retrofit/)
- Ross-Tech: byte 18 (rear lights) "Do Not alter this if you are not retrofitting rear lights!" [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks)

Rain/light sensor, coming/leaving home, rain closing
- Leaving Home requires the Auto light switch and a rain/light sensor (RLS). Rain closing: [09] byte 4 needs the rain sensor comfort option and Rain Closing, and "Rain Closing active" must be enabled in the RLS sub-system. Before connecting to [09], unlock the doors or the BCM may not communicate. [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks)

Xenon / DRL / cornering fogs
- DRL coding in [09]: xenon cars use byte 11, halogen with separate DRL bulbs use byte 15; fogs as DRL via byte 14; cornering lights via front fogs is a coding option, with byte 17 also involved. [fetched] — same source

Comfort windows via remote, needle sweep
- Mk6: [09] Adaptation channel 6 set to 1 for comfort windows via remote. Needle sweep: [17] Adaptation, "Staging" set to On (not on all clusters). [fetched] — same source
- Mk5: comfort windows are set in [46] Comfort System via Long Coding Helper options. On the Mk6, [46] functions moved into the BCM [09]. [fetched] — [Ross-Tech wiki, Golf/Jetta (1K/5M) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Jetta/Bora_(1K/5M)_Tweaks), [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52))

Auxiliary heater, trailer hitch
- [18] Auxiliary Heating has documented Coding/Adaptation/Basic Setting; [69] Trailer exists as a module; a trailer hitch retrofit guide exists for Golf 5/6. [fetched] — [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)), [Ross-Tech wiki, Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Retrofitting)

### Inferences
- Generic retrofit recipe supported by the sources above: (1) save a full Auto-Scan; (2) check part-number compatibility (gateway, BCM software, J527 version); (3) install parts and any missing wiring; (4) add the module in [19] installation list if new; (5) code each affected module with the Long Coding Helper; (6) run any required basic setting (e.g. TBA after cruise activation); (7) clear faults and re-scan; (8) record before/after coding.
- For a 2013 car, wiring for cruise control between J527 and the engine ECU should be checked rather than assumed, given Ross-Tech's note about MY2010+ cars.

### Gaps
- No fetched source gives coding steps for: Highline/MFD cluster swap (which also involves the immobilizer in the cluster), Bluetooth module values, PDC/OPS values, auto-dimming mirror, footwell lighting, folding mirrors, TPMS button, bi-xenon/LED DRL headlight retrofit, auxiliary heater. Guides exist by title on vag-coding.net for Bluetooth, multifunction wheel, OPS display, folding mirrors, hill hold and door lighting, but I did not open them.
- The Ross-Tech wiki tweak page for the Mk6 does not mention footwell lights.
- Byte/bit values from vag-coding.net are single-source and not engine- or part-number-specific; they must be checked against the Long Coding Helper labels on the actual car.

---

## 4. What can VCDS NOT do, and what is needed instead?

### Takeaway
VCDS does not flash or tune ECUs, does not change odometer readings on used clusters, cannot do immobilizer/key work without the car's secret code, and does not do online functions such as component protection removal. Those need tuner flashing tools, the dealer system (ODIS with online access), or other specialist tools.

### Cited Findings
- Flashing/tuning: "No, we have investigated flashing, but found that there are several different methods of encryption." "You cannot alter boost, timing, fueling, rev limiter, or speed limiter with VCDS." [fetched] — [Ross-Tech FAQ 1.12](https://www.ross-tech.com/vag-com/faq_1.php)
- Odometer: "VCDS cannot be used to change odometer readings, with one exception": a brand-new cluster with under 100 km can be set once. [fetched] — [Ross-Tech FAQ 1.11](https://www.ross-tech.com/vag-com/faq_1.php). "VCDS can not alter or 'correct' the odometer reading of a used instrument cluster." [snippet] — [Ross-Tech wiki, Cluster Odometer Entry](https://wiki.ross-tech.com/wiki/index.php/Cluster_Odometer_Entry)
- Immobilizer/keys: needs the car's PIN/SKC, which VW stopped releasing in 2005; used-key matching unsupported on Immobilizer 3/4; Immobilizer 5 not supported. [snippet] — [Ross-Tech key matching](https://www.ross-tech.com/vag-com/cars/key-matching.html), [Ross-Tech wiki, Immobilizer](https://wiki.ross-tech.com/wiki/index.php/Immobilizer)
- Component protection: removal is done with ODIS online and a GeKo account, not offline; VCDS and VCP are said not to remove it. [snippet; vendor-adjacent blog] — [OBDII365 blog](https://blog.obdii365.com/2023/07/03/which-tool-to-remove-vag-component-protection/)
- ODIS is VW's official dealer software and "performs online coding, component protection removal, advanced adaptations, and guided fault finding". [snippet] — [The Truth About Cars](https://www.thetruthaboutcars.com/cars/news-blog/choosing-the-right-diagnostic-tool-for-your-vw-from-car-scanner-to-odis-45135988)
- VCP (VAG CAN PRO) can flash .sgo/.odx/.frf files according to a retailer. [snippet; retailer] — [wibutec-shop](https://wibutec-shop.com/programming)
- Dealer SVM (Software Version Management) is the online route for coding replacement modules; VCDS's alternative is copying the coding from the old module. [fetched] — [Ross-Tech wiki, Golf (1K) Brake Electronics MK60EC1](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Brake_Electronics_(MK60EC1))
- Platform limits: no native Mac or Linux version; Windows in a virtual machine is not supported; Windows 10/11 S mode does not work. [fetched] — [Ross-Tech FAQ 1](https://www.ross-tech.com/vag-com/faq_1.php)
- On the newest VW models with SFD (diagnostic firewall), VCDS may be in restricted mode for coding/adaptation on some modules. [snippet] — [Ross-Tech wiki, SFD](https://wiki.ross-tech.com/wiki/index.php/SFD). Not relevant to a 2013 Golf.

### Inferences
- A Stage 1 remap is done by a tuner with its own flashing tool via OBD or on the bench; VCDS's role is before/after diagnosis and logging only.
- Mileage correction and immobilizer bypass are outside VCDS by design; they are also legally sensitive in most countries, so the report should present them as "not possible with VCDS" rather than describe alternatives in detail.

### Gaps
- I found no primary source naming the specific tools tuners use for the 1.4 TSI ECU, nor confirming the ECU type (commonly cited as Bosch MED17.5.5; unverified here).

---

## 5. Performance modifications for the 1.4 TSI EA111, reliability risks, manual gearbox/clutch limits, and how VCDS logging supports a tuned car

### Takeaway
Tuner figures put a Stage 1 remap of the 160 PS twincharger at roughly 185-205 PS and about 270-305 Nm, and the 122 PS CAXA at roughly +19 hp/+46 Nm (one listing) up to 155 hp/270 Nm (estimate for a different 122 hp engine). The twincharger, especially CAVD, has a documented reputation for piston ring-land failure, oil consumption and misfires even when standard, and several sources advise against tuning it. For a manual car the clutch is the usual limiting part; owner reports range from no problems to clutch slip within weeks.

### Cited Findings

Stock outputs and engine codes
- CAXA/CACX: 92 kW/125 PS listed (commonly sold as 122 PS); CAVD/CTHD/CNWA/CTKA/CKMA: 118 kW/160 PS; BMY: 103 kW/140 PS; BLG: 125 kW/170 PS; CAVE/CTHE: 132 kW/179 PS. [fetched] — [TorqueCars, 1.4 TSI twincharge tuning](https://www.torquecars.com/volkswagen/1-4-tsi-tfsi-twincharge-tuning.php)
- The 1.4 TSI 122 produces 200 Nm from 1,500 rpm. [snippet] — [Honest John, Golf 2008-2012](https://www.honestjohn.co.uk/volkswagen/golf/2008/)

Stage 1 figures
- Revo Stage 1 for the Golf VI 160 PS twincharger: 185-205 PS and 198-213 lb ft (about 268-289 Nm). Revo also states the engine "is known to suffer with oil consumption and misfire issues in standard form" and dealers may refuse cars with running problems. [snippet] — [Revo, Golf VI Stage 1](https://www.onlyrevo.com/product-details/software/volkswagen/golf-vi/96/stage-1)
- CTHD/CTKA (160 hp, 240 Nm stock): Stage 1 about 205 hp and 305 Nm (+45 hp). [snippet] — [chiptuningreseller, Golf VI 1.4 TSI CTHD](https://chiptuningreseller.com/chip-tuning/cars/volkswagen/golf/golf-vi-2008-2012/14-tsi-cthd-ctka/19625)
- Enthusiast sites give "about 190-200 HP and nearly 300 Nm" for a twincharger Stage 1. [snippet] — [autohints](https://www.autohints.com/engine/15564)
- 122 hp Golf VI 1.4 TSI: one listing shows Stage 1 +19 hp and +46 Nm. SINGLE SOURCE. [snippet] — [chiptuningreseller, Golf VI 1.4 TSI](https://chiptuningreseller.com/chip-tuning/cars/volkswagen/golf/golf-vi-2008-2012/14-tsi/5084)
- APR sells a Stage 1 remap for 1.4 TSI twincharged engines in the 150-180 bhp range; no figures were retrieved. [snippet] — [Awesome GTI, APR Stage 1 1.4 TSI twincharged](https://www.awesomegti.com/apr-stage-1-remap-1-4tsi-twincharged)

Bolt-on parts
- Intake and exhaust "will NOT ADD POWER in most cases" on their own; they help after other modifications. Typical Stage 1 list: remap, panel filter, sports exhaust; Stage 2 adds fuel pump/injector upgrades and a "power clutch". [fetched] — [TorqueCars, 1.4 TSI twincharge tuning](https://www.torquecars.com/volkswagen/1-4-tsi-tfsi-twincharge-tuning.php)
- A reduced-back-pressure (de-cat) exhaust upsets the turbo oil-seal balance on the twincharger and causes oil seepage, according to one forum author; he also recommends colder spark plugs (BKR7EIX) and not overfilling oil. SINGLE SOURCE, forum. [fetched] — [SeatCupra.net, Lucifer's 1.4 TSI guide](https://www.seatcupra.net/forums/threads/lucifers-ultimate-guide-1-4tsi-fundamental-problems.407682/)

Reliability risks
- CAVD pistons: detonation (often worsened by injector problems or poor fuel) is said to crack the ring lands; later CTHD (2012 onward) is described as having reinforced pistons and being less prone. Some sites state they do not recommend tuning the CAVD. [snippet; enthusiast aggregator] — [autohints 15564](https://www.autohints.com/engine/15564), [autohints 15497](https://www.autohints.com/engine/15497)
- Known issues listed for the twincharger family: timing chains "prone to stretching and snapping"; pinking/misfiring on 160 bhp versions when cold, addressed by a factory software change; misfires from plugs, injectors (recall/fix in 2010) or coil packs; high oil consumption fixed by new piston rings; water pump failures "quite common". Higher-octane fuel is suggested when pinking occurs. [fetched] — [TorqueCars, 1.4 TSI twincharge tuning](https://www.torquecars.com/volkswagen/1-4-tsi-tfsi-twincharge-tuning.php)
- Timing chain: one forum author says there is one known updated version and "Its not the chain thats the problem anyway, its the tensioner." SINGLE SOURCE, forum. [fetched] — [SeatCupra.net, Lucifer's 1.4 TSI guide](https://www.seatcupra.net/forums/threads/lucifers-ultimate-guide-1-4tsi-fundamental-problems.407682/)
- A single owner anecdote reports a Stage 1 CAVE car on RON 95 at 113,000 km with no problems. [snippet] — [Briskoda/Seatcupra threads via search](https://www.briskoda.net/forums/topic/466202-cave-14-twincharge-piston-help/)

Manual gearbox and clutch (replaces DSG limits for this car)
- The Golf Mk6 workshop manual index lists 6-speed manual gearboxes 0AJ, 02S and 02Q (and 5-speed 0AH, 0A4). [snippet] — [workshop-manuals.com, Golf Mk6 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification/sticky-ezoic.php?id=2361)
- MQ250 (codes 02R and 02S) is rated "up to 250 Nm" by one gearbox database. SINGLE SOURCE, aggregator. [snippet] — [gearboxlist, MQ250](https://gearboxlist.com/volkswagen/mq250/)
- Clutch after Stage 1 on 1.4 TSI cars: "The clutch is a lottery, mines managed 14 months since the remap"; another owner needed a clutch and flywheel 2,000 miles after a remap. A counter-view: slip after a remap means the clutch "was already on its way out" or "a bad tune". Anecdotal forum posts. [snippet] — [Briskoda, potential failures after stage 1 remap](https://www.briskoda.net/forums/topic/302159-potential-failures-after-stage-1-remap), [SeatCupra.net](https://www.seatcupra.net/forums/goto/post?id=4706455)
- For comparison only (not this car): the 0AM/DQ200 DSG "was designed for engines with a torque of up to 184 lb/ft (250 Nm)". [snippet] — [NHTSA TSB](https://static.nhtsa.gov/odi/tsbs/2012/MC-10156073-9999.pdf)

VCDS logging on a tuned car
- Group 115 holds specified and actual boost; compare the two under load. Group 020 shows per-cylinder ignition retard (knock control). Guidance from 2.0T sources: mostly zeros with occasional spikes; "0-6 degrees of timing retard is nominal with anything more being cause for concern". Logging fewer groups raises sample rate; Turbo mode raises it further. These group numbers come from 2.0T guides, not the 1.4 TSI. [snippet] — [APR, VCDS logging](https://goapr.com/support/vcds_logging/), [Audizine, VCDS performance logging](https://audizine.com/forum/showthread.php/611658-How-To-VCDS-Performance-Logging), [Audizine, measuring block interpretation guide](https://www.audizine.com/forum/showthread.php/115367-Official-Vag-Com-measuring-block-interpretation-guide)
- Maximum of three groups at once; about 3.5 samples/second for one group on some ECUs; use a second person when logging on the road. [fetched] — [VCDS manual, Measuring Blocks](https://www.ross-tech.com/vcds/tour/m-blocks.php)

### Inferences
- Stage 1 torque for the 160 PS engine (about 270-305 Nm) exceeds the single-source 250 Nm figure for the MQ250 gearbox family and is well above what the standard clutch was sized for; this is consistent with the clutch-slip anecdotes. Which gearbox code the specific car has (0AJ vs 02S) must be read from the car's data sticker; I found no rating for the 0AJ.
- For a twincharger with a known ring-land weakness, the most useful VCDS use before any tune is a baseline: Auto-Scan for stored misfire/knock faults, misfire counters, knock retard per cylinder, requested vs actual boost, intake air temperature and fuel trims on the standard map. A car that already shows persistent knock retard or misfires is a poor candidate for tuning (Revo itself says dealers may refuse such cars).
- If the car turns out to be the 122 PS CAXA, the gains are smaller and the engine has a single turbo; the piston warnings above are written about the twincharger codes.

### Gaps
- No manufacturer data, failure-rate statistics or dyno-verified results specific to CAVD/CTHD were found; all reliability claims are enthusiast/aftermarket sources.
- No source confirmed 1.4 TSI-specific measuring block numbers for boost, knock retard, lambda, IAT or misfire counters. The 115/020 numbers are from 2.0T material and must be checked against the label file for the car's ECU, or replaced by Advanced Measuring Values if the ECU is UDS.
- No torque rating found for the 0AJ 6-speed manual, and no clutch torque capacity figure for either engine.
- Celtic Tuning's pages for the 122 and 160 hp engines returned HTTP 403, so its figures are not included. No intercooler-upgrade data specific to this engine was found.

---

## 6. Genuine Ross-Tech interfaces vs clone cables; pricing and VIN limits; alternatives

### Takeaway
As of December 2026 Ross-Tech sells two interfaces: HEX-V2 (USB) from USD 199 for 3 VINs, and HEX-NET (USB + Wi-Fi). The current software release is 26.9.0 and works only with licensed Ross-Tech interfaces. Clones are counterfeit hardware with cracked software, widely sold on marketplaces at a fraction of the price, with no updates or support and anecdotal reports of being disabled when the software goes online. For a single 2013 Golf, the 3-VIN HEX-V2 or an OBDeleven are the realistic legitimate options.

### Cited Findings

Genuine interfaces and prices (checked 2026-12-12)
- HEX-V2 (USB only): 3-VIN Enthusiast USD 199; 10-VIN Enthusiast USD 299. HEX-NET (USB + Wi-Fi, includes VCDS-Mobile, supports DoIP): 10-VIN USD 449; unlimited-VIN Professional USD 649. Upgrades "3-VIN to 10-VIN or 10-VIN to Unlimited at a cost of $169". Both cover VW/Audi Group cars from 1996 to current on K-line and CAN. Older interfaces are "now discontinued". [fetched] — [Ross-Tech, interfaces](https://www.ross-tech.com/vcds/interfaces.php)
- The fetched Ross-Tech page showed no unlimited-VIN HEX-V2, whereas UK reseller Gendan lists HEX-V2 at GBP 225 (3 VIN), GBP 299 (10 VIN) and GBP 499 (unlimited), incl. VAT. Conflict noted; reseller pages may be out of date or differ by region. [snippet] — [Gendan](https://www.gendan.co.uk/options.php?pid=VCV23)
- HEX-V2 details: works as the licence dongle for VCDS, usable on any compatible PC; firmware updateable; 12-month guarantee; "unlikely to be compatible with any software other than VCDS"; interfaces bought from resellers "must be registered within 10-15 uses to remain functional"; re-registering a second-hand interface costs USD 99; support only for the original registered user. [fetched] — [Ross-Tech, HEX-V2](https://www.ross-tech.com/vcds/hex-v2.php)
- Current software: "Release 26.9.0", data version 20261117 / DS378.1; works with Windows 7, 8, 10, 11; "must be used with a licensed Ross-Tech interface"; "does not work with any third-party interfaces". It still supports every interface Ross-Tech has sold since 2004, but legacy HEX+CAN and Micro-CAN "won't work properly with 2019 or newer cars". [fetched] — [Ross-Tech, current download](https://www.ross-tech.com/vcds/download/current.php)
- For the Golf Mk7, HEX-V2 and HEX-NET cover all model years; HEX+CAN and Micro-CAN have limited coverage on 2016+ cars. [fetched] — [Ross-Tech wiki, Golf VII](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_VII_(5G/AU))
- "The full (non-Lite) version of VCDS is not compatible with 3rd party interfaces at all, even in shareware mode." Generic ELM-based OBD-II adapters "will definitely not work". [fetched] — [Ross-Tech FAQ 3](https://www.ross-tech.com/vag-com/faq_3.php)

Clones
- Official German distributor PCI: a counterfeit "consists of counterfeited / recreated interface hardware and illegally duplicated software"; damage to the vehicle or its control units "cannot be excluded"; the software may carry malware; buyers are "guilty of an offence against the laws on trademarks and the copyright laws". Identification hints: made in Asia, silver instead of gold-plated pins, no licence number or one of all zeros or containing "HA3", a VCDS version sticker on the plug, Phillips instead of Torx screws, price far below list. "The HEX+CAN-USB interface hardware was produced until 2017" so cannot be sold as new. (Commercial source with an interest in the outcome.) [fetched] — [PCI Diagnosetechnik, counterfeit warning](https://vcdspro.de/en-products/careful-counterfeit/)
- User report: a clone HEX-V2 "was bricked because I didn't turn off the Internet and I had to reprogram it". Another thread claims VCDS checks the microcontroller and Ross-Tech serial number, and that at the time Chinese makers only had HEX-CAN hardware in a HEX-V2 case. Forum anecdotes. [snippet] — [Elektroda thread 1](https://www.elektroda.com/rtvforum/topic3764429.html), [Elektroda thread 2](https://www.elektroda.com/rtvforum/topic3633152-30.html)
- Mercado Libre Mexico "HEX-V2" listings range from about MXN 250 to MXN 1,827, many of Chinese origin, some advertising version "25.3". No authorized Ross-Tech distributor for Mexico/Latin America was found in the search. [snippet] — [Mercado Libre Mexico](https://listado.mercadolibre.com.mx/hex-v2)
- A press-release style source claims a "good clone" costs about USD 75. (Seller promotion; low reliability.) [snippet] — [abnewswire via observer-reporter](https://stocks.observer-reporter.com/observerreporter/article/abnewswire-2024-7-11-obd2sales-introduce-the-best-clone-vcds-hex-v2-245-can-interface)

Alternatives
- OBDeleven: phone-based (Bluetooth dongle + app). PRO plan EUR 59.99/year; ULTIMATE EUR 189.99/year; One-Click Apps cost credits on PRO (most 1-10 credits each) and are unlimited on ULTIMATE (fair use). PRO pack with device and credits listed at USD 139.99 by a retailer. Prices are from the July 2025 announcement and 2026 third-party pages. [snippet] — [OBDeleven plans](https://obdeleven.com/plans), [OBDeleven pricing changes July 2025](https://obdeleven.com/blog/pricing-changes-july-2025), [OBDAdvisor, 2026](https://obdadvisor.com/obdeleven-pro-vs-ultimate/)
- OBDeleven vs VCDS: OBDeleven offers guided One-Click Apps; VCDS relies on manual work and is said to offer more detailed live-data graphing. (Vendor page.) [snippet] — [OBDeleven vs VCDS](https://obdeleven.com/obdeleven-vs-vcds)
- Carista: lighter; it "doesn't provide manual long-coding or adaptation-style access like OBDeleven does" (OBDeleven's claim); Carista's own blog argues the reverse about OBDeleven's app model. [snippet] — [OBDeleven vs Carista](https://obdeleven.com/obdeleven-vs-carista), [Carista blog](https://carista.com/blogs/news/carista-vs-obdeleven-simplifying-your-choice)
- VCP (VAG CAN PRO): described by a user as "a more advanced product capable of doing a bit more harm than VCDS"; another user who owns both says VCP does not replace VCDS; it adds flashing and parameter (ZDC) loading. [snippet] — [AudiWorld thread](https://www.audiworld.com/forums/q5-sq5-mkii-discussion-218/vcds-vagcom-vs-vcp-vs-obd11-2940301-printthread/), [wibutec-shop](https://wibutec-shop.com/programming)
- ODIS: the dealer system; needed for online coding and component protection. [snippet] — [The Truth About Cars](https://www.thetruthaboutcars.com/cars/news-blog/choosing-the-right-diagnostic-tool-for-your-vw-from-car-scanner-to-odis-45135988)

### Inferences
- For one car, the genuine 3-VIN HEX-V2 at USD 199 plus shipping/import costs gives a current, supported tool; the price gap to a clone (roughly USD 15-100 on Mercado Libre) is what drives clone purchases in Latin America.
- Clone version numbers on listings (21.x-25.x) are cracked copies of past releases; they cannot follow Ross-Tech's current 26.9 release. For a 2013 PQ35 car an older label/data set would still cover the vehicle, so the practical risks are hardware quality, malware, lack of support and legal exposure rather than missing vehicle data. This is my reasoning, not a sourced test.
- A legacy genuine HEX+CAN bought second-hand still works on a 2013 Golf (the limitation is 2019+ cars), but Ross-Tech charges USD 99 to re-register a used interface and supports only the registered owner.

### Gaps
- How VIN slots are counted (which actions consume a VIN) was not found on the pages fetched.
- No independent test or statistics on clone failure/bricking rates; evidence is anecdotal. No verified report of a clone damaging a control module was found, only the distributor's general warning.
- No authorized Ross-Tech reseller for Latin America was identified, and no local-currency price for a genuine unit.
- OBDeleven's own comparison page (Spanish) returned HTTP 403; its figures come from search summaries.

---

## 7. Documented risks of coding and best practices

### Takeaway
The main documented risk is that changes cannot be undone unless the original values were saved, so the standard practice is a saved Auto-Scan before any change and never copying coding from another car. Procedures carry explicit battery-voltage minimums and the airbag module is treated with particular care.

### Cited Findings
- "At the very least, write down the original values, saving an AutoScan is a great way to do that." "There is no other way to 'undo' or restore the original values if what you're trying to do doesn't work out." [fetched] — [VCDS manual, Recode](https://www.ross-tech.com/vcds/tour/recode_screen.php)
- Golf Mk5 and Mk6 tweak pages: run and save a full Auto-Scan first; do not copy coding from another vehicle; Ross-Tech disclaims responsibility for problems from following the instructions. [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks), [Ross-Tech wiki, Golf (1K/5M) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Jetta/Bora_(1K/5M)_Tweaks)
- Basic Settings: "Failure to follow the proper procedures can result in serious damage to the vehicle." [fetched] — [VCDS manual, Basic Settings](https://www.ross-tech.com/vcds/tour/b-settings.php)
- Adaptation: consult the factory repair manual "before 'playing' with the Adaptation function". [fetched] — [VCDS manual, Adaptation](https://www.ross-tech.com/vcds/tour/adaptation_screen.php)
- Voltage minimums stated in procedures: at least 11.5 V for throttle body alignment; at least 12.0 V for G85 calibration. [fetched] — [Ross-Tech wiki, TBA](https://wiki.ross-tech.com/wiki/index.php/Throttle_Body_Alignment_(TBA)), [Ross-Tech wiki, MK60EC1](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Brake_Electronics_(MK60EC1))
- Engine coding must be done with the engine not running or it is rejected. [fetched] — [Ross-Tech wiki, Cruise Control Retrofitting (1K)](https://wiki.ross-tech.com/wiki/index.php/Cruise_Control_Retrofitting_(1K))
- Airbag: VCDS can "Suggest" a coding for a new airbag module; "We cannot guarantee that the coding which VCDS may suggest will be correct"; if wrong, "the control module should refuse to accept it and the coding will remain at 00000." [fetched] — [VCDS manual, Recode](https://www.ross-tech.com/vcds/tour/recode_screen.php)
- Do not operate the tester from the passenger seat in front of an active airbag during road tests. [fetched] — [Ross-Tech wiki, 0AM](https://wiki.ross-tech.com/wiki/index.php/7-Speed_Direct_Shift_Gearbox_(DSG/0AM)), [VCDS manual, Measuring Blocks](https://www.ross-tech.com/vcds/tour/m-blocks.php)
- Some coding options should be left alone for legal reasons (e.g. fog-light dimming with high beams), and byte 18 rear-light coding should not be touched unless retrofitting lights. [fetched] — [Ross-Tech wiki, Golf (5K) Tweaks](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52)_Tweaks)
- A dealer's SVM comparison may revert retrofit coding; keep written records. [fetched] — [Ross-Tech wiki, Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Retrofitting)
- A forum user reported "module not responding" during work on a weak battery. Anecdotal. [snippet] — [AudiWorld](https://audiworld.com/forums/a8-s8-d3-platform-discussion-60/cant-code-battery-after-flat-battery-2904025)

### Inferences
- Best-practice list supported by the above: save and back up an Auto-Scan off the laptop; change one item at a time and note old/new values; keep battery voltage above the stated minimums (a charger/maintainer is the obvious way, though I found no Ross-Tech sentence recommending one for coding); unlock doors before talking to the BCM; engine off for engine coding; do not improvise in the airbag module; re-scan after each change.
- "Bricking" in the strict sense is mainly associated with flashing, which VCDS does not do. With VCDS the realistic failure modes are a module left with wrong coding (warning lights, lost functions) that is recoverable if the original coding was saved, and aborted basic settings.

### Gaps
- No Ross-Tech page was found that explicitly recommends a battery charger during coding or documents a module permanently damaged by a VCDS coding change. The "voltage drop bricks modules" claim is therefore unsourced here and should be presented, if at all, as general workshop caution.

---

## 8. Short comparison: if the car were a Golf Mk7 (MQB, EA211 belt-driven 1.4 TSI), and how to tell which one it is

### Takeaway
On the Mk7 most tweaks are named adaptation channels in the BCM [09] unlocked with a security access code (commonly 31347), rather than byte/bit long coding as on the Mk6; the engine is the EA211 with a timing belt instead of the EA111's chain. A 2013 car can be either generation depending on market, so identification by VIN digits 7-8 and engine code is the first step.

### Cited Findings

Coding differences
- Golf VII is chassis 5G/AU, model years from 2013 (US from 2015); predecessor is the Golf 5K. Ross-Tech advises saving a controller channel map of Adaptation in address 09 before changing anything. Around MY2018 many BCMs show all zeros for coding, and changes are made only through Adaptation. On some of the latest models the bonnet must be opened to make changes because of the diagnostic firewall. [fetched] — [Ross-Tech wiki, Golf VII](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_VII_(5G/AU))
- Community tweak list (unofficial): [09] Central Electrics uses security access 31347 for adaptations such as mirror dip in reverse, DRL only in Auto, DRL menu control, acoustic lock confirmation, rain closing, and window behaviour after ignition off. Channel names are long text strings, e.g. "(15) Access Control 2-Regenschliessen_ein_aus". Camera module A5 uses 20103 for traffic sign recognition. Needle sweep is [17] long coding byte 1 bit 0; lap timer is [17] byte 1 bit 3; XDS level is an adaptation in [03] ("Expanded Electronic Differential Lock" = Weak/Normal/Hard). SINGLE SOURCE for these exact values. [fetched] — [AutoInstruct, Mk7 Golf OBDeleven/VCDS tweaks](https://www.autoinstruct.com.au/manufacturer/volkswagen/mk7-golf/mk7-golf-obdeleven-vcds-tweaks/)
- 20103 "was 20103 in early versions of the dashboard module"; codes vary by module and software, and VCDS has no code-discovery feature. Forum posts. [snippet] — [OBDeleven forum](https://forum.obdeleven.com/thread/167/coding-adaptations?page=13)
- Official Mk7 cruise control and trailer hitch retrofit guides exist. [fetched] — [Ross-Tech wiki, Retrofitting](https://wiki.ross-tech.com/wiki/index.php/Retrofitting)

Engine
- EA211: exhaust manifold integrated into the cylinder head; 1.4 TSI variants 90 kW/122 PS (CMBA, CPVB, CXSA), 92 kW/125 PS (CZCA, CPVA), 103 kW/140 PS (CHPA, CPTA), 110 kW/150 PS (CZDA, CZEA, CZTA...); developed 2011, in production since. [fetched] — [Wikipedia, Volkswagen EA211 engine](https://en.wikipedia.org/wiki/Volkswagen_EA211_engine)
- The EA111 1.4 TSI "was produced from 2005 to 2015, after which it was replaced by the current belt-driven EA211 series"; one review says the chain "was deleted and replaced with timing belt designed for entire engine lifespan (that is VW's official statement)". Trade/aftermarket sources; exact page attribution within the search results is approximate. [snippet] — [PMM, replacing the timing belt on an EA211](https://pmmonline.co.uk/?p=30888), [MotorReviewer, 1.4 TSI EA211](https://www.motorreviewer.com/engine.php?engine_id=116)
- SKF sells a timing belt kit (VKMA 01280) for VAG 1.4 TSI EA211 engines. [snippet] — [SKF tech center](https://automotive.skf.com/global/en/tech-center/video-library/pjtnP5fgeDE)

Telling a Mk6 (EA111, chain) from a Mk7 (EA211, belt)
- VIN positions 7-8 are the model code: "1K" = Golf/Jetta 5 and 6; "AU" = Golf 7. European and many other markets carry "ZZZ" in positions 4-6. [snippet] — [Club VW, VW VIN codes](https://clubvw.org.au/vwvin), [YOUCANIC, VW VIN decoder](https://www.youcanic.com/vw-vin-decoder/)
- Ross-Tech chassis labels: Mk5 = 1K, Mk6 = 5K (Golf Plus 52), Mk7 = 5G/AU. [fetched] — [Ross-Tech wiki, Golf VII](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_VII_(5G/AU)), [Ross-Tech wiki, Golf (5K) page](https://wiki.ross-tech.com/wiki/index.php/VW_Golf/Golf_Plus_(5K/52))
- Engine code: on the Golf Mk6 1.4 TSI, "Engine code and engine number can be found on the sticker on the control housing" (timing cover); VW manuals also place the engine code on the vehicle data sticker, which is duplicated in the service book. [snippet] — [workshop-manuals.com, Golf Mk6 1.4 TSI engine number](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_(1.4_l_direct_injection_engine_turbocharger)/technical_data/technical_data/engine_number/), [VW Classic Parts, vehicle data](https://volkswagen-classic-parts.com/en_ca/help/certificate-datasheets/vehicle-data.html)
- EA111 codes for this car: CAXA (122 PS), CAVD/CTHD (160 PS). EA211 codes: CMBA/CPVA/CXSA/CZCA (122-125 PS), CHPA/CPTA (140 PS), CZDA/CZEA (150 PS). [fetched] — [TorqueCars, twincharge tuning](https://www.torquecars.com/volkswagen/1-4-tsi-tfsi-twincharge-tuning.php), [Wikipedia, EA211](https://en.wikipedia.org/wiki/Volkswagen_EA211_engine)
- Timeline: the Mk7 premiered on 4 September 2012 and reached German dealers on 10 November 2012; one source says Mk6 production ended at the end of 2012. [snippet] — [Wikipedia, Volkswagen Golf Mk7](https://en.wikipedia.org/wiki/Volkswagen_Golf_Mk7), [Volkswagen Newsroom, Golf 7](https://www.volkswagen-newsroom.com/en/golf-7th-generation-2012-2019-17912)
- A VCDS Auto-Scan prints the VIN, chassis type and each module's part number, and [01] shows the engine ECU identification. [fetched, general] — [VCDS manual, Auto-Scan](https://www.ross-tech.com/vcds/tour/autoscan.php)

### Inferences
- Quick identification order for the owner: (1) VIN characters 7-8: 1K = Mk5/Mk6 platform (EA111, chain), AU = Mk7 (EA211, belt); (2) engine code on the data sticker in the service book or on the engine: CAXA/CAVD/CTHD = chain, CMBA/CPVA/CHPA/CPTA/CZxx = belt; (3) the 160 PS twincharger never existed in the Mk7, so a 160 PS car is a Mk6.
- European Mk6 hatch production ended around the end of 2012, so a "2013" Mk6 is plausible as a late-registered car or in a market where the Mk6 stayed on sale longer (several Latin American markets received the Mk7 later). I did not find a source for Latin American sale dates.
- All Mk6-specific byte/bit and group numbers in sections 2-3 should not be applied to a Mk7; the Mk7's values come from different modules and named channels.

### Gaps
- No VW primary document (self-study programme text) was retrieved to quote the belt-drive statement or a belt replacement interval for the EA211.
- Exact sticker locations on the Golf Mk6 body (boot floor/spare wheel well) were not confirmed by a source; only the service-book copy and the engine sticker were.
- Mk7 security codes are community-sourced and module/software dependent.
