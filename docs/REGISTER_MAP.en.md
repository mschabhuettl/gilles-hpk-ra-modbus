# Gilles Touch Modbus Register Map

> [🇩🇪 Deutsch (primary)](REGISTER_MAP.md) · 🇬🇧 **English**

**Status:** Extended passive analysis; historical Touch identifications retained with explicit uncertainty
**Controller firmware:** LASAL II v5.36.4 (10.01.2024)
**Confidence levels:** ✓✓ = empirically verified · ✓ = strongly indicated by value match · ? = unknown

The [unofficial specification 0.2.0](spec/README.en.md) consolidates this read-only profile as PDF and LaTeX source, including the data format and synthetic test vectors. It uses the 0.12.0 evidence baseline and makes no reference to any particular client software.

## Status

| Confidence | Count | Meaning |
|---|---:|---|
| ✓✓ | 25 | Identified; REG58/60/62 scaling corrected to ×1 in 0.11.0 |
| ✓ | 9 | Strong hypothesis, now including REG56 as a calculated O₂ target |
| ? — nonzero observed | 4 | REG68, REG72, REG76, REG78 |
| ? — only zero observed | 2 | REG70, REG74; purpose remains unknown |
| **Total** | **40** | |

The [anonymized register findings](REGISTER_FINDINGS.en.md) supersede the former claims that REG56 only pulses, REG68 is a counter, REG76 is inactive, and REG78 is a verified ash motor. A confidence mark describes the functional identification, not automatic confirmation of every scale or firmware variant.

## Connection details

| Setting | Value |
|---|---|
| Protocol | Modbus TCP |
| Port | 502 |
| Slave ID | 1 |
| Function code | 03 (Read Holding Registers) only |
| Register count | 80 (= 40 × int32) |
| Data type | int32, high word first (big-endian) |
| Address base | 0-indexed |

**Important:** All values are 32-bit integers stored across two 16-bit registers. To read value at logical position N, read holding registers at addresses N×2 and N×2+1, then combine as `(reg[N*2] << 16) | reg[N*2+1]`.

**Bus quirks:** Connection closure was observed after Modbus exceptions. The reference installation also closes TCP after about three seconds without a request (measured twice). The standalone logger reconnects for each reading and sets `retries=1` on its client. HA 2026.9.1 sets retries internally; YAML `retries: 1` does not override them. HA now reads REG42 every two seconds. [Measurements and configuration](HA_VALIDATION.en.md).

## ⚠️ Important correction (v0.3.0)

**REG[62] is NOT the combustion chamber door**, it's **SaugzugIst** (induced-draft fan actual %). The misidentification in v0.1.0/v0.2.0 happened because opening the combustion chamber door automatically forces the induced draft to 100% (safety smoke extraction). During the observed burner cycle REG[62] clearly tracked Saugzug values like 71%, 76%, 80% — matching the Touch display.

The combustion chamber door itself is **not directly** exported via Modbus — it is only indirectly visible via REG[46]=35.

**Scale correction (v0.11.0):** REG58/60/62 carry **whole percent (scale ×1)**. The former HA scale ×0.1 displayed one tenth of the real value. Passive anchors: during regulation the raw values of REG58 and REG62 settle exactly on their configured maxima (REG2 and REG10, both ×0.1) and during post-purge exactly on their minima (REG4 and REG12); REG62 reads 100 while door code REG46=35 is active. This agrees with the historical Touch percentages. REG60 stayed at zero; its scale follows by analogy only. A simultaneous Touch comparison at intermediate values remains a useful cross-check.

## Register table

| Addr | Name | Type | Scale | Unit | Confidence | Notes |
|------|------|------|-------|------|------------|-------|
| 0  | `sProzFoerderSchnecke`     | int32 | ×0.1 | %  | ✓✓ | Conveyor screw % (Touch: 40%) |
| 2  | `sPrimaerMax`              | int32 | ×0.1 | %  | ✓✓ | Primary air max (Touch: 70%) |
| 4  | `sPrimaerMin`              | int32 | ×0.1 | %  | ✓✓ | Primary air min (Touch: 35%) |
| 6  | `sSekundaerMax`            | int32 | ×0.1 | %  | ✓ | Secondary air max |
| 8  | `sSekundaerMin`            | int32 | ×0.1 | %  | ✓ | Secondary air min |
| 10 | `sSaugzugMax`              | int32 | ×0.1 | %  | ✓✓ | Induced draft max |
| 12 | `sSaugzugMin`              | int32 | ×0.1 | %  | ✓ | Induced draft min |
| 14 | `sO2Max`                   | int32 | ×0.1 | %  | ✓✓ | O₂ target at maximum output (full load) |
| 16 | `sO2Min`                   | int32 | ×0.1 | %  | ✓✓ | O₂ target at minimum output (part load) |
| 18 | `sKesselSollTag`           | int32 | ×0.1 | °C | ✓✓ | Boiler setpoint day (Touch: 75°C) |
| 20 | `sAschenaustrDauer`        | int32 | ×0.1 | s  | ✓✓ | Ash discharge duration (Touch: 30 sec) |
| 22 | `sAschenaustrPause`        | int32 | ×1   | min| ✓✓ | Ash discharge pause (Touch: 15 min) |
| 24 | `sStartSekundaer`          | int32 | ×0.1 | %  | ✓ | Secondary start value |
| 26 | `sZuendEinschub`           | int32 | ×0.1 | s  | ✓✓ | Ignition feeder duration (Touch: 75 sec) |
| 28 | `sTempDiffStart`           | int32 | ×0.1 | °C | ✓✓ | Temp diff start (Touch: 5°C) |
| 30 | `sTempDiffStop`            | int32 | ×0.1 | °C | ✓✓ | Temp diff stop (Touch: 3°C) |
| 32 | `sTempDiffTeillast`        | int32 | ×0.1 | °C | ✓ | Temp diff partial load |
| 34 | `sKesselSollNacht`         | int32 | ×0.1 | °C | ✓✓ | Boiler setpoint night (Touch: 70°C) |
| 36 | `sAbgasTempSollMin`        | int32 | ×0.1 | °C | ✓✓ | Flue gas setpoint min (Touch: 90°C) |
| 38 | `sAbgasTempMax`            | int32 | ×0.1 | °C | ✓ | Flue gas max (240°C) |
| 40 | `sAbgasTempMaxLimit`       | int32 | ×0.1 | °C | ✓ | Flue gas hard limit (270°C) |
| **42** | **`BrennPhase`**       | int32 | enum | —  | ✓✓ | **Burner cycle phase** (see enum below) |
| **44** | **`BoilerStatus`**     | int32 | enum | —  | ✓✓ | Boiler operating mode (see enum below) |
| 46 | `MeldungsNr` | int32 | enum | — | ✓✓ | Number of the currently active boiler message, identical to the number in the Touch message list: 0 = no message, 35 = "Brennraumtür ist offen" (door open), 43 = "Kesseltemperatur erreicht" (boiler temperature reached), 61 = "Puffertemperatur erreicht" (buffer temperature reached). All four compared on the Touch (0.12.0). Third-party finding from another installation ([PR #3](https://github.com/mschabhuettl/gilles-hpk-ra-modbus/pull/3)), not yet seen on the reference installation: 28 = "Material Deckelschalter" (fuel lid switch). Four-digit messages of the heating-circuit and buffer modules have not appeared in this register so far. Not a bitfield. |
| **48** | **`KesselTemp_Ist`**   | int32 | ×0.1 | °C | ✓✓ | Boiler temperature (live) |
| **50** | **`AbgasTemp_Ist`** | int32 | ×0.1 | °C | ✓✓ | Flue gas temperature (live). |
| **52** | **`RuecklaufTemp_Ist`**| int32 | ×0.1 | °C | ✓✓ | Return temperature (live) |
| **54** | **`O2_Ist`**           | int32 | ×0.1 | %  | ✓✓ | Raw residual-oxygen reading. Very low values also observed within phase 7; their magnitude alone does not identify an inactive sensor. HA filters by phase, not an additional O₂ lower cutoff. Standby values remain excluded; measurement validity and physical cause are not established. |
| 56 | `?O2Soll_Live` | int32 | ×0.1? | %? | ✓ | The flue-gas-dependent O₂ target model was closely supported again in a further burner cycle; zero outside regulation. Nonzero comparison on the Touch actual/target page still open. |
| **58** | **`PrimaerIst`** | int32 | ×1 | % | ✓✓ | Primary air actual. Scale corrected in 0.11.0: whole percent, bounded by REG4/REG2. |
| **60** | **`SekundaerIst`** | int32 | ×1 (by analogy) | % | ✓✓ | Secondary air actual – stays 0 on this installation (Touch shows 0% throughout); scale therefore only by analogy with REG58/62. |
| **62** | **`SaugzugIst`** | int32 | ×1 | % | ✓✓ | Induced draft actual. Scale corrected in 0.11.0: whole percent, bounded by REG12/REG10; 100 during the door code. |
| **64** | **`KesselSoll_Live`**  | int32 | ×0.1 | °C | ✓✓ | Active boiler target; can be zero in standby while Puffer/Boiler mode remains selected. |
| **66** | **`AbgasSoll_Live`** | int32 | ×0.1 | °C | ✓✓ | Active flue gas target. Starts regulation at the flue gas maximum (REG38), is reduced as the boiler approaches its setpoint and drops to the minimum (REG36) shortly before burn-out. No simple linear relation to boiler temperature. |
| 68 | `?EinschubAktuell` | int32 | ×0.1? | %? | ? | Moves in steps of ten between 0 and exactly 1000 and saturates there – consistent with 0.0…100.0 %. Ramps up after burn-in, then modulates together with the flue gas target; occasional zero samples at very low O₂. Candidate: Touch value "aktuelle Einschubmenge" (current feed rate). Touch comparison open; not a consumption counter. |
| 70 | `?BunkerTemp` | int32 | ×0.1? | °C? | ? | Zero in all observations on the reference installation. An independent project on a second installation (wood-chip boiler) reports the fuel store temperature in tenths of a degree here, with one Touch comparison point ([viltie/gilles-modbus-ha](https://github.com/viltie/gilles-modbus-ha)). Not reproduced here; comparison with the Touch bunker temperature display pending. |
| 72 | `?ZuendungAktiv` | int32 | bool | — | ✓ | High from the start of code 3 until shortly after flame detection (within code 6), exactly once per start; always shorter than the configured maximum ignition time. Without exception across the entire available history. Candidate: "Zündung" (ignition) output. Touch comparison during a start pending. |
| 74 | `?`                        | int32 | ?    | ?  | ? | Always 0 in all observations |
| 76 | `?AscheAktiv` | int32 | bool | — | ? | Short pulses in two patterns: during regulation after roughly one hour of accumulated burner runtime (across cycles), and additionally once a day at a fixed time of day, also in standby. The hit rate under slow polling fits a pulse length close to the configured ash discharge duration (REG20). Candidate: ash discharge; the hourly rhythm fits the configured pause (REG22) if it counts feed runtime. Touch comparison pending. |
| **78** | **`RuecklaufPumpe`** | int32 | bool | — | ✓✓ | Return pump running. Compared on the Touch (0.12.0): actuator indicator "Rücklaufpumpe" active at 1, inactive at 0. Runs during regulation and afterwards in shorter intervals; the standby pulses match the pump overrun of the residual-heat function configured on the Touch. Not an ash motor; historical HA IDs containing `asche…` are retained for compatibility. |

## Enum: `BrennPhase` (REG[42])

Historical phase assignment supplemented by passive observation of code 10. Code 7 also covers modulation, so it is not proof of full load. Code 10 is included as an observed cycle state; neither its purpose nor a possible flame state can be derived from this:

| Code | Phase | Touch display | Typical state |
|------|-------|---------------|---------------|
| 0 | Standby / no burner | — | all blowers 0 |
| 1 | Vorlüften (pre-purge) | "Vorlüften 173" | Saugzug 80%, others 0. Duration matches the pre-purge time parameter. |
| 3 | Zündung (ignition) | "Zündung 589" | Primary 70%, Saugzug 80-100%, O₂ rises to 21%. Fixed initial duration; REG72 high. |
| 5 | Ignition, waiting for flame detection | (between 3 and 6) | Follows the fixed time of code 3 until ignition is detected; may be skipped entirely (`3 → 6`). |
| 6 | Anbrennphase (burn-in) | "Anbrennphase 34" | Saugzug 80%, exhaust rising fast. Duration matches the burn-in time parameter. |
| 7 | Heizen regeln (regulating heat) | "Heizen regeln" | Air values and flue target modulate; O₂ can also reach very low values. |
| 8 | Ausbrennen (burn-out) | "Ausbrennen" | Primary + Saugzug still on, exhaust falling; boiler setpoint zero. Variable duration. |
| 9 | Nachlüften (post-purge) | (after burner off) | Primary air and induced draft at their minimum values. Duration matches the post-purge time parameter. |
| 10 | Unknown cycle state | no Touch comparison yet | rare; observed between code 9 and standby 0 during shutdown, in a cycle that ended with message 43 "Kesseltemperatur erreicht" instead of via burn-out (code 8); not evidence of a flame |

The shutdown path `7 → 9 → 10 → 0` was recorded again in further natural cycles. The path `7 → 9 → 8 → 9 → 0` also appeared, so neither a fixed nor a numerically increasing phase sequence can be assumed. Very brief steps can fall between polls. A code's absence from a recording therefore does not establish its physical absence. Codes 2 and 4 have not been observed; their existence and meaning remain unresolved.

## Enum: `BoilerStatus` (REG[44])

The Touch's dropdown shows 7 modes (Steuerung Aus, Handbetrieb, Zeitbetrieb, Puffer/Boiler, Puffer/Boiler Gluterhaltung, Automatik, Notbetrieb). Of these, 3 are verified:

| Code | Mode | Touch display | KesselSoll_Live (REG[64]) |
|------|------|---------------|---------------------------|
| 1 | Handbetrieb (Manual) | "Handbetrieb" | Day 75°C / Night 70°C |
| 3 | Puffer/Boiler | "Puffer/Boiler" | State-dependent: an active charging target or zero with the burner off. Mode alone does not determine REG64. |
| 5 | Automatik | "Automatik" | Day 75°C / Night 70°C |
| ? | Steuerung Aus (controller off) | not yet observed | — |
| ? | Zeitbetrieb (time mode) | not yet observed | — |
| ? | Puffer/Boiler Gluterhaltung | not yet observed | — |
| ? | Notbetrieb (emergency) | not yet observed | — |

## Active boiler target (REG[64])

A numeric target, not a mode enum. The following nonzero values are historical examples; operating mode, time profile and current demand must be considered separately:

| Value | Meaning |
|-------|---------|
| 70.0°C | Night profile active (= REG[34] sKesselSollNacht) |
| 75.0°C | Day profile active (= REG[18] sKesselSollTag) |
| 80.0°C | Buffer charge setpoint (in BoilerStatus=3) |
| 0.0°C | Also observed with Puffer/Boiler still selected and the burner off; not evidence that the operating mode is disabled. |

## Verified test events

In chronological order of observations:

| Action | Modbus reaction |
|--------|-----------------|
| Switch to Puffer/Boiler mode | REG[44]: 1→3 · REG[46]: 0→61 · REG[64]: 75→0°C |
| Automatic Day→Night transition (setback period begins) | REG[64]: 75.0°C → 70.0°C |
| Historical REG78 pulse | About 30s high; a subsequently observed long high interval challenges the former ash interpretation. Duration match alone did not establish actuator identity. |
| Switch Handbetrieb → Puffer/Boiler before burner cycle | REG[44]: 1→3, REG[64]: 70→80°C |
| Burner starts (pre-purge) | REG[42]: 0→1, REG[62]: 0→80% (Saugzug) |
| Ignition starts | REG[42]: 1→3, REG[54]: 1→21% (O2 rises with fresh air) |
| Combustion chamber door opened during ignition | REG[46]: 0→35, REG[62]: 80→100 (Saugzug to max) |
| Initial combustion phase | REG[42]: 5→6, REG[58]: 0→70 (Primary air) |
| Regulating heat | REG[42]: 6→7, REG[50]: ~30→105°C, REG[66]: 90→240°C, REG[68]: 0→500 |
| Burner stop initiated | REG[44]: 3→1, REG[42]: 7→8 (burn-out) |
| Cooldown phase | REG[42]: 8→9 |

## Not identified in the tested map

Earlier targeted Touch tests produced no attributable Modbus changes for these values. This documents unsuccessful identification, not proof that no encoding can exist:

- Heating circuit setpoints (flow / room temperature) — Touch shows HK1 28°C, HK4 27°C
- DHW mode and temperature — Touch shows DHW 56°C
- Buffer tank temperatures top/bottom — Touch shows 48/39°C
- Bunker temperature
- Operating hours, ignition count
- Combustion chamber door direct signal (only indirectly via REG[46]=35)
- Config flags (External release ignore, Pulsed ignition feed, E-mail enabled, …)
- HZS expansion modules (all 48 configured as "not defined")

## Open questions

| Register | Next evidence needed |
|---|---|
| REG56 | Compare “Restsauerstoff – Soll” on the actual/target page simultaneously during natural regulation with nonzero values. |
| REG58/62 | Scale ×1 passively established and corrected. Cross-check: read the Touch percentage at an intermediate value (neither minimum nor maximum). |
| REG68 | Read "aktuelle Einschubmenge" on the actual/target page during regulation and compare with raw/10; clarify the zero samples. No consumption calculation from it. |
| REG72 | Compare the ignition symbol/output with the flag during a natural start. |
| REG76 | Read the "Informationen" page (ash discharge status) or the "Aschenaustragung" actuator indicator during a pulse; measure the pulse length with fast polling. |
| REG78 | Done (0.12.0): return pump confirmed on the Touch. |
| REG42/44/46 | REG46: codes 0/35/43/61 confirmed on the Touch. Open: Touch burner status for REG42=5 and 10; missing operating modes. |

REG70 and REG74 remained zero in the retrieved history; for REG70 there is the third-party finding (bunker temperature) mentioned above, still to be checked on the reference installation. They are not proven to be permanently inactive or reserved for unused modules.
