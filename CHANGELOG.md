# Changelog

> 🇩🇪 **Deutsch** · [🇬🇧 English](CHANGELOG.en.md)

Alle nennenswerten Erkenntnisse während des Reverse Engineerings der Gilles-Touch-Modbus-Map.

## [0.12.2] — 2026-12-10 — Fremdbefund: Meldung 28 „Material Deckelschalter“

**Fremdbefund aus [PR #3](https://github.com/mschabhuettl/gilles-hpk-ra-modbus/pull/3):** An einer anderen Anlage zeigte REG46 bei einem real aufgetretenen Ereignis den Wert 28, die Meldung lautete „Material Deckelschalter“. Das stützt die Zuordnung von REG46 als Meldungsnummer. An der Referenzanlage trat der Code bisher nicht auf; er ist deshalb als Fremdbefund gekennzeichnet und nicht am dortigen Touch abgeglichen. Registermap und Befunde sind auf Deutsch und Englisch ergänzt.

**Home Assistant:** Der Anlagen-Zustand zeigt bei Code 28 den Klartext. Die Störungsmeldung löst bei diesem Code weiterhin aus, weil ein offener Materialdeckel einen Eingriff verlangt. Die Spezifikation 0.2.0 bleibt unverändert; der Code folgt in der nächsten Ausgabe.

## [0.12.1] — 2026-12-10 — Spezifikation 0.2.0 als reine Schnittstellenbeschreibung

[Spezifikation 0.2.0](docs/spec/README.md) ersetzt Ausgabe 0.1.0. Alle Bezüge auf Home Assistant sind entfernt; Hinweise zu Abfragerhythmus und O₂-Auswertung sind als neutrale Clientregeln formuliert. Inhaltlich auf Befundstand 0.12.0: REG58/60/62 in ganzen Prozent, REG46 als Meldungsnummer und REG78 als Rücklaufpumpe verifiziert, Kandidaten für REG68, REG70, REG72 und REG76 präzisiert. Vertrauensgrade jetzt 27 V, 9 H, 4 U. Keine neuen Messungen; private Betriebsdaten bleiben unveröffentlicht.

## [0.12.0] — 2026-12-10 — Touch-Abgleich: Meldungsnummer und Rücklaufpumpe bestätigt

**Bestätigt am Touch (rein lesend, vom Betreiber bedient):** REG46 ist die Nummer der anstehenden Kesselmeldung – 0 keine, 35 „Brennraumtür ist offen“, 43 „Kesseltemperatur erreicht“, 61 „Puffertemperatur erreicht“; die Nummern stimmen mit der Meldungsliste überein. REG78 ist die Rücklaufpumpe; die Standbyimpulse entsprechen dem parametrierten Nachlauf der Restwärmenutzung. Beide auf ✓✓ angehoben. Die Parameterregister und die Standbywerte der Ist/Soll-Seite stimmen mit Modbus überein.

**Aus der gesamten Recorder-Historie:** REG76 pulst nach rund einer Stunde aufsummierter Brennerlaufzeit und zusätzlich täglich zu fester Uhrzeit – neuer Kandidat Ascheaustragung, unbestätigt. REG72 ist ausnahmslos einmal je Start während der Zündung aktiv (✓). Code 10 ist selten und trat nur im Abschaltpfad mit Meldung 43 auf. Der konstante O₂-Wert im Standby ist ein Ruhewert der unbeheizten Lambdasonde.

**Home Assistant:** Meldung 43 wird als normaler Zustand mit Klartext geführt und löst keine Störungsmeldung mehr aus; die REG78-Entitäten behalten ihre historischen Namen, Entity-IDs und `unique_id`, bedeuten aber die Rücklaufpumpe. **Fremdbefund:** Das unabhängige Projekt [viltie/gilles-modbus-ha](https://github.com/viltie/gilles-modbus-ha) baut auf dieser Registermap auf und meldet für eine zweite Anlage REG70 als Brennstofflager-Temperatur (×0,1 °C) sowie unabhängig Code 61 als „Puffertemperatur erreicht“. REG70 ist hier als unbestätigter Kandidat eingetragen, da es an der Referenzanlage null bleibt.

Offen bleiben die Abgleiche im Regelbetrieb (REG56, REG68, Zwischenwerte der Gebläse) und die Aktoranzeige zu REG72 und REG76. Private Betriebsdaten und Bildschirmfotos bleiben unveröffentlicht.

## [0.11.0] — 2026-12-10 — Luftwerte in ganzen Prozent, neue Kandidaten und Meldungen

**Korrektur:** REG58/60/62 (Primärluft, Sekundärluft, Saugzug Ist) liefern ganze Prozent. Die HA-Skalierung ×0,1 war um den Faktor 10 zu klein und ist auf ×1 umgestellt. Beleg: Die Rohwerte treffen im Regelbetrieb exakt die eingestellten Maxima, im Nachlüften exakt die Minima und stehen beim Türcode auf 100. Entity-IDs bleiben gleich; die Langzeitstatistik enthält an der Umstellung einen Sprung.

**Neue Kandidaten aus passiver Auswertung:** REG68 als „aktuelle Einschubmenge“ in Zehntelprozent (Sättigung bei 1000), REG72 als „Zündung aktiv“, REG78 als Kesselkreis-/Bypasspumpe. REG46 verhält sich wie der Meldungscode der Statuszeile (0 im Zyklus, 61 zwischen den Zyklen, 35 bei offener Tür). Die Dauern von Vorlüften, Zündung, Anbrennen und Nachlüften entsprechen den Parametern; Code 9 ist Nachlüften, Code 5 das Warten auf die Flammenerkennung. REG76 ist mit dem bisherigen Intervall unterabgetastet und wird jetzt alle fünf Sekunden gelesen. Die Kandidaten bleiben bis zum Touch-Abgleich unbestätigt; keine Vertrauensstufe wurde angehoben.

**Meldungen in Home Assistant:** Ersatz für den eingebauten E-Mail-Dienst der Steuerung, der je nach Mailanbieter nicht mehr zustellt. Neu sind ein täglicher Statusbericht, sechs einstellbare Grenzwerte mit Haltezeit, Störungs- und Änderungsmeldungen (unbekannte Codes, Tür, Betriebsmodus, Parameteränderungen), ein zentrales Zustellskript und die Dashboard-Ansicht „Meldungen“. Ausschließlich lesend; keine Kesselregister werden geschrieben.

`scripts/validate_config.py` prüft zusätzlich `scripts.yaml`. Registermap, Befunde und Anleitung auf Deutsch und Englisch aktualisiert. Die Spezifikation 0.1.0 bleibt unverändert auf dem Befundstand 0.9.1 und nennt für REG58/60/62 noch die alte Skalierungsfrage. Private Betriebsdaten bleiben unveröffentlicht.

## [0.10.0] — 2026-11-27 — Inoffizielle Schnittstellenspezifikation

[Spezifikation 0.1.0](docs/spec/README.md) als deutsche und englische PDF-Ausgabe sowie LaTeX-Quellarchiv ergänzt. Die Dokumentversion ist unabhängig von der Projektversion. Das lesende Profil beschreibt Adressierung, MBAP, int32-Dekodierung, alle 40 bekannten logischen Werte und die Grenzen der Zustands- und Skaleninterpretation.

Beide Sprachfassungen erzeugen ihre Registertabellen aus derselben `registers.json`. Synthetische Telegramme und Decodervektoren ermöglichen eine Offlineprüfung ohne Geräteverbindung. Die Ausgabe bündelt ausschließlich die bestehende Befundbasis 0.9.1; keine neuen Messungen, Registerzuordnungen oder Vertrauensstufen. Private Rohdaten bleiben unveröffentlicht.

Ältere absolute Aussagen in README, Steuerungsübersicht und Methodik präzisiert: unbekannte Zuordnungen sind kein Nachweis grundsätzlicher Unzugänglichkeit; Türhinweis, Funktionsumfang, Exportvollständigkeit und TCP-Verhalten bleiben auf die belegten Beobachtungen begrenzt.

## [0.9.1] — 2026-11-22 — Natürliche Brennzyklen nachgeprüft

Die laufende Diagnoseminimum-Basis und Startzählung gegen vollständige aufgezeichnete Brennzyklen geprüft. Die Temperaturwarnung blieb bei erfülltem Wiederanstieg aus. Da kein echter Alarmkandidat vorlag, sind Einschaltverzögerung und aktive Hysterese damit nicht im Fehlerfall erprobt. Beobachtete Datenlücken lagen außerhalb der Brennzyklen; ein Ausfall während aktiver Diagnose bleibt gesondert zu prüfen.

Die O₂-Quelle übernimmt in den geprüften Verläufen ausschließlich aktualisierte Werte der Heizphase. Das Minimum bleibt im Standby erhalten, folgt dem rollierenden Zeitfenster und wird bei ungültigen Eingängen nicht verfügbar. Niedrige O₂-Werte kommen auch im Heizbetrieb vor und dürfen nicht pauschal als Standbywert oder ungültige Messung ausgefiltert werden. Dashboard-Texte und beide Sprachfassungen der Dokumentation entsprechend präzisiert; veralteten Hinweis auf noch fehlende erste Heizdaten ersetzt.

REG56-Prüfmodell erneut gestützt, unterschiedliche Abschaltfolgen dokumentiert. Keine Registerbedeutung oder Skalierung neu bestätigt, keine Diagnoseparameter oder Kesselsteuerung geändert. Die verknüpften Websiteartikel wurden auf Deutsch und Englisch abgeglichen. Private Betriebsdaten bleiben unveröffentlicht.

Prüfumfang und Grenzen: [HA_VALIDATION](docs/HA_VALIDATION.md).

## [0.9.0] — 2026-11-16 — Warmstart-Diagnose und O₂ im Heizbetrieb

Die Temperaturwarnung vergleicht den Anstieg jetzt mit der niedrigsten seit dem gültig beobachteten Start erfassten Kesseltemperatur. Der ursprüngliche Startwert bleibt separat erhalten. Dadurch reicht bei einem Warmstart die Erwärmung nach anfänglicher Abkühlung aus; ein noch nicht wieder erreichter warmer Startwert führt nicht weiter allein zu einem fehlenden Anstieg. Trendhysterese und fünf Minuten Einschaltverzögerung unterdrücken kurze Schwankungen. Die Diagnose wird bei Standby, Neustart oder ungültigen Rohdaten weiterhin verworfen. Es bleibt eine Startdiagnose, kein Nachweis einer Flamme oder einer gemessenen Wärmeleistung.

Eine neue Templatequelle übernimmt O₂ nur in Regelphase `7` und erst nach einer O₂-Zustandsaktualisierung seit dem Phaseneintritt. Außerhalb der Heizphase liefert sie bei gültigen Eingangsdaten `unknown`; ungültige Eingänge ergeben `unavailable`. Ein neuer Statistikhelfer berechnet daraus das Minimum im rollierenden Zeitfenster. Echte Heizstichproben können im Standby bis zum Ablauf ihres Alters erhalten bleiben. Das Dashboard verwendet diese Kennzahl und erklärt fehlende Anfangsdaten. Rohsensor, bisheriges ungefiltertes Minimum und deren Historien bleiben erhalten; keine rückwirkende Datenkorrektur.

Die breitere passive Auswertung stützt das interpolierte REG56-O₂-Sollmodell erneut. Der gleichzeitige Nichtnull-Abgleich am Touch bleibt offen; keine Vertrauensstufe wurde angehoben. Der Herstellerbezug erläutert O₂-Sollwerte bei minimaler/maximaler Leistung. Registermap, Befunde, Installations-/Migrationsanleitung und Beispiele auf Deutsch und Englisch aktualisiert. Luftskalierungen, unbekannte Codes und Kesselsteuerung bleiben unverändert. Private Betriebsdaten werden nicht veröffentlicht.

Validierung und ihre Grenzen: [HA_VALIDATION](docs/HA_VALIDATION.md).

## [0.8.0] — 2026-10-23 — Temperaturtrend, Datenlücken und Startzählung

Die Temperaturdiagnose berücksichtigt jetzt zusätzlich einen nativen, über zehn Minuten geglätteten Ableitungshelfer. Nach der bisherigen Wartezeit löst ein zu kleiner Anstieg gegenüber dem Startwert nur noch dann den Hinweis aus, wenn auch der aktuelle Trend unter `Mindestanstieg / 30 Minuten` liegt. Das berücksichtigt Warmstarts, bei denen der Kessel zunächst abkühlt und anschließend wieder steigt. Eine regelmäßige Neuberechnung lässt alte positive Trends bei unverändertem Quellwert abklingen. Die Regel bleibt eine Diagnoseheuristik; kein Nachweis von Flamme, Wärmeleistung oder Wirkungsgrad.

Die laufende Diagnose wird nun auch verworfen, wenn irgendeiner der 40 benötigten Rohwerte fehlt oder nicht numerisch ist. Wieder verfügbare Daten reaktivieren keine alte Startbasis. Die Dashboard-Aussage wurde auf „40 Messwerte numerisch vorhanden“ präzisiert: Die Prüfung belegt keinen frischen Modbus-Abruf.

Die bereits live korrigierte rollierende 24-h-Startzählung ist als portable SQL-Definition nachgezogen. Sie zählt gespeicherte direkte `0→1`-Übergänge mit dem Zeitfenster `(now−24 h, now]`, ohne Wiederverbindungen als Starts zu behandeln. Der alte Statistikhelfer wird nicht mehr angelegt; Recorder-Lücken bleiben eine Grenze. Bestehende Entity-IDs, Zählerstände und Historien bleiben erhalten. Die Beispiele enthalten jetzt 35 native Helfer plus einen SQL-Sensor sowie weiterhin vier Automationen.

Dashboard, Installations-/Migrationsanleitung und Registerhinweise aktualisiert. Keine ungesicherte Registerzuordnung oder Skalierung geändert. Modbus-Intervalle und Kesselsteuerung bleiben unverändert. Private Messreihen und Betriebszeitpunkte werden nicht veröffentlicht.

Validierung: Ergebnisse der abschließenden Prüfungen stehen in [HA_VALIDATION](docs/HA_VALIDATION.md).

## [0.7.0] — 2026-09-25 — Weitere Phasen und Statuscodes

REG42-Code `10` und REG46-Code `43` erstmals als beobachtete Codes dokumentiert, beide ohne behauptete physische Bedeutung. Ein weiterer Abschaltpfad enthält `7→9→10→0`; eine sehr kurze unaufgezeichnete Zwischenphase ist durch Polling nicht ausgeschlossen. Code 43 kann bis in den Standby bestehen bleiben und ist nicht mit dem späteren Wegfall des Kessel-Solls gleichzusetzen.

Phase 10 in Phasentext, Brennzyklus-Binärsensor, Zyklusdauer heute/7 Tage, Abdeckung und Diagnoseprotokoll ergänzt. Status 43 bleibt neutral, Status 61 wird als vorläufige Meldungszuordnung markiert. Die indirekte Türanzeige bleibt bei Code 43 unbekannt. Bestehende IDs, Rohskalierungen und Abfrageintervalle bleiben erhalten.

Die O₂-Sollwert-Hypothese für REG56 und der Zündungsbezug von REG72 werden durch einen weiteren Verlauf gestützt. REG76 kann auch im Standby pulsen. Wärmeverschiebungen während REG78-Aktivintervallen stützen Pumpe/Freigabe als Hypothese; die physische Zuordnung bleibt offen. Keine neue Register-Vertrauensstufe vergeben.

Statistikgrenzen präzisiert: erfasste Codes sind nicht dasselbe wie lückenlose Kommunikation, Stichproben-Zeitspanne ist kein Kommunikationsnachweis, und ein über Mitternacht laufender Zyklus ist kein zusätzlicher Tagesstart. Der Fehler der rollierenden 24-h-Startstatistik bleibt offen. Dashboard-Hinweise aktualisiert; konkrete Betriebsverläufe bleiben privat.

Validierung: Repository-Konfigurationsprüfung und Python-Kompilierung bestanden; Phasen- und Statusvorlagen einschließlich unbekannter/nicht verfügbarer Eingaben im HA-Renderer geprüft. Live-Konfigurationsprüfung und Template-Neuladen erfolgreich; Helfer, Beobachtungsautomation und Dashboard zurückgelesen. Keine Änderung an Modbus-Abfragen oder Kesselsteuerung.

## [0.6.1] — 2026-09-24 — Touch-Diagnoseseiten abgeglichen

Zehn bereits zugeordnete Parameter erneut mit Touch und HA verglichen; ihre Skalierungen passen. Die neu identifizierte Ist/Soll-Seite liefert die konkrete Vergleichsanzeige für REG56 (O₂-Soll) und REG68 („aktuelle Einschubmenge“). Übereinstimmende Nullwerte im Standby reichen nicht zur Verifikation; die Vertrauensverteilung bleibt unverändert.

REG64-Dokumentation korrigiert: Ein Nullwert bedeutet nicht automatisch einen ausgeschalteten Betriebsmodus. Kontaktanzeigen, Funktionsfreigaben und tatsächliche Motorzustände werden getrennt; vorhandene Reinigungsparameter bestätigen keinen Reinigungslauf. Rücksetzbereich des Touch-Zündungszählers und Modbus-Adressen der zusätzlich sichtbaren Größen bleiben offen.

Nur anonymisierte Dokumentation ergänzt; keine neuen privaten Parameterwerte, Messstände, Laufzeiten, Bilder oder Betriebszeitpunkte veröffentlicht. HA-Laufzeitkonfiguration und Zähler unverändert.

## [0.6.0] — 2026-09-24 — Anonymisierte Register-Erkenntnisse und Statistikhinweise

Anonymisierte Erkenntnisse und offene Prüfungen in [REGISTER_FINDINGS](docs/REGISTER_FINDINGS.md) ergänzt. Private Messreihen, Betriebszeitpunkte und Screenshots sind nicht Teil der Veröffentlichung.

REG56 passt zu einem aus Abgastemperatur und O₂-Parametern interpolierten Sollwert; bleibt bis zum Touch-Abgleich stark vermutet. REG68 ist nichtmonoton und kein fortlaufender Zähler. REG72 zeigt Zündungsbezug. REG76 kann aktiv sein. Längere Aktivintervalle von REG78 widersprechen seiner bisherigen gesicherten Aschemotor-Zuordnung. REG46=61 ist ein Kandidat für „Puffertemperatur erreicht“, kein allgemeiner Indikator für Betriebsmodus 3. HA-Registerskalierungen und Entity-IDs bleiben erhalten; der Logger kennzeichnet ungesicherte Werte und zeigt REG56 ohne vorweggenommene Prozentumrechnung.

Live-Dashboard und portables Beispiel kennzeichnen offene Bedeutungen und die unzuverlässige 24-h-Startstatistik. Vier Extremwert-Helfer erhalten 10.000 statt 4.000 Stichproben; der Fehler bei seltenen Startzähleränderungen bleibt bis zu einer gesondert validierten Ereigniszählung offen. Bestehendes Diagnoseprotokoll um Modus, REG46, Kessel-Soll, Rücklauf und REG78 erweitert. Die Ascheautomation zählt unverändert beobachtete REG78-Flanken; ihre Beschreibung wurde präzisiert.

HA-Änderungen gespeichert und zurückgelesen; Konfigurationsprüfung ohne neue Konfigurationsfehler im abgefragten Systemlog. Offline-Konsistenzprüfung, Python-Kompilierung und isolierte Prüfung der Logger-Ausgabe ohne Modbus-Verbindung erfolgreich. Keine Kesselregister geschrieben, kein Brennlauf ausgelöst und keine Zähler zurückgesetzt. Die Pflicht zur anonymisierten Veröffentlichung ist in `AGENTS.md` festgehalten.

## [0.5.0] — 2026-09-07 — Betriebsdiagnose und Bereinigung

- 14 verwaiste Registereinträge nach vollständiger Suche in aktiven Helfern, Automationen, Dashboards, YAML und AppDaemon entfernt. Recorder-Historien wurden nicht gelöscht.
- Native Helfer von 23 auf 35 und Automationen von zwei auf vier erweitert. Hinweise für häufige beobachtete Starts, lange Startphase, fehlenden Kesseltemperaturanstieg und unplausible Temperaturen ergänzt; Schwellen sind in HA einstellbar.
- Startdiagnose nur nach direkt beobachtetem Übergang 0→1; Neustart, Standby oder Datenlücke verwerfen die laufende Diagnose. Startphase umfasst Vorlüften und beide Zündphasen. Temperaturvergleich gilt erst nach 30 Minuten in Phase 6 oder 7.
- Registerstände während regulärer Brennläufe werden alle fünf Minuten und bei Phasenwechseln im Aktivitätenprotokoll festgehalten. Ein erneuter synchronisierter Touch-Abgleich ist weiterhin offen; kein Brennlauf wurde ausgelöst und keine Registersemantik geändert.
- Zähler-Statistikeinheiten `Starts` und `Vorgänge` ohne Konflikt geprüft. TCP-Maßnahmen aus 0.4.0 beibehalten; kein neuer Langzeitnachweis behauptet.
- Live-Konfiguration geprüft; Offline-Konsistenzprüfung: 40 Rohsensoren, 49 YAML-Entitäten, 35 Helfer, vier Automationen, 78 Dashboard-Verweise. Neue Brenndiagnosen konnten wegen Standby noch nicht im Brennbetrieb geprüft werden.

## [0.4.0] — 2026-09-07 — Home Assistant abgeglichen

- TCP-Leerlaufgrenze an der Referenzanlage zweimal gemessen: 3,010 bzw. 3,060 Sekunden. REG42 wird in HA nun alle zwei Sekunden gelesen; 200 ms Abstand zwischen einzelnen Anfragen. Die kurze Nachprüfung war lückenlos, ein Langzeitnachweis steht aus.
- Wirkungsloses HA-YAML `retries: 1` entfernt; die Abgrenzung zum eigenständigen Python-Client dokumentiert.
- Sieben Zustandsvorlagen mit Verfügbarkeitsprüfung: Messausfälle werden nicht mehr als Standby/Normal/geschlossene Tür dargestellt.
- Ungültiges Paket `gilles-derived.yaml` durch `gilles_derived.yaml` ersetzt. Native Helfer (23), Zählautomationen (2) und vorhandene Entity-IDs als portable Definitionen ergänzt.
- Dashboard mit 69 aufgelösten Entity-Verweisen abgeglichen; Betriebsstatistiken, Datenabdeckung und beobachtete Starts/Ascheaustragungen ergänzt. Nicht belegte Pelletverbrauchs-, Wirkungsgrad- und Modulationsschätzungen entfernt.
- Bestehende Rohsensor-IDs und Skalierungen erhalten. REG62-Skalierung bleibt bis zum erneuten synchronisierten Touch-Vergleich offen; keine neue Registersemantik behauptet.
- Installations-/Migrationsanleitung und Messbeleg auf Deutsch/Englisch ergänzt. Repository-Abgleich bei jeder Gilles-Änderung als Arbeitsregel in `AGENTS.md` festgehalten.
- Mindestversion für die von den Skripten verwendete `device_id=`-API auf `pymodbus>=3.10.0,<4` korrigiert; lokale Konsistenzprüfung der HA-Beispiele ergänzt.

## [0.3.0] — 2026-05-20 — Brennzyklus beobachtet

Vollständiger Brennzyklus (Vorlüften → Zündung → Anbrennphase → Heizen regeln → Ausbrennen → Auskühlphase) wurde mit synchronisierten Touch-Screenshots und Modbus-Logging beobachtet. Damit konnte fast die gesamte Map bestimmt werden.

### Neu verifiziert (✓✓)

- **REG[42]** `BrennPhase` — Brennzyklus-Phase als Enum mit Codes 0/1/3/5/6/7/8/9 (vorher: „immer 0")
- **REG[58]** `PrimaerIst` — Primärluft Ist live (vorher: vermutet REG[56], war falsch)
- **REG[60]** `SekundaerIst` — Sekundärluft Ist live (vorher: vermutet, jetzt bestätigt — in dieser Anlage immer 0%)
- **REG[62]** `SaugzugIst` — **WICHTIGE KORREKTUR**: Saugzug Ist, NICHT Brennraumtür (siehe unten)
- **REG[66]** `AbgasSoll_Live` — aktiver Abgas-Sollwert: 90°C standby / 240°C Brennbetrieb
- **REG[78]** `AscheaustragungAktiv` — Ascheaustragung läuft (1=aktiv, 0=Pause), 30-Sek-Spike entspricht exakt `sAschenaustrDauer`

### Erweitert

- **REG[44]** BoilerStatus: neuer Code **5 = Automatik** identifiziert. Touch-Dropdown zeigt 7 mögliche Modi (siehe REGISTER_MAP); 3 davon jetzt verifiziert.
- **REG[64]** KesselSoll_Live: dritter Wert **80°C** in BoilerStatus=3 (Puffer-Lade-Sollwert). Bisher bekannt: 70°C Nacht / 75°C Tag / 0°C deaktiviert / **neu**: 80°C Puffer.

### Korrektur (Breaking Change in der Map-Semantik)

**REG[62] ist NICHT die Brennraumtür.** Die Beobachtung in v0.2.0 („Tür auf → REG[62]=100") war Zufall: beim Öffnen der Brennraumtür fährt der Saugzug automatisch auf 100% (Sicherheits-Rauchabzug). Während des Brennzyklus zeigte REG[62] eindeutig die Saugzug-Werte (71%, 76%, 80%, 100%) — passend zur Touch-Anzeige.

Die Brennraumtür selbst ist **nicht direkt** in der Modbus-Map exportiert, sondern nur indirekt über REG[46]=35 erkennbar.

**Konsequenzen für bestehende HA-Integrationen:**
- Sensor `sensor.gilles_brennraumtur_raw` wurde umbenannt zu `sensor.gilles_saugzug_ist`
- Binary sensor `binary_sensor.gilles_brennraumtur` basiert jetzt auf REG[46]=35 statt REG[62]>0
- Bisheriger Sensor für Saugzug-Ist (REG[60]) ist jetzt korrekt als `sensor.gilles_sekundaer_ist`

### Teilweise verstanden

- **REG[56]** — Kurzer 30-Sekunden-Spike auf 103 (= 10,3%?) beim Übergang Heizen→Ausbrennen. Funktion unklar.
- **REG[68]** — Steigt während Heizphase von 500 auf 600 in unregelmäßigen Schritten. Vermutlich ein Pellet- oder Brennzeit-Zähler.
- **REG[72]** — Binäres Flag (0/1), toggelt mehrfach pro Brennzyklus. Vermutlich Zellenrad-Status (am Touch als farbiges Quadrat sichtbar).

### Werkzeug-Updates

- Logger v3.1: aktualisierte Labels mit Brennphasen-Enum, Klartext für REG[44]-Codes (Handbetrieb/Puffer-Boiler/Automatik), korrigierte Register-Zuordnungen
- HA modbus.yaml: alle 5 betroffenen Sensoren umbenannt + neue Template-Sensoren für Brennphase-Klartext

## [0.2.0] — 2026-05-20 — Erweiterte Identifikation

### Neu verifizierte Register

- **REG[20]** `sAschenaustrDauer` (Ascheaustragung Dauer, 30 Sek)
- **REG[50]** `AbgasTemp_Ist` — Abgastemperatur live (Korrektur)
- **REG[52]** `RuecklaufTemp_Ist` — Rücklauftemperatur live (Korrektur)

### REG[64] zusätzlich verifiziert

Beobachtet wurde ein automatischer Wechsel von 75,0°C → 70,0°C exakt am Übergangspunkt vom Tag- in den Nacht-Sollwert — passt zur am Touch konfigurierten Absenkbetrieb-Periode.

### Negativ verifiziert

Folgendes wurde durch direkte Tests als **nicht in der Map** bestätigt:
- Heizkreis-Sollwerte, Warmwasser-Modi, Pufferspeicher-Temperaturen
- Boolean-Konfigurationsflags
- HZS-Erweiterungsmodule (alle 48 als „not defined" konfiguriert)

### Neue Werkzeuge

- `gilles_logger.py` v3 mit Klartext-Anzeige, Rauschfilterung, CSV-Ausgabe

### Bilinguale Dokumentation

- Alle Dokumente in Deutsch (primär) und Englisch (`*.en.md`) parallel verfügbar

## [0.1.0] — 2026-05-19 — Initiale Map

### Bestätigte Register

22 Register inklusive sProzFoerderSchnecke, sPrimaerMax/Min, sSaugzugMax, sO2Max/Min, sKesselSollTag/Nacht, sAschenaustrPause, sZuendEinschub, sTempDiffStart/Stop, sAbgasTempSollMin und Live-Messwerte für Kesseltemperatur und O₂.

### Stark vermutet

REG[6], [8], [12], [24], [32] über Werte-Match.

### Initiale Werkzeuge

- pymodbus-basierter Logger und Snapshot
- HA-Modbus-Integration mit 40 Sensoren
- HA-Lovelace-Dashboard mit Detektivansicht

