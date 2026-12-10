# Anonymisierte Registerbefunde

> 🇩🇪 **Deutsch** · [🇬🇧 English](REGISTER_FINDINGS.en.md)

Eine erweiterte passive Auswertung korrigiert mehrere frühere Registerdeutungen. Diese öffentliche Zusammenfassung enthält ausschließlich verallgemeinerte technische Befunde. Rohbeobachtungen bleiben privat; Messreihen, Screenshots, konkrete Betriebszeitpunkte, Laufzeiten und anlagenspezifische Messwerte werden nicht veröffentlicht. Die Zusammenfassung allein erlaubt daher keine unabhängige Nachrechnung der beobachteten Zusammenhänge.

Die [inoffizielle Spezifikation 0.2.0](spec/README.md) fasst den Befundstand 0.12.0 als lesendes Implementierungsprofil mit PDF, LaTeX-Quelle und synthetischen Prüfvektoren zusammen. Offene Deutungen bleiben dort als Hypothesen gekennzeichnet.

## REG56: berechneter O₂-Sollwert als starke Hypothese

REG56 ist im Regelbetrieb anhaltend aktiv und folgt einer abgastemperaturabhängigen Beziehung. Die frühere Beschreibung als bloßer kurzer Impuls ist überholt. Eine breitere Auswertung wiederholter natürlicher Brennläufe stützt die lineare Interpolation zwischen den konfigurierten Temperatur- und O₂-Endpunkten erneut. Auch in einem späteren Beobachtungsfenster passen die Nichtnull-Werte im Regelbetrieb bei unveränderten numerischen Endpunkten eng zum Prüfmodell. Das erhöht die empirische Stützung, ersetzt aber keinen synchronisierten Vergleich mit dem Touch:

```text
T       = REG50 × 0,1              # Abgastemperatur Ist
T_low   = REG36 × 0,1              # sAbgasTempSollMin
T_high  = REG38 × 0,1              # sAbgasTempMax
O_low   = REG16 × 0,1              # sO2Min: O₂ am unteren Temperatur-Endpunkt
O_high  = REG14 × 0,1              # sO2Max: O₂ am oberen Temperatur-Endpunkt

O2_target_candidate = O_low + (T − T_low) × (O_high − O_low) / (T_high − T_low)
REG56 × 0,1 ≈ O2_target_candidate
```

Voraussetzung ist `T_high ≠ T_low`. Die Namen `sO2Min` und `sO2Max` beschreiben hier die Parameterzuordnung; sie garantieren keine numerische Reihenfolge der O₂-Werte. Begrenzungen außerhalb des beobachteten Regelbereichs, andere Parameterkombinationen und das Verhalten in anderen Phasen sind ungeklärt. Die Formel ist ein Prüfmodell, keine verifizierte Steuerungslogik.

Das [Gilles-Touch-Handbuch ab Version 5.25](https://shop.baxi.se/documents/Gilles%20Touch%20-%20manual%20v5.25%20(ENG).pdf) beschreibt die O₂-Parameter als Sollwerte bei maximaler beziehungsweise minimaler Leistung. „Min“ und „Max“ beziehen sich damit auf die Leistungspunkte, nicht auf die numerische Reihenfolge der Sauerstoffwerte. Ein höherer Sollwert bei Mindestleistung ist deshalb kein Nachweis vertauschter Register oder falscher Einstellungen. Diese Herstellererklärung beschreibt die Parameter; sie bestätigt nicht die rückentwickelte Modbus-Adresse von REG56.

Vertrauen: **starke Hypothese (✓)**. Eine weitere Touch-Seite zeigt „Restsauerstoff“ mit getrennten Spalten „Ist“ und „Soll“. Im verglichenen ruhenden Zustand sind der dortige Sollwert und REG56 null. Damit ist eine passende Vergleichsanzeige gefunden; die Gleichheit bei null bestätigt weder die Registerfunktion noch die Skalierung. Zur Bestätigung fehlt der gleichzeitige Abgleich bei einem Nichtnull-Sollwert im Regelbetrieb. Die Übersichtsseite mit „O2 Wert“ zeigt dagegen den Istwert. Es wird daraus weder eine Regelung noch ein bestätigter Sollwertsensor abgeleitet.

## Weitere Register

| Register | Qualitative Beobachtung | Folgerung und offene Frage |
|---|---|---|
| REG42 | Der Abschaltpfad `7 → 9 → 10 → 0` wurde erneut aufgezeichnet; zusätzlich erschien `7 → 9 → 8 → 9 → 0`. | Die aufgezeichnete Reihenfolge ist weder fest noch numerisch aufsteigend. Code 10 bleibt ein Zykluszustand unbekannter Bedeutung, kein Flammennachweis. Ein kurzer Schritt kann zwischen Abfragen fehlen; das Ausbleiben eines Codes in einer Aufzeichnung belegt nicht sein physisches Ausbleiben. |
| REG46 | Code 61 ist vorläufig mit „Puffertemperatur erreicht“ am Touch verbunden. Der zusätzlich beobachtete Code 43 beginnt im Abschaltverlauf und reicht bis in den Standby; der Kessel-Sollwert fällt erst später. | Die zugehörige Touch-Meldung für Code 43 fehlt. Weder Fehler, Übertemperatur, Pufferzustand noch „Kessel-Soll null“ sind belegt. Code 43 wird neutral als Rohcode gezeigt; die Türstellung bleibt dabei unbekannt. Für Code 61 fehlt weiterhin der exakt synchronisierte Vergleich über einen Meldungswechsel; Enum oder Bitfeld bleibt offen. |
| REG58 / REG62 | Die Rohwerte laufen im Regelbetrieb genau in die eingestellten Maximalwerte und im Nachlüften genau auf die Minimalwerte; beim Türcode steht der Saugzug auf 100. | Skala ×1 (ganze Prozent). Die HA-Skalierung ×0,1 war um den Faktor 10 zu klein und ist in 0.11.0 korrigiert. Touch-Gegenprobe bei einem Zwischenwert bleibt sinnvoll. |
| REG64 | Der aktive Kessel-Sollwert kann null sein, während REG44 weiterhin den Modus Puffer/Boiler anzeigt. | Null bedeutet hier keinen aktiven Kessel-Sollwert, nicht zwingend einen deaktivierten Betriebsmodus. Modus, Brennphase und aktuelle Anforderung getrennt betrachten. |
| REG66 | Der aktive Abgas-Sollwert ändert sich innerhalb der Regelphase. | Kein fester Zweizustandswert; REG42=7 bedeutet Regelbetrieb und belegt keine Volllast. |
| REG68 | Steigt und fällt, einschließlich wiederkehrender Nullintervalle. Der Touch zeigt eine „aktuelle Einschubmenge“ in Prozent, im verglichenen ruhenden Zustand ebenfalls null. | „Aktuelle Einschubmenge“ ist ein konkreter Kandidat für den nächsten Vergleich. Der Null-Match bestätigt weder die Funktion noch eine Prozent-Skalierung. Kein monotoner Verbrauchs- oder Laufzeitzähler; keine Umrechnung in Brennstoffmenge oder Energie. |
| REG72 | In den nachbeobachteten natürlichen Zyklen beginnt das High jeweils während Code 3 und endet im Übergang von Anbrennen zu Regelbetrieb. | Der Zusammenhang mit dem Startablauf wird gestützt; konkreter Aktor weiterhin unbekannt. Asynchrone Abfragen erlauben keine exakte Schaltreihenfolge gegenüber REG42. |
| REG76 | Wiederkehrende High-Intervalle auch bei REG42=0. | Aktivität ist nicht auf den Brennbetrieb beschränkt. Funktion, Periodizität und physische Impulsdauer bleiben offen. |
| REG78 | Lange High-Intervalle und Pulse im Standby erneut beobachtet; dabei steigt der Rücklauf bei fallender Kesseltemperatur. Dieses Muster widerspricht der bisherigen unmittelbaren Zuordnung zum Aschemotor. | Die Wärmeverschiebung stützt Pumpe oder Freigabe als Hypothese, identifiziert aber keinen Aktor. Aschemotor-Zuordnung bleibt zurückgenommen. Historische HA-IDs bleiben erhalten, gezählte Flanken sind keine bestätigten Aschezyklen. |
| REG70 / REG74 | Bisher nur null beobachtet. | Keine Aussage über dauerhafte Inaktivität oder eine Reservierung für ungenutzte Erweiterungen. |

## Aussagekraft der zusätzlichen Touch-Seiten

Die Parameterseiten erlauben einen erneuten Abgleich mehrerer bereits zugeordneter Konfigurationsregister mit ihren beschrifteten Touch-Feldern. Die übereinstimmenden Nichtnull-Parameter stützen die bestehenden Parameterzuordnungen und deren Skalierung. Das überträgt sich nicht auf die offenen Skalen der aktuellen Betriebswerte: Ein Primärluft-Grenzwert und der aktuelle Primärluftwert sind verschiedene Register.

Die I/O-Seiten zeigen unter anderem Türkontakte, Motorschutz-/Thermokontakte und die Lambdaheizung. Die Farbe eines solchen Signals belegt ohne Kenntnis der Kontaktpolarität und Anzeigelogik weder die physische Türstellung noch einen laufenden Motor. Insbesondere ist „X28-Brennraumtür offen“ zusammen mit einer grünen Anzeige kein ausreichender Türpositionsnachweis. Ein Thermokontakt der Registerreinigung ist außerdem kein Ausgangssignal ihres Motors. Anlagenoption, Eingangszustand, Zeitparameter und tatsächlicher Aktorbetrieb müssen getrennt betrachtet werden; allein ein eingetragener Reinigungszeitplan beweist keine freigegebene Reinigungsfunktion.

Ein O₂-Istwert am Touch im Zustand „Brenner Aus“ bestätigt zunächst nur, dass der angezeigte Wert auch von der Steuerung stammt. Die Anzeige der Lambdaheizung liefert zusätzlichen Betriebskontext, aber weder einen Nachweis ihrer elektrischen Leistung noch eine Bestätigung der Messgültigkeit. Aus dem ruhenden Zustand werden deshalb keine Aussagen zur Verbrennungsqualität oder zu einem Sondendefekt abgeleitet.

Die Laufzeitseite führt Steuerung, Brenner, Zellenrad und Dosierung getrennt auf und besitzt eine Anzeige „Anzahl Zündungen“. Rücksetzbedingungen und Bezugszeitraum dieses Zählers sind nicht bekannt. Er darf daher weder als Lebensdauer- oder Tageszähler bezeichnet noch allein aufgrund eines gleichen Anzeigewerts mit einem HA-Brennstartzähler gleichgesetzt werden. Eine Modbus-Adresse ist dadurch ebenfalls nicht identifiziert.

## Temperaturverlauf und Grenzen der Startdiagnose

Weitere Warmstarts zeigen, warum der ursprüngliche Vergleich mit der Starttemperatur auch zusammen mit dem geglätteten Trend Fehlmeldungen erzeugen kann: Der Kessel kühlt zunächst ab und erwärmt sich danach deutlich. Bleibt er dabei unter dem warmen Startwert, reicht eine kurze Abflachung des Trends für einen Hinweis, obwohl die Temperatur bereits vom Tiefpunkt gestiegen ist. Hohe Abgastemperaturen im selben Verlauf stützen, dass der Hinweis keinen ausgebliebenen Zündvorgang belegt. Daraus folgen weder eine bestimmte Pumpenfunktion noch eine gemessene Wärmeleistung.

Die Diagnose verwendet deshalb zusätzlich die niedrigste seit dem gültig beobachteten Start erfasste Kesseltemperatur. Der ursprüngliche Startwert bleibt separat erhalten. Der benötigte Anstieg wird gegen dieses Diagnoseminimum geprüft; ein ausreichend großer Wiederanstieg nach anfänglicher Abkühlung erfüllt damit das Kriterium. Solange der Anstieg noch fehlt, müssen zugleich ein zu kleiner geglätteter Trend und die übrigen Startbedingungen bestehen. Eine Einschaltverzögerung und getrennte Ein-/Ausschaltschwellen des Trends verhindern Meldungen durch kurze Schwankungen. Die genauen Bedingungen stehen in der [HA-Anleitung](../home-assistant/README.md).

Das bleibt eine Startdiagnose mit einstellbaren Prüfkriterien, kein Flammennachweis und keine allgemeine Stillstandsüberwachung nach bereits erreichtem Anstieg. Lücken oder nichtnumerische Rohwerte verwerfen die Diagnosebasis; Datenrückkehr reaktiviert sie nicht. Zustandshistorie und letzter Änderungszeitpunkt unterscheiden eine konstante Messung nicht zuverlässig von einem gehaltenen Wert. Die Verfügbarkeitsanzeige belegt daher weder einen frischen Modbus-Abruf noch die physische Richtigkeit aller Werte.

## O₂-Auswertung nach Betriebsphase

Ein niedriger, konstanter O₂-Wert im Standby wechselt während eines Brennzyklus in einen dynamischen Verlauf und nach dem Abschalten wieder zurück. Das stützt einen ruhenden oder inaktiven Messzustand als Erklärung; eine garantierte Kennzahl für einen ausgeschalteten Sensor ist damit nicht bewiesen. Standbywerte dürfen nicht als Verbrennungsminimum oder als Nachweis einer defekten Sonde interpretiert werden.

Die Nachbeobachtung zeigt jedoch auch sehr niedrige O₂-Rohwerte innerhalb der aufgezeichneten Phase `7`, einschließlich Aktualisierungen nach deren Eintritt. Die begleitenden asynchronen Abgleiche zeigen dabei erhöhte Abgastemperaturen und einen aktiven REG56-Kandidaten. Die Höhe des O₂-Werts allein trennt somit keinen inaktiven Zustand vom Regelbetrieb. Solche numerisch gültigen Heizphasenwerte werden nicht durch eine zusätzliche Untergrenze entfernt. Aus ihnen folgt weder eine physische Ursache noch ein Nachweis von Sondenfehler, Kalibrierung oder Verbrennungsqualität.

Die HA-Auswertung berücksichtigt deshalb O₂ nur bei aufgezeichneter Phase `7`, gültigem numerischem Rohwert und einer Aktualisierung des O₂-Zustands nach Eintritt in diese Phase. Bei sonst gültigen Daten liefert die abgeleitete Quelle außerhalb der Heizphase `unknown`, damit keine Zahl als Ersatzmessung in die Statistik gelangt. Bei ungültigen Eingangsdaten ist sie `unavailable`. Ihr eigenes Minimum ersetzt die bisher ungefilterte Kennzahl im Dashboard und kann im Standby die noch im Zeitfenster liegenden Heizwerte anzeigen. Rohsensor und alte Statistik bleiben mitsamt Historie erhalten; bestehende Werte werden nicht rückwirkend bereinigt. Der Phasenfilter verbessert den betrieblichen Bezug, bestätigt aber weder Sondenkalibrierung noch Messfrische oder Verbrennungsqualität.

Die nachgelagerte Zustandshistorie bestätigt für das geprüfte Fenster die Übernahme numerischer Rohwerte nur in Phase `7`, den Wechsel zu `unknown` beim Verlassen dieser Phase und die Minimumsänderungen einschließlich des Herausfallens älterer Tiefstwerte aus dem Zeitfenster. Ein niedriges gefiltertes Minimum ist daher nicht automatisch ein übernommener Standbywert. Diese Prüfung bezieht sich auf die aufgezeichneten HA-Zustände, nicht auf synchron gemessene physische Zustände.

## Passive Auswertung weiterer Zyklen (0.11.0)

Eine erneute Auswertung der aufgezeichneten Rohhistorie über mehrere natürliche Brennzyklen, ohne Eingriff an der Steuerung, ergibt:

- **Luftwerte in ganzen Prozent.** REG58 und REG62 treffen im Regelbetrieb exakt die eingestellten Maxima und im Nachlüften exakt die Minima; bei offener Tür steht der Saugzug auf 100. Damit ist die Skala ×1 belegt und die HA-Anzeige korrigiert. Bestehende Langzeitstatistiken dieser drei Sensoren enthalten ab der Umstellung einen Sprung um den Faktor 10; alte Werte werden nicht umgeschrieben.
- **Phasendauern entsprechen den Parametern.** Vorlüften, die feste Anfangszeit der Zündung, Anbrennen und Nachlüften dauern jeweils so lange wie im Parameterexport eingestellt. Code 9 ist damit das Nachlüften mit Minimaldrehzahlen. Code 5 ist die anschließende Wartezeit der Zündung bis zur Flammenerkennung und entfällt, wenn die Zündung schon während Code 3 erkannt wird. Die Dauer von Code 8 schwankt deutlich.
- **REG46 verhält sich wie ein Meldungscode.** Null während des gesamten Zyklus, 61 vom Zyklusende bis zum nächsten Start, 35 während eines Türtests im Standby.
- **REG68 als Einschubmenge.** Zehnerschritte, Sättigung genau bei 1000 und gemeinsame Modulation mit dem Abgas-Sollwert passen zu einer Stellgröße in Zehntelprozent. Vereinzelte Nullwerte traten bei sehr niedrigem Restsauerstoff auf; eine Einschubsperre ist dafür nur eine Hypothese.
- **REG72 als Zündung.** High vom Beginn der Zündphase bis zur erkannten Zündung, stets kürzer als die maximale Zünddauer.
- **REG78 als Pumpe.** Einschalten kurz nach Beginn des Regelbetriebs mit sprunghaft steigendem Rücklauf, Abfall zum Ausbrennen, danach und im Standby kürzere Intervalle. Der Parameterexport nennt eine Bypasspumpe und keine Pufferpumpe; das stützt eine Kesselkreis-/Bypasspumpe als Kandidaten.
- **REG76 ist unterabgetastet.** Die Impulse sind kürzer als das bisherige Abfrageintervall. Häufigkeit und Dauer lassen sich erst mit der schnelleren Abfrage beurteilen.
- **REG66** startet beim Abgas-Maximum, wird mit Annäherung an den Kessel-Sollwert zurückgenommen und fällt vor dem Ausbrennen auf den Mindestwert. REG70 und REG74 blieben null.

Die Kandidaten für REG68, REG72 und REG78 bleiben bis zum Touch-Abgleich unbestätigt (Vertrauen „?“). Benötigt wird je eine Ablesung der Ist/Soll-Seite im Regelbetrieb, der Aktorsymbole während eines Starts und der Meldungsliste.

**Anlass und Meldeweg.** Der in der Steuerung eingebaute E-Mail-Versand für Statusbericht und Störungen kann je nach Mailanbieter ausfallen, etwa wenn dieser den von der Steuerung verwendeten Übertragungsweg nicht mehr annimmt. Home Assistant bildet den Dienst deshalb nach: Tagesbericht, einstellbare Grenzwerte und Störungs-/Änderungsmeldungen, alle ausschließlich lesend. Details: [Home-Assistant-Anleitung](../home-assistant/README.md).

## Touch-Abgleich im Standby und Auswertung der gesamten Historie (0.12.0)

Ein vom Betreiber bedienter, rein lesender Rundgang durch die Touch-Seiten im Standby wurde mit gleichzeitigen Modbus-Werten verglichen; zusätzlich wurde die gesamte im Recorder verfügbare Historie der Zustands- und Binärregister ausgewertet. Es wurde nichts verstellt.

**REG46 ist die Meldungsnummer.** Die Meldungsliste des Touch führt jede Meldung mit einer Nummer. Die Nummern 35 („Brennraumtür ist offen“), 43 („Kesseltemperatur erreicht“) und 61 („Puffertemperatur erreicht“) stimmen mit den beobachteten Registerwerten und deren Zeitpunkten überein; 0 bedeutet keine Meldung. Die Kopfzeile des Touch zeigt denselben Text. Meldungen der Heizkreis- und Puffermodule tragen vierstellige Nummern und erschienen bisher nicht in REG46. Code 43 ist damit kein Fehler, sondern ein regulärer Abschaltgrund. Ein Fremdbefund von einer anderen Anlage ([PR #3](https://github.com/mschabhuettl/gilles-hpk-ra-modbus/pull/3)) ergänzt Code 28 als „Material Deckelschalter“; an der Referenzanlage trat er bisher nicht auf und ist dort nicht abgeglichen.

**REG78 ist die Rücklaufpumpe.** Die Aktoranzeige „Rücklaufpumpe“ war bei REG78=1 aktiv und nach dem Rückfall auf 0 inaktiv. Die kurzen Standbyimpulse entsprechen dem am Touch eingestellten Pumpennachlauf der Restwärmenutzung. Über die gesamte Historie entspricht die Einschaltdauer etwa der Regelbetriebszeit zuzüglich dieser Nachläufe.

**Parameter erneut bestätigt.** Die Parameterseiten zeigten für alle verglichenen Sollwert- und Zeitregister dieselben Werte wie Modbus. Im Standby stimmten außerdem Kessel-, Abgas- und Rücklauftemperatur, Kessel-Soll null, der Abgas-Sollwert, Einschubmenge null, O₂-Soll null und stehende Gebläse mit der Ist/Soll-Seite überein. Für REG56 und REG68 ist das nur der Nullabgleich; der Vergleich mit Nichtnullwerten im Regelbetrieb bleibt offen.

**O₂ im Standby ist kein Messwert.** Die Eingangsseite zeigt die Heizung der Lambdasonde im Standby als ausgeschaltet. Der im Standby konstante niedrige O₂-Wert ist daher ein Ruhewert der unbeheizten Sonde und keine Messung – das stützt die bestehende Beschränkung der O₂-Auswertung auf den Heizbetrieb.

**REG76: Kandidat Ascheaustragung.** Die Historie zeigt zwei überlagerte Muster: Impulse nach jeweils rund einer Stunde aufsummierter Brennerlaufzeit, wobei der Zähler über Zyklusgrenzen weiterläuft, und einen täglichen Impuls zu fester Uhrzeit auch im Standby, der den Stundenzähler zurücksetzt. Der Anteil der bei langsamer Abfrage getroffenen Impulse passt zu einer Dauer nahe der parametrierten Ascheaustragungsdauer. Die parametrierte Pause ist deutlich kürzer als eine Stunde, passt aber, wenn sie in Einschublaufzeit statt in Brennerzeit zählt: Die Laufzeitzähler des Touch zeigen für die Fördereinrichtungen etwa ein Viertel der Brennerlaufzeit. Das ist eine Schlussfolgerung aus Zeitmustern, kein Abgleich; die wegen deaktivierter Option ausgeschlossene Wärmetauscherreinigung scheidet als Erklärung aus.

**REG72 und Zustandscodes.** REG72 war in jedem aufgezeichneten Start genau einmal aktiv, vom Beginn der Zündung bis kurz nach der Flammenerkennung. Code 5 fehlt in einzelnen Starts mit sofortiger Flammenerkennung. Code 10 trat in der gesamten Historie nur einmal auf, in einem Abschaltpfad mit Meldung 43. REG44 blieb durchgehend im selben Modus, REG70 und REG74 blieben null.

**Nicht in der Map gefunden.** Die Informationsseiten zeigen weitere Größen, für die kein Register der getesteten Map passt: Rücklauf-Sollwert, Bunkertemperatur, Takt und Pause des Materialeinschubs, Laufzeitzähler, Anzahl der Zündungen sowie die Schutz- und Eingangskontakte. Auch die Meldungen der Heizkreis- und Puffermodule sind nur am Touch sichtbar.

## Grenzen und nächste Vergleichsbeobachtungen

HA-Verläufe enthalten Erkennungszeitpunkte asynchron abgefragter Sensoren. Unveränderte Werte werden in einer Zustandsänderungshistorie nicht als neue Messung dargestellt. Gehaltene Werte auf einem gemeinsamen Raster sind daher keine unabhängigen synchronen Messpaare. Gespeicherte High-Dauern beweisen weder die physische Laufzeit eines Motors noch eine genaue Periodizität; kurze Pulse können zwischen Abfragen fehlen.

Eine Touch-Aufnahme mit ausgeschalteten Aktoren unterstützt lediglich die Zuordnung eines ruhenden Betriebszustands. Sie identifiziert die unbekannten binären Register nicht und klärt keine Skalierung, weil null bei beiden Kandidatenskalen null bleibt. Angezeigte Puffertemperaturen belegen zudem nicht, dass diese Messwerte in der getesteten Modbus-Map exportiert werden.

Die nächste besonders hilfreiche Aufnahme ist die Ist/Soll-Seite während eines natürlichen Regelbetriebs mit Nichtnullwerten: Sie vereint O₂-Soll, aktuelle Einschubmenge und die Gebläseanzeigen und ermöglicht damit einen gemeinsamen Vergleich von REG56, REG58/60/62 und REG68. Für die unbekannten binären Register werden zusätzlich die tatsächlichen Aktoranzeigen der Hauptübersicht für Zündung, Dosierung, Zellenrad, Registerreinigung, Ascheaustragung und Rücklaufpumpe benötigt. Schutzkontaktseiten ersetzen diese Ausgangsanzeigen nicht. Für REG42=10 wird die zugehörige Brennerstatusanzeige benötigt. Für REG46=43 fehlt die Meldung der Hauptübersicht; ein natürlicher Wechsel zwischen den Statuscodes hilft, die Meldungszuordnung zu prüfen. Dafür müssen weder Heizparameter geändert noch ein zusätzlicher Brennzyklus ausgelöst werden.

Die aktuellen Vertrauensgrade und offenen Zuordnungen stehen in der [Registermap](REGISTER_MAP.md), das Vorgehen in der [Methodik](METHODOLOGY.md).

