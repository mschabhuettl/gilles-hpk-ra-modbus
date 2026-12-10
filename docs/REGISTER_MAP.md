# Gilles Touch Modbus Register-Map

> 🇩🇪 **Deutsch** · [🇬🇧 English](REGISTER_MAP.en.md)

**Stand:** Erweiterte passive Auswertung; historische Touch-Zuordnungen mit ausdrücklich offener Unsicherheit
**Steuerungs-Firmware:** LASAL II v5.36.4 (10.01.2024)
**Vertrauensgrade:** ✓✓ = empirisch verifiziert · ✓ = stark vermutet via Werte-Match · ? = unbekannt

Die [inoffizielle Spezifikation 0.2.0](spec/README.md) bündelt dieses lesende Profil als PDF und LaTeX-Quelle, einschließlich Datenformat und synthetischer Prüfvektoren. Sie basiert auf dem Befundstand 0.12.0 und kommt ohne Bezug auf eine bestimmte Clientsoftware aus.

## Stand

| Vertrauen | Anzahl | Bedeutung |
|---|---:|---|
| ✓✓ | 25 | Identifiziert; Skalierung von REG58/60/62 in 0.11.0 auf ×1 korrigiert |
| ✓ | 9 | Starke Hypothese, einschließlich REG56 als berechneter O₂-Sollwert |
| ? — Wert ungleich null beobachtet | 4 | REG68, REG72, REG76, REG78; für REG68, REG72 und REG78 gibt es jetzt konkrete Kandidaten |
| ? — bisher nur null beobachtet | 2 | REG70, REG74; Funktion weiterhin offen |
| **Summe** | **40** | |

Die [anonymisierte Zusammenfassung der Registerbefunde](REGISTER_FINDINGS.md) ersetzt die früheren Aussagen, REG56 zeige nur einen Impuls, REG68 sei ein Zähler, REG76 sei inaktiv und REG78 sei ein verifizierter Aschemotor. Das Vertrauenszeichen beschreibt die Funktionszuordnung, keine pauschale Bestätigung jeder Skalierung oder Firmwarevariante.

## Verbindungsparameter

| Einstellung | Wert |
|---|---|
| Protokoll | Modbus TCP |
| Port | 502 |
| Slave-ID | 1 |
| Function Code | nur 03 (Read Holding Registers) |
| Anzahl Register | 80 (= 40 × int32) |
| Datentyp | int32, High Word zuerst (big-endian) |
| Adress-Basis | 0-indiziert |

**Wichtig:** Alle Werte sind 32-bit Integers, gespeichert über zwei 16-bit Register. Um den logischen Wert N zu lesen, lese die Register an Adresse N×2 und N×2+1 und kombiniere als `(reg[N*2] << 16) | reg[N*2+1]`.

**Bus-Eigenheiten:** Nach Modbus-Exceptions wurde ein Verbindungsende beobachtet. Zusätzlich schließt die Referenzanlage TCP nach etwa drei Sekunden ohne Anfrage (zweimal gemessen). Der Python-Logger verbindet pro Abfrage neu und setzt `retries=1` direkt am Client. HA 2026.9.1 setzt Wiederholungen dagegen intern; die YAML-Zeile `retries: 1` wirkt dort nicht. REG42 wird in HA alle zwei Sekunden gelesen. [Messung und Konfiguration](HA_VALIDATION.md).

## ⚠️ Wichtige Korrektur (v0.3.0)

**REG[62] ist NICHT die Brennraumtür**, sondern **SaugzugIst** (Saugzug-Drehzahl Ist in %). Der Beobachtungsfehler in v0.1.0/v0.2.0 entstand, weil beim Öffnen der Brennraumtür der Saugzug automatisch auf 100% fährt (Sicherheits-Rauchabzug). Beim Brennzyklus zeigte REG[62] dann eindeutig die Werte 71%, 76%, 80% — passend zur Touch-Anzeige des Saugzugs.

Die Brennraumtür selbst ist **nicht direkt** in der Modbus-Map exportiert, sondern nur indirekt über REG[46]=35 erkennbar.

**Skalierungskorrektur (v0.11.0):** REG58/60/62 liefern **ganze Prozent (Skala ×1)**. Die frühere HA-Skalierung ×0,1 zeigte ein Zehntel des tatsächlichen Werts. Passive Anker: Im Regelbetrieb läuft der Rohwert von REG58 und REG62 genau in den jeweils eingestellten Maximalwert (REG2 bzw. REG10, beide ×0,1) und im Nachlüften genau auf den jeweiligen Minimalwert (REG4 bzw. REG12); während des Türcodes REG46=35 steht REG62 auf 100. Das deckt sich mit den historischen Touch-Prozentwerten. REG60 blieb null; seine Skala folgt nur der Analogie. Ein gleichzeitiger Touch-Abgleich bei Zwischenwerten bleibt als Gegenprobe sinnvoll.

## Register-Tabelle

| Adr. | Name | Typ | Skala | Einheit | Vertrauen | Notizen |
|------|------|-----|-------|---------|-----------|---------|
| 0  | `sProzFoerderSchnecke`     | int32 | ×0.1 | %  | ✓✓ | Förderschneckenleistung (Touch: 40%) |
| 2  | `sPrimaerMax`              | int32 | ×0.1 | %  | ✓✓ | Maximale Primärluft (Touch: 70%) |
| 4  | `sPrimaerMin`              | int32 | ×0.1 | %  | ✓✓ | Minimale Primärluft (Touch: 35%) |
| 6  | `sSekundaerMax`            | int32 | ×0.1 | %  | ✓ | Maximale Sekundärluft |
| 8  | `sSekundaerMin`            | int32 | ×0.1 | %  | ✓ | Minimale Sekundärluft |
| 10 | `sSaugzugMax`              | int32 | ×0.1 | %  | ✓✓ | Maximaler Saugzug |
| 12 | `sSaugzugMin`              | int32 | ×0.1 | %  | ✓ | Minimaler Saugzug |
| 14 | `sO2Max`                   | int32 | ×0.1 | %  | ✓✓ | O₂-Soll bei maximaler Leistung (Volllast) |
| 16 | `sO2Min`                   | int32 | ×0.1 | %  | ✓✓ | O₂-Soll bei minimaler Leistung (Teillast) |
| 18 | `sKesselSollTag`           | int32 | ×0.1 | °C | ✓✓ | Kessel-Solltemperatur Tag (Touch: 75°C) |
| 20 | `sAschenaustrDauer`        | int32 | ×0.1 | s  | ✓✓ | Ascheaustragung Dauer (Touch: 30 Sek) |
| 22 | `sAschenaustrPause`        | int32 | ×1   | min| ✓✓ | Ascheaustragung Pause (Touch: 15 Min) |
| 24 | `sStartSekundaer`          | int32 | ×0.1 | %  | ✓ | Sekundär-Startwert |
| 26 | `sZuendEinschub`           | int32 | ×0.1 | s  | ✓✓ | Zündeinschubdauer (Touch: 75 Sek) |
| 28 | `sTempDiffStart`           | int32 | ×0.1 | °C | ✓✓ | Temperaturdifferenz Start (Touch: 5°C) |
| 30 | `sTempDiffStop`            | int32 | ×0.1 | °C | ✓✓ | Temperaturdifferenz Stop (Touch: 3°C) |
| 32 | `sTempDiffTeillast`        | int32 | ×0.1 | °C | ✓ | Temperaturdifferenz Teillast |
| 34 | `sKesselSollNacht`         | int32 | ×0.1 | °C | ✓✓ | Kessel-Solltemperatur Nacht (Touch: 70°C) |
| 36 | `sAbgasTempSollMin`        | int32 | ×0.1 | °C | ✓✓ | Abgastemp-Sollwert Min (Touch: 90°C) |
| 38 | `sAbgasTempMax`            | int32 | ×0.1 | °C | ✓ | Abgastemp-Maximum (240°C) |
| 40 | `sAbgasTempMaxLimit`       | int32 | ×0.1 | °C | ✓ | Abgastemp-Sicherheitslimit (270°C) |
| **42** | **`BrennPhase`**       | int32 | enum | —  | ✓✓ | **Brennzyklus-Phase** (siehe Enum unten) |
| **44** | **`BoilerStatus`**     | int32 | enum | —  | ✓✓ | Kessel-Betriebsmodus (siehe Enum unten) |
| 46 | `MeldungsNr` | int32 | enum | — | ✓✓ | Nummer der aktuell anstehenden Kesselmeldung, identisch mit der Nummer in der Meldungsliste des Touch: 0 = keine Meldung, 35 = „Brennraumtür ist offen“, 43 = „Kesseltemperatur erreicht“, 61 = „Puffertemperatur erreicht“. Alle vier am Touch abgeglichen (0.12.0). Fremdbefund von einer anderen Anlage ([PR #3](https://github.com/mschabhuettl/gilles-hpk-ra-modbus/pull/3)), an der Referenzanlage bisher nicht aufgetreten: 28 = „Material Deckelschalter“. Vierstellige Meldungen der Heizkreis- und Puffermodule erschienen bisher nicht in diesem Register. Kein Bitfeld. |
| **48** | **`KesselTemp_Ist`**   | int32 | ×0.1 | °C | ✓✓ | Kesseltemperatur (live) |
| **50** | **`AbgasTemp_Ist`** | int32 | ×0.1 | °C | ✓✓ | Abgastemperatur (live). |
| **52** | **`RuecklaufTemp_Ist`**| int32 | ×0.1 | °C | ✓✓ | Rücklauftemperatur (live) |
| **54** | **`O2_Ist`**           | int32 | ×0.1 | %  | ✓✓ | Restsauerstoff-Rohanzeige. Sehr niedrige Werte auch innerhalb Phase 7 beobachtet; ihre Höhe allein kennzeichnet keinen inaktiven Sensor. HA filtert nach Phase, nicht nach einer zusätzlichen O₂-Untergrenze. Standbywerte bleiben ausgeschlossen; Messgültigkeit und physische Ursache sind damit nicht bestätigt. |
| 56 | `?O2Soll_Live` | int32 | ×0.1? | %? | ✓ | Abgastemperaturabhängiges O₂-Sollmodell in einem weiteren Brennzyklus erneut eng gestützt; außerhalb des Regelbetriebs null. Nichtnull-Abgleich an der Touch-Ist/Soll-Seite offen. |
| **58** | **`PrimaerIst`** | int32 | ×1 | % | ✓✓ | Primärluft Ist. Skala in 0.11.0 korrigiert: ganze Prozent, begrenzt durch REG4/REG2. |
| **60** | **`SekundaerIst`** | int32 | ×1 (Analogie) | % | ✓✓ | Sekundärluft Ist – bleibt in dieser Anlage 0 (Touch zeigt durchgehend 0%); Skala daher nur per Analogie zu REG58/62. |
| **62** | **`SaugzugIst`** | int32 | ×1 | % | ✓✓ | Saugzug Ist. Skala in 0.11.0 korrigiert: ganze Prozent, begrenzt durch REG12/REG10; 100 bei Türcode. |
| **64** | **`KesselSoll_Live`**  | int32 | ×0.1 | °C | ✓✓ | Aktiver Kessel-Sollwert; kann im Standby auch bei weiter ausgewähltem Puffer/Boiler-Modus null sein. |
| **66** | **`AbgasSoll_Live`** | int32 | ×0.1 | °C | ✓✓ | Aktiver Abgas-Sollwert. Startet im Regelbetrieb beim Abgas-Maximum (REG38), wird mit Annäherung an den Kessel-Sollwert zurückgenommen und fällt kurz vor dem Ausbrennen auf den Mindestwert (REG36). Kein einfacher linearer Zusammenhang mit der Kesseltemperatur. |
| 68 | `?EinschubAktuell` | int32 | ×0.1? | %? | ? | Bewegt sich in Zehnerschritten zwischen 0 und exakt 1000 und sättigt dort – passend zu 0,0…100,0 %. Rampe nach dem Anbrennen, danach Modulation gemeinsam mit dem Abgas-Sollwert; vereinzelte Nullwerte bei sehr niedrigem O₂. Kandidat: Touch-Anzeige „aktuelle Einschubmenge“. Touch-Abgleich offen; kein Verbrauchszähler. |
| 70 | `?BunkerTemp` | int32 | ×0.1? | °C? | ? | An der Referenzanlage in allen Beobachtungen 0. Ein unabhängiges Projekt an einer zweiten Anlage (Hackschnitzelkessel) meldet hier die Brennstofflager-Temperatur in Zehntelgrad, mit einem Touch-Vergleichspunkt ([viltie/gilles-modbus-ha](https://github.com/viltie/gilles-modbus-ha)). Hier nicht reproduziert; Abgleich mit der Bunkertemperatur-Anzeige des Touch offen. |
| 72 | `?ZuendungAktiv` | int32 | bool | — | ✓ | High ab Beginn von Code 3 bis kurz nach der Flammenerkennung (in Code 6), genau einmal je Start; stets kürzer als die parametrierte maximale Zünddauer. In der gesamten verfügbaren Historie ohne Ausnahme. Kandidat: Ausgang „Zündung“. Touch-Abgleich während eines Starts offen. |
| 74 | `?`                        | int32 | ?    | ?  | ? | In allen Beobachtungen 0 |
| 76 | `?AscheAktiv` | int32 | bool | — | ? | Kurze Impulse in zwei Mustern: im Regelbetrieb jeweils nach rund einer Stunde aufsummierter Brennerlaufzeit (zyklusübergreifend) und zusätzlich einmal täglich zu einer festen Uhrzeit, auch im Standby. Die Trefferquote bei langsamer Abfrage passt zu einer Impulsdauer nahe der parametrierten Ascheaustragungsdauer (REG20). Kandidat: Ascheaustragung; das Stundenraster passt zur parametrierten Pause (REG22), wenn diese in Einschublaufzeit zählt. Touch-Abgleich offen. |
| **78** | **`RuecklaufPumpe`** | int32 | bool | — | ✓✓ | Rücklaufpumpe läuft. Am Touch abgeglichen (0.12.0): Aktoranzeige „Rücklaufpumpe“ aktiv bei 1, inaktiv bei 0. Läuft im Regelbetrieb und danach in kürzeren Intervallen; die Standbyimpulse entsprechen dem am Touch parametrierten Pumpennachlauf der Restwärmenutzung. Kein Aschemotor; historische HA-IDs mit `asche…` bleiben aus Kompatibilitätsgründen erhalten. |

## Enum: `BrennPhase` (REG[42])

Historische Phasenzuordnung mit ergänzender passiver Beobachtung von Code 10. Code 7 umfasst auch Modulation und belegt daher keine Volllast. Code 10 wird als beobachteter Zykluszustand berücksichtigt; seine Funktion und ein möglicher Flammenzustand sind daraus nicht ableitbar:

| Code | Phase | Touch-Anzeige | Typische Werte zum Zeitpunkt |
|------|-------|---------------|------------------------------|
| 0 | Standby / kein Brenner | — | alle Drehzahlen 0 |
| 1 | Vorlüften | „Vorlüften 173" | Saugzug 80%, sonst 0. Dauer entspricht dem Parameter Vorlüftzeit. |
| 3 | Zündung | „Zündung 589" | Primär 70%, Saugzug 80-100%, O₂ steigt auf 21%. Feste Anfangsdauer; REG72 high. |
| 5 | Zündung, Warten auf Flammenerkennung | (zwischen 3 und 6) | Folgt auf die feste Zeit von Code 3, bis die Zündung erkannt ist; kann ganz entfallen (`3 → 6`). |
| 6 | Anbrennphase | „Anbrennphase 34" | Saugzug 80%, Abgas steigt schnell. Dauer entspricht dem Parameter Anbrenndauer. |
| 7 | Heizen regeln (Regelbetrieb) | „Heizen regeln" | Luftwerte und Abgas-Soll modulieren; O₂ kann auch sehr niedrige Werte erreichen. |
| 8 | Ausbrennen | „Ausbrennen" | Primär+Saugzug noch laufend, Abgas fällt; Kessel-Sollwert null. Dauer variabel. |
| 9 | Nachlüften | (nach Brenner aus) | Primär und Saugzug auf ihren Minimalwerten. Dauer entspricht dem Parameter Nachlüftzeit. |
| 10 | Unbekannter Zykluszustand | noch kein Touch-Abgleich | selten; im Abschaltpfad zwischen Code 9 und Standby 0 beobachtet, in einem Zyklus, der mit Meldung 43 „Kesseltemperatur erreicht“ statt über das Ausbrennen (Code 8) endete; kein Flammennachweis |

Der Abschaltpfad `7 → 9 → 10 → 0` wurde in weiteren natürlichen Zyklen erneut aufgezeichnet. Zusätzlich erschien `7 → 9 → 8 → 9 → 0`; eine feste oder numerisch aufsteigende Phasenfolge darf deshalb nicht vorausgesetzt werden. Sehr kurze Schritte können zwischen Abfragen fehlen. Ein fehlender Code in einer Aufzeichnung belegt daher nicht sein physisches Ausbleiben. Die Codes 2 und 4 wurden bisher nicht beobachtet; ihre Existenz und Bedeutung sind offen.

## Enum: `BoilerStatus` (REG[44])

Das Drop-Down am Touch zeigt 7 Modi (Steuerung Aus, Handbetrieb, Zeitbetrieb, Puffer/Boiler, Puffer/Boiler Gluterhaltung, Automatik, Notbetrieb). Davon sind 3 verifiziert:

| Code | Modus | Touch-Anzeige | KesselSoll_Live (REG[64]) |
|------|-------|---------------|---------------------------|
| 1 | Handbetrieb | „Handbetrieb" | Tag 75°C / Nacht 70°C |
| 3 | Puffer/Boiler | „Puffer/Boiler" | Zustandsabhängig; ein aktiver Lade-Sollwert oder null bei Brenner aus. Modus allein legt REG64 nicht fest. |
| 5 | Automatik | „Automatik" | Tag 75°C / Nacht 70°C |
| ? | Steuerung Aus | noch nicht beobachtet | — |
| ? | Zeitbetrieb | noch nicht beobachtet | — |
| ? | Puffer/Boiler Gluterhaltung | noch nicht beobachtet | — |
| ? | Notbetrieb | noch nicht beobachtet | — |

## Aktiver Kessel-Sollwert (REG[64])

Numerischer Sollwert, kein Modus-Enum. Die folgenden Nichtnullwerte sind historische Beispiele; Betriebsmodus, Zeitprofil und aktuelle Anforderung sind getrennt zu beurteilen:

| Wert | Bedeutung |
|------|-----------|
| 70,0°C | Nacht-Profil aktiv (= REG[34] sKesselSollNacht) |
| 75,0°C | Tag-Profil aktiv (= REG[18] sKesselSollTag) |
| 80,0°C | Puffer-Lade-Sollwert (in BoilerStatus=3) |
| 0,0°C | Auch bei ausgewähltem Puffer/Boiler-Modus mit Brenner aus beobachtet; kein Nachweis eines ausgeschalteten Betriebsmodus. |

## Verifizierte Test-Events

In chronologischer Reihenfolge der Beobachtungen:

| Aktion | Modbus-Reaktion |
|--------|-----------------|
| Wechsel auf Puffer/Boiler-Modus | REG[44]: 1→3 · REG[46]: 0→61 · REG[64]: 75→0°C |
| Automatischer Tag→Nacht-Wechsel (Absenkbetrieb-Beginn) | REG[64]: 75,0°C → 70,0°C |
| Historischer REG78-Impuls | Etwa 30s high; die frühere Asche-Deutung wird durch ein später beobachtetes langes High-Intervall infrage gestellt. Gleiche Dauer allein belegt keinen Aktor. |
| Wechsel Handbetrieb → Puffer/Boiler vor Brennzyklus | REG[44]: 1→3, REG[64]: 70→80°C |
| Brenner startet (Vorlüften) | REG[42]: 0→1, REG[62]: 0→80% (Saugzug) |
| Zündung beginnt | REG[42]: 1→3, REG[54]: 1→21% (O2 ↑ wegen Frischluft) |
| Brennraumtür wird geöffnet während Zündung | REG[46]: 0→35, REG[62]: 80→100 (Saugzug-Notlauf) |
| Anbrennphase | REG[42]: 5→6, REG[58]: 0→70 (Primärluft) |
| Heizen regeln (Regelbetrieb) | REG[42]: 6→7, REG[50]: ~30→105°C, REG[66]: 90→240°C, REG[68]: 0→500 |
| Brenner-Stopp eingeleitet | REG[44]: 3→1, REG[42]: 7→8 (Ausbrennen) |
| Auskühlphase | REG[42]: 8→9 |

## In der getesteten Map nicht identifiziert

Frühere gezielte Touch-Tests ergaben für diese Werte keine zuordenbare Modbus-Änderung. Das dokumentiert eine fehlende Identifikation, keinen Beweis, dass keinerlei Codierung existieren kann:

- Heizkreis-Sollwerte (Vorlauf/Raum) — Touch zeigt HK1 28°C, HK4 27°C
- Warmwasser-Modus und -Temperatur — Touch zeigt WW 56°C
- Pufferspeicher-Temperaturen oben/unten — Touch zeigt 48/39°C
- Bunkertemperatur
- Betriebsstunden, Anzahl Zündungen
- Brennraumtür-Direktsignal (nur indirekt über REG[46]=35)
- Konfig-Flags (Externe Freigabe, Zündeinschub getaktet, E-Mail vorhanden, …)
- HZS-Erweiterungsmodule (alle 48 als „not defined" konfiguriert)

## Offene Fragen

| Register | Nächster benötigter Beleg |
|---|---|
| REG56 | „Restsauerstoff – Soll“ auf der Ist/Soll-Seite während natürlichem Regelbetrieb mit Nichtnullwerten gleichzeitig vergleichen. |
| REG58/62 | Skala ×1 passiv belegt und korrigiert. Gegenprobe: Touch-Prozent bei einem Zwischenwert (weder Minimum noch Maximum) ablesen. |
| REG68 | „aktuelle Einschubmenge“ auf der Ist/Soll-Seite im Regelbetrieb ablesen und mit Rohwert/10 vergleichen; Verhalten bei den Nullstichproben klären. Keine Verbrauchsberechnung daraus. |
| REG72 | Zündsymbol bzw. Ausgang „Zündung“ während eines natürlichen Starts mit dem Flag vergleichen. |
| REG76 | Seite „Informationen“ (Status Ascheaustragung) bzw. Aktoranzeige „Aschenaustragung“ während eines Impulses ablesen; mit schneller Abfrage Impulsdauer messen. |
| REG78 | Erledigt (0.12.0): Rücklaufpumpe am Touch bestätigt. |
| REG42/44/46 | REG46: Codes 0/35/43/61 am Touch bestätigt. Offen: Touch-Brennerstatus zu REG42=5 und 10; fehlende Betriebsmodi. |

REG70 und REG74 blieben in der abgefragten Historie null; für REG70 gibt es den oben genannten Fremdbefund Bunkertemperatur, der an der Referenzanlage noch zu prüfen ist. Das belegt weder dauerhafte Inaktivität noch eine Reservierung für ungenutzte Erweiterungen.
