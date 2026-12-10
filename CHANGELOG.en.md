# Changelog

> [🇩🇪 Deutsch (primary)](CHANGELOG.md) · 🇬🇧 **English**

All notable findings during the reverse engineering of the Gilles Touch Modbus map.

## [0.12.2] — 2026-12-10 — Third-party finding: message 28 "Material Deckelschalter"

**Third-party finding from [PR #3](https://github.com/mschabhuettl/gilles-hpk-ra-modbus/pull/3):** On another installation, REG46 read 28 during a real event while the message was "Material Deckelschalter" (fuel lid switch). This supports the mapping of REG46 as the message number. The code has not occurred on the reference installation so far; it is therefore marked as a third-party finding and has not been compared on that Touch. Register map and findings are updated in German and English.

**Home Assistant:** The plant state shows plain text for code 28. The fault notification still fires for this code because an open fuel lid requires attention. Specification 0.2.0 remains unchanged; the code follows in the next edition.

## [0.12.1] — 2026-12-10 — Specification 0.2.0 as a pure interface description

[Specification 0.2.0](docs/spec/README.en.md) replaces edition 0.1.0. All references to Home Assistant are removed; notes on polling rhythm and O₂ evaluation are phrased as neutral client rules. Content at evidence baseline 0.12.0: REG58/60/62 in whole percent, REG46 verified as message number and REG78 as return pump, candidates for REG68, REG70, REG72 and REG76 refined. Grades are now 27 V, 9 H, 4 U. No new measurements; private operating data remain unpublished.

## [0.12.0] — 2026-12-10 — Touch comparison: message number and return pump confirmed

**Confirmed on the Touch (strictly read-only, operated by the owner):** REG46 is the number of the active boiler message – 0 none, 35 "Brennraumtür ist offen", 43 "Kesseltemperatur erreicht", 61 "Puffertemperatur erreicht"; the numbers match the message list. REG78 is the return pump; the standby pulses match the configured overrun of the residual-heat function. Both raised to ✓✓. The parameter registers and the standby values of the actual/target page match Modbus.

**From the full recorder history:** REG76 pulses after roughly one hour of accumulated burner runtime and additionally once a day at a fixed time – new candidate ash discharge, unconfirmed. REG72 is active exactly once per start during ignition without exception (✓). Code 10 is rare and occurred only in the shutdown path with message 43. The constant O₂ value in standby is an idle value of the unheated lambda probe.

**Home Assistant:** message 43 is treated as a normal state with plain text and no longer triggers a fault notification; the REG78 entities keep their historical names, entity IDs and `unique_id` but represent the return pump. **Third-party finding:** the independent project [viltie/gilles-modbus-ha](https://github.com/viltie/gilles-modbus-ha) builds on this register map and reports REG70 as fuel store temperature (×0.1 °C) for a second installation, and independently code 61 as "Puffertemperatur erreicht". REG70 is listed here as an unconfirmed candidate because it stays zero on the reference installation.

Still open: the comparisons during regulation (REG56, REG68, intermediate fan values) and the actuator indicators for REG72 and REG76. Private operating data and screenshots remain unpublished.

## [0.11.0] — 2026-12-10 — Air values in whole percent, new candidates and notifications

**Correction:** REG58/60/62 (primary air, secondary air, induced draft actual) carry whole percent. The HA scale ×0.1 was too small by a factor of 10 and is now ×1. Evidence: the raw values hit the configured maxima exactly during regulation, the minima exactly during post-purge and read 100 during the door code. Entity IDs are unchanged; long-term statistics contain a step at the changeover.

**New candidates from passive evaluation:** REG68 as "aktuelle Einschubmenge" (current feed rate) in tenths of a percent (saturating at 1000), REG72 as "ignition active", REG78 as boiler-circuit/bypass pump. REG46 behaves like the status-line message code (0 during the cycle, 61 between cycles, 35 with the door open). The durations of pre-purge, ignition, burn-in and post-purge match the parameters; code 9 is post-purge, code 5 the wait for flame detection. REG76 was undersampled at the previous interval and is now read every five seconds. The candidates remain unconfirmed until compared with the Touch; no confidence level was raised.

**Notifications in Home Assistant:** a replacement for the controller's built-in e-mail service, which may stop delivering depending on the mail provider. New: a daily status report, six adjustable limits with hold times, fault and change notifications (unknown codes, door, operating mode, parameter changes), a single delivery script and the "Meldungen" dashboard view. Strictly read-only; no boiler registers are written.

`scripts/validate_config.py` additionally checks `scripts.yaml`. Register map, findings and guide updated in German and English. Specification 0.1.0 remains unchanged at the 0.9.1 evidence baseline and still lists the old scaling question for REG58/60/62. Private operating data remain unpublished.

## [0.10.0] — 2026-11-27 — Unofficial interface specification

Added [specification 0.1.0](docs/spec/README.en.md) as German and English PDFs with a LaTeX source archive. The document version is independent of the project version. The read-only profile covers addressing, MBAP, int32 decoding, all 40 known logical values and the limits of state and scale interpretations.

Both language editions generate their register tables from the same `registers.json`. Synthetic messages and decoder vectors support offline checks without a device connection. This edition consolidates the existing 0.9.1 evidence baseline only; no new measurements, register mappings or confidence upgrades. Private raw data remain unpublished.

Qualified older absolute claims in the README, controller overview and methodology: unmapped quantities do not establish general inaccessibility; door indication, function support, export completeness and TCP behavior remain limited to the available observations.

## [0.9.1] — 2026-11-22 — Natural burner cycles checked

Checked the running diagnostic minimum and start counting against complete recorded burner cycles. The temperature warning remained off where recovery satisfied the threshold. No qualifying alarm case occurred, so this does not test the activation delay or active hysteresis under fault conditions. Observed data gaps occurred outside burner cycles; a loss of data during active diagnostics still needs a separate check.

In the checked histories, the O₂ source accepts only updated heating-phase readings. Its minimum persists during standby, follows the rolling window and becomes unavailable for invalid inputs. Low O₂ values also occur during heating and must not be discarded indiscriminately as standby or invalid readings. Clarified dashboard text and both documentation languages; replaced the obsolete note about still awaiting first heating samples.

The REG56 model remains supported and different shutdown sequences are documented. No new confirmation of register meanings or scaling, no changes to diagnostic parameters or boiler control. The linked website articles were synchronized in German and English. Private operating data remain unpublished.

Scope and limits: [HA_VALIDATION](docs/HA_VALIDATION.en.md).

## [0.9.0] — 2026-11-16 — Warm-start diagnostics and heating-phase O₂

The temperature advisory now compares the rise with the lowest boiler reading recorded since a valid observed start. The original initial reading remains separate. Recovery after initial cooling can therefore satisfy a warm start's rise criterion; failure to regain the warm starting value no longer leaves that criterion unsatisfied by itself. Trend hysteresis and a five-minute activation delay suppress brief fluctuations. Standby, restart or invalid raw inputs still invalidate the diagnosis. This remains a startup diagnostic, not proof of flame or measured heat output.

A new template source accepts O₂ only in regulation phase `7` and after an O₂ state update since entry into that phase. Outside the heating phase, valid inputs produce `unknown`; invalid inputs produce `unavailable`. A new statistics helper calculates the minimum over the rolling window. Genuine heating samples may remain available during standby until their age expires. The dashboard uses this metric and explains missing initial data. The raw sensor, old unfiltered minimum and their histories remain intact; no retrospective data correction is performed.

Broader passive analysis again supports the interpolated REG56 O₂-target model. Simultaneous nonzero comparison with Touch remains outstanding; no confidence level is upgraded. Manufacturer context explains O₂ targets at minimum/maximum output. Register map, findings, installation/migration instructions and examples are updated in German and English. Air scales, unresolved codes and boiler control remain unchanged. Private operating data is not published.

Validation and its limits: [HA_VALIDATION](docs/HA_VALIDATION.en.md).

## [0.8.0] — 2026-10-23 — Temperature trend, data gaps and start counting

Temperature diagnostics now also use a native derivative helper smoothed over ten minutes. After the existing waiting period, insufficient rise from the initial reading only raises the advisory when the current trend is also below `minimum rise / 30 minutes`. This accounts for warm starts that initially cool and then heat again. Periodic recalculation lets old positive trends decay when the source remains unchanged. The rule remains a diagnostic heuristic, not proof of flame, heat output or efficiency.

The ongoing diagnosis is now also invalidated when any of the 40 required raw readings is missing or nonnumeric. Recovered data does not reactivate an old start baseline. The dashboard wording now means “40 readings present”; it does not establish a recent Modbus response.

The rolling 24-hour start count already corrected in the live installation is now included as a portable SQL definition. It counts recorded direct `0→1` transitions within `(now−24 h, now]`, excluding reconnections. The old statistics helper is no longer created; Recorder gaps remain a limitation. Existing entity IDs, counter values and histories are preserved. The examples now contain 35 native helpers plus one SQL sensor and still four automations.

Updated dashboard, installation/migration instructions and register notes. No uncertain register identity or scale is changed. Modbus polling intervals and boiler control remain unchanged. Private telemetry and operating timestamps are not published.

Validation: final check results are recorded in [HA_VALIDATION](docs/HA_VALIDATION.en.md).

## [0.7.0] — 2026-09-25 — Additional phases and status codes

Documented REG42 code `10` and REG46 code `43` as newly observed codes without assigning physical meanings. Another recorded shutdown path contains `7→9→10→0`; polling cannot exclude a very short unrecorded intermediate phase. Code 43 can persist into standby and must not be equated with the later disappearance of the boiler target.

Added phase 10 to phase text, the cycle binary sensor, today/7-day cycle duration, coverage and diagnostic logging. Status 43 remains neutral; status 61 is labeled as a provisional message association. The indirect door indicator remains unknown for code 43. Existing IDs, raw scales and polling intervals are preserved.

A further trace supports the REG56 O₂-target hypothesis and REG72's ignition association. REG76 can pulse in standby. Heat redistribution during REG78 active intervals supports a pump/release hypothesis; physical identity remains unresolved. No register confidence level is upgraded.

Clarified statistics limits: observed codes are not the same as uninterrupted communication, sample time span does not prove communication continuity, and a cycle crossing midnight is not another daily start. The rolling 24-hour start-counter defect remains unresolved. Dashboard guidance is updated; specific operating histories remain private.

Validation: repository configuration validation and Python compilation passed; phase and status templates, including unknown/unavailable inputs, checked with HA's renderer. Live configuration check and template reload succeeded; helpers, observation automation and dashboard read back. No changes to Modbus queries or boiler control.

## [0.6.1] — 2026-09-24 — Touch diagnostic pages compared

Rechecked ten previously mapped parameters against Touch and HA; their scales agree. The newly identified actual/target page provides a specific comparison for REG56 (O₂ target) and REG68 (“aktuelle Einschubmenge”, current feed amount). Matching standby zero values are insufficient for verification; confidence counts remain unchanged.

Corrected REG64 documentation: zero does not automatically mean that the operating mode is disabled. Contact indications, function enables and actual motor states are distinguished; existing cleaning parameters do not establish a cleaning cycle. The Touch ignition counter's reset scope and Modbus addresses for the additional displayed quantities remain unresolved.

Anonymized documentation only; no new private parameter values, readings, runtimes, images or operating timestamps published. HA runtime configuration and counters are unchanged.

## [0.6.0] — 2026-09-24 — Anonymized register findings and statistics guidance

Added anonymized findings and open checks in [REGISTER_FINDINGS](docs/REGISTER_FINDINGS.en.md). Private measurements, operating timestamps and screenshots are excluded from publication.

REG56 follows a candidate O₂ target interpolated from exhaust temperature and configured O₂ parameters; it remains strongly suspected pending a Touch comparison. REG68 is nonmonotonic rather than a cumulative counter. REG72 is associated with ignition. REG76 can be active. Extended REG78 active intervals contradict its previously verified ash-motor interpretation. REG46=61 is a candidate for “buffer temperature reached”, not a general indicator of operating mode 3. Existing HA register scales and entity identities are preserved; the logger labels unresolved values and displays REG56 without assuming a percentage conversion.

Live and portable dashboards mark unresolved semantics and the unreliable rolling 24-hour start count. Four extrema helpers now allow 10,000 instead of 4,000 samples. The sparse start-counter defect remains open pending separately validated event counting. Existing diagnostic logging now includes mode, REG46, boiler target, return temperature and REG78. The ash automation still counts observed REG78 rising edges; its description is clarified.

HA changes were saved and read back; the configuration check produced no new configuration errors in the queried system log. Offline consistency validation, Python compilation and isolated logger-formatting checks without a Modbus connection passed. No boiler registers were written, no burner cycle was initiated and no counters were reset. `AGENTS.md` now records the requirement to anonymize public updates.

## [0.5.0] — 2026-09-07 — Operating diagnostics and cleanup

- Removed 14 orphaned register entries after checking active helpers, automations, dashboards, YAML and AppDaemon. Recorder history was retained.
- Expanded native helpers from 23 to 35 and automations from two to four. Added advisory flags for frequent observed starts, a long startup phase, insufficient boiler temperature rise and implausible temperatures; thresholds remain editable in HA.
- Startup diagnostics require an observed 0→1 transition. Restart, standby or missing phase data invalidate the current diagnostic cycle. Startup includes pre-purge and both ignition phases; temperature rise is checked after 30 minutes only in phases 6 and 7.
- During normal firing, register snapshots are recorded in the activity log every five minutes and at phase transitions. Synchronized Touch verification remains pending; no firing cycle was initiated and no register semantics changed.
- Verified the `Starts` and `Vorgänge` statistics units without conflicts. Kept the TCP mitigation from 0.4.0; no new long-term reliability claim.
- Live HA configuration check and offline reference validation passed: 40 raw sensors, 49 YAML entities, 35 helpers, four automations and 78 dashboard references. New firing diagnostics remain untested during combustion because the boiler was in standby.

## [0.4.0] — 2026-09-07 — Home Assistant synchronized

- Measured the reference installation's TCP idle limit twice: 3.010 and 3.060 seconds. HA now reads REG42 every two seconds with 200 ms spacing between requests. The short follow-up had no gaps; long-term validation remains open.
- Removed ineffective HA YAML `retries: 1` and documented the distinction from the standalone Python client.
- Added availability checks to seven state templates; data loss no longer appears as standby, normal state or a closed door.
- Replaced invalid `gilles-derived.yaml` with `gilles_derived.yaml`. Added portable definitions for 23 native helpers, two counter automations and existing entity IDs.
- Synchronized the dashboard with 69 resolved entity references, operating statistics, data coverage and observed start/ash counters. Removed unsupported pellet-consumption, efficiency and modulation estimates.
- Preserved raw-sensor identities and scales. REG62 scaling remains open pending another synchronized Touch comparison; no new register meanings are claimed.
- Added German/English installation, migration and measurement documentation. Recorded the standing per-change repository synchronization workflow in `AGENTS.md`.
- Corrected the scripts' `device_id=` minimum dependency to `pymodbus>=3.10.0,<4`; added an offline HA example consistency check.

## [0.3.0] — 2026-05-20 — Burner cycle observed

A complete burner cycle (pre-purge → ignition → initial combustion → full load heating → burn-out → cooldown) was observed with synchronized Touch screenshots and Modbus logging. This revealed almost the entire map.

### Newly verified (✓✓)

- **REG[42]** `BrennPhase` — burner cycle phase as enum with codes 0/1/3/5/6/7/8/9 (previously: "always 0")
- **REG[58]** `PrimaerIst` — primary air actual live (previously: suspected REG[56], which was wrong)
- **REG[60]** `SekundaerIst` — secondary air actual live (previously suspected, now confirmed — always 0% in this installation)
- **REG[62]** `SaugzugIst` — **IMPORTANT CORRECTION**: induced draft actual, NOT combustion chamber door (see below)
- **REG[66]** `AbgasSoll_Live` — active flue gas setpoint: 90°C standby / 240°C during burn
- **REG[78]** `AscheaustragungAktiv` — ash discharge running (1=active, 0=pause), 30-second spike matches exactly `sAschenaustrDauer`

### Extended

- **REG[44]** BoilerStatus: new code **5 = Automatik** identified. Touch dropdown shows 7 possible modes; 3 of them now verified.
- **REG[64]** KesselSoll_Live: third value **80°C** in BoilerStatus=3 (buffer charge setpoint). Previously known: 70°C night / 75°C day / 0°C disabled / **new**: 80°C buffer.

### Correction (breaking change in map semantics)

**REG[62] is NOT the combustion chamber door.** The observation in v0.2.0 ("door open → REG[62]=100") was coincidental: opening the combustion door automatically forces the induced draft to 100% (safety smoke extraction). During the burner cycle REG[62] clearly tracked Saugzug values (71%, 76%, 80%, 100%) matching the Touch display.

The combustion chamber door itself is **not directly** exported via Modbus — only indirectly visible through REG[46]=35.

**Impact on existing HA integrations:**
- Sensor `sensor.gilles_brennraumtur_raw` was renamed to `sensor.gilles_saugzug_ist`
- Binary sensor `binary_sensor.gilles_brennraumtur` now derives from REG[46]=35 instead of REG[62]>0
- Previous Saugzug-Ist sensor (REG[60]) is now correctly `sensor.gilles_sekundaer_ist`

### Partially understood

- **REG[56]** — Brief 30-second spike to 103 (= 10.3%?) at Heizen→Ausbrennen transition. Function unclear.
- **REG[68]** — Rises during heating phase from 500 to 600 in irregular steps. Possibly pellet feed or burn-time counter.
- **REG[72]** — Binary flag (0/1), toggles several times per burner cycle. Likely Zellenrad (rotary feeder) status visible on Touch as colored square.

### Tool updates

- Logger v3.1: updated labels with BrennPhase enum, plain-text for REG[44] codes (Handbetrieb/Puffer-Boiler/Automatik), corrected register assignments
- HA modbus.yaml: all 5 affected sensors renamed + new template sensors for BrennPhase plain text

## [0.2.0] — 2026-05-20 — Extended identification

### Newly verified registers

- **REG[20]** `sAschenaustrDauer` (Ash discharge duration, 30 sec)
- **REG[50]** `AbgasTemp_Ist` — flue gas temperature live (correction)
- **REG[52]** `RuecklaufTemp_Ist` — return temperature live (correction)

### REG[64] additional verification

Observed automatic transition from 75.0°C → 70.0°C exactly at the transition point from day to night setpoint — matching the setback period configured at the Touch.

### Negatively verified

The following were confirmed **not in the map** through targeted tests:
- Heating circuit setpoints, DHW modes, buffer tank temperatures
- Boolean configuration flags
- HZS expansion modules (all 48 configured as "not defined")

### New tooling

- `gilles_logger.py` v3 with plain-text display, noise filtering, CSV output

### Bilingual documentation

- All documents available in German (primary) and English (`*.en.md`)

## [0.1.0] — 2026-05-19 — Initial map

### Confirmed registers

22 registers including sProzFoerderSchnecke, sPrimaerMax/Min, sSaugzugMax, sO2Max/Min, sKesselSollTag/Nacht, sAschenaustrPause, sZuendEinschub, sTempDiffStart/Stop, sAbgasTempSollMin, plus live measurements for boiler temperature and O₂.

### Strongly suspected

REG[6], [8], [12], [24], [32] via value match.

### Initial tooling

- pymodbus-based logger and snapshot
- HA Modbus integration with 40 sensors
- HA Lovelace dashboard with detective view

