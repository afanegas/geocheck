# Audit Erdwärmekollektoren (Grabenkollektor, GeoCollect) in Geo-Check light

Stand der Prüfung: 16.12.2026, Code-Stand `25f89e5` (Version 3.6.x, `index.html`).
Gegenstand: Rechenkern (`KOLLEKTOR_BEGIN/END`, Z. 2280–2603), Abschlagsfaktor, Anordnung der Stränge, Standortabfragen, Ergebnisanzeige und Exporte im Modus „Grabenkollektor“.
Maßstab: GeoCollect Planungs- und Installationshandbuch (Wortlaut), Anlagebeschreibung, Entscheidungshilfe, Einsteiger-Info.

## 1 Vorgehen

| Prüfung | Art | Ergebnis |
|---|---|---|
| Tabelle 7.1 (15 Zonen × 3 Böden × Entzugsleistung und Jahresarbeit, 90 Werte) gegen PDF-Text | maschinell | 0 Abweichungen |
| Formeln Kap. 4.1.1 und 4.1.3 gegen Code | Nachrechnung in Node (Block `KOLLEKTOR` aus `index.html` herausgelöst) | Umsetzung korrekt |
| Anordnung der Stränge | synthetische Polygone (Rechtecke, Dreieck, gedrehtes Rechteck, 25 m² bis 1 km²) | Packungsdichte stimmt (siehe 3.7) |
| Abschlagsfaktor und Referenzprojekte | Nachrechnung jeder Zeile von `docs/kollektor_abschlag_prompt.md` mit dem Rechenkern | Zahlen der Tabelle stimmen, Basis siehe F1 und F2 |
| Anzeige, Export, Standortabfragen | Quelltext gelesen | nicht im Browser mit Live-Diensten ausgeführt (Netz aus der Prüfumgebung nicht erreichbar) |

Nicht geprüft: Qualität der Berliner Gebäude-, Baum-, WFS- und WMS-Daten, Importpfad im Browser, und die Referenzblätter von GeoCollect (liegen mir nicht vor, nur die Auszüge in der Doku).

## 2 Gesamturteil

Der Rechenkern setzt die Handbuchformeln korrekt um, die Tabellenwerte sind fehlerfrei übernommen und die Geometrie packt zuverlässig (7,0 m² je Strang in großen Feldern). Das Ergebnis ist für eine Erstabschätzung brauchbar. Es gibt **keinen Rechenfehler im Code**. Die Befunde betreffen drei Punkte:

1. Der **Abschlagsfaktor** ist auf einer anderen Basis kalibriert als angewendet (F1) und mit den Referenzdaten nur grob begründet (F2). Bei 2.400 Volllaststunden liegt das Werkzeug 12 bis 38 % unter den Referenzprojekten.
2. Das **Handbuch ist in sich nicht ganz stimmig** (1,2 kW / JAZ 5 / 142,61 W/m²). Das Werkzeug wählt die vorsichtige Lesart, zeigt aber zwei Zeilen, die sich nicht nachrechnen lassen (F3).
3. Die **nutzbare Fläche** berücksichtigt mehrere Ausschlüsse des Handbuchs nicht (F6). Das Ergebnis ist dort tendenziell zu hoch, ohne dass die App darauf hinweist.

## 3 Befunde

Schwere: **hoch** = ändert Ergebnis spürbar und ist nicht erkennbar, **mittel** = ändert Ergebnis oder verwirrt beim Nachrechnen, **niedrig** = Feinheit.

### F1 (hoch) Abschlag: Kalibrierung und Anwendung auf verschiedener Basis

Die Anteile der Referenzprojekte sind gegen den Wert nach Kap. 4.1.1 gerechnet (Potsdam, Sand: 1,13 kW Heizleistung, 0,90 kW Entzug). Angewendet wird der Faktor aber auf den Wert nach `min(4.1.1; 4.1.3 ÷ Volllaststunden)`. Je nach Volllaststunden ist der Ausgangswert verschieden (je Strang, Potsdam, Sand, ohne Abschlag):

| Volllaststunden | Heizleistung | Entzug | Entzug je m² (Tabelle 134) |
|---|---|---|---|
| (Basis der Kalibrierung, nur 4.1.1) | 1,128 kW | 0,902 kW | 129 W/m² |
| 1.800 h (Standard) | 1,106 kW | 0,885 kW | 126 W/m² |
| 1.860 h (Handbuch, reiner Heizbetrieb) | 1,070 kW | 0,856 kW | 122 W/m² |
| 2.400 h (Heizung und Warmwasser) | 0,830 kW | 0,664 kW | 95 W/m² |

Verhältnis Werkzeug (Potsdam, Sand, auto) zu ausgeführter Leistung je Strang:

| Projekt | Stränge | real je Strang | Werkzeug 1.800 h | Werkzeug 2.400 h |
|---|---|---|---|---|
| Hotel Hamburg | 37 | 0,89 kW Entzug | 0,99 | 0,74 |
| Spelle | 40 | 1,00 kW Heiz. | 1,11 | 0,83 |
| Kita Bruchsal (2 Ebenen) | 60 | 0,90 kW Heiz. | 1,18 | 0,88 |
| MFH Lüneburg (hybrid) | 140 | 1,00 kW Heiz. | 0,85 | 0,64 |
| Feuerwache Hamburg (2 Ebenen) | 150 | 1,00 kW Heiz. | 0,83 | 0,62 |
| Altbausanierung (2 Ebenen) | 180 | 0,83 kW Heiz. | 0,94 | 0,71 |
| Winsen/Luhe | 300 | 0,50 kW Entzug | 1,06 | 0,80 |
| Salzgitter-Tiede (2 Ebenen) | 500 | 0,72 kW Heiz. | 0,92 | 0,69 |
| Berlin Maikäferpfad | 880 | 0,54 kW Entzug | 0,98 | 0,73 |
| Sportplatz-Planung (2 Ebenen) | 1.710 | 0,70 kW Heiz. | 0,95 | 0,71 |

Bei 1.800 h liegt das Werkzeug zwischen −17 % und +18 % um die Referenzen. Bei 2.400 h liegt es in allen zehn Fällen darunter (−12 % bis −38 %). Ob das ein Fehler oder eine gewollte Vorsicht ist, hängt davon ab, mit welchen Volllaststunden die Referenzprojekte geplant wurden (bekannt nur für Maikäferpfad: 2.000 h). Die Anzeige im Info-Dialog („Werkzeugwert 0,90 kW / 1,13 kW / 1,59 MWh/a“) entspricht den Standardwerten der Oberfläche nicht (0,89 / 1,11 / 1,59 bei 1.800 h).

Zusätzlich: Die Referenzen zeigen für Leistung 60 % und für Jahresarbeit 68 bis 73 %. Das Werkzeug mindert beides gleich. Für Maikäferpfad ergibt das 841 statt gemessener 955 MWh/a Entzugsarbeit (−12 %).

Empfehlung: Basis eindeutig machen. Entweder den Abschlag gegen den Wert bei den Volllaststunden des jeweiligen Projekts kalibrieren, oder ihn nur auf den 4.1.1-Wert anwenden und die Volllaststunden-Grenze danach prüfen. Mindestens die Zahlen im Info-Dialog an die Anzeige angleichen.

### F2 (mittel) Abschlag: empirisch, mehrere Einflüsse vermischt

Die Doku nennt selbst „keine Herstellerangabe, keine unabhängige Studie“. Beim Nachrechnen fallen zusätzlich auf:

- **Feldgröße ist mit Anwendung verwechselt.** Alle Felder ab 300 Strängen sind Kalte Nahwärmenetze bzw. Planungen dafür (Winsen, Salzgitter, Maikäferpfad, Sportplatz, 34-ha-Feld). Alle Felder bis 150 Stränge sind Einzelgebäude. Netz-Soletemperatur, Gleichzeitigkeit und Hybridbetrieb wirken in dieselbe Richtung wie die Feldgröße.
- **Zwei Ebenen.** Fünf der zehn Leistungsreferenzen sind zweilagig verlegt, das Werkzeug kennt nur eine Ebene. Die Ebenenzahl senkt die Leistung je Strang ebenfalls.
- **Referenz = ausgeführte Leistung, nicht Höchstleistung.** Die Feuerwache deckt z. B. nur 65 % der Höchstlast. Eine kleinere Leistung je Strang kann auch bedeuten, dass das Feld überdimensioniert wurde.
- **Nur Einebenen-Projekte** (37 → 99 %, 40 → 89 %, 140 → 89 %, 300 → 55 %, 880 → 60 %) zeigen eher einen Sprung zwischen 140 und 300 Strängen als den log-linearen Verlauf. Die Formel liefert für 140 bis 150 Stränge 0,75 bis 0,77 und liegt damit gut 15 % unter den beiden Projekten in dieser Größe.
- **Bezug zur Klimazone.** Die Anteile sind alle gegen Potsdam/Sand gerechnet. Gegen die jeweilige Zone des Projekts (Hamburg Zone 3: 1,2 kW statt 1,13 kW) sinken z. B. Hotel Hamburg auf 93 %, Spelle auf 83 %, Winsen auf 52 %.
- **Getrennte Teilflächen** werden als ein Feld gezählt. Das ist vorsichtig (keine Wechselwirkung über Abstände), aber nicht physikalisch.
- **Plausibilität der Größenordnung:** Bei n ≥ 300 ergibt der Faktor 0,6 rund 137 kWh Entzug je m² Feldfläche und Jahr (0,6 × 1,59 MWh ÷ 7 m²). Maikäferpfad: 155 kWh/(m²·a) (955 MWh ÷ 6.160 m² bei 7 m² je Strang). Das gemessene Feld Bad Nauheim (anderer Kollektortyp, zwei Ebenen) liegt bei rund 92 kWh/(m²·a). Die Richtung stimmt.

Empfehlung: Den Faktor als Orientierung kennzeichnen, mit Spanne (z. B. „plausibel 0,5 bis 0,8“). Alternativ eine Obergrenze je m² Feldfläche statt einer Funktion der Strangzahl prüfen. Die Nachprüfung mit den Ergebnissen aus KNW-Opt II (bis 2029) steht schon in der Doku und sollte terminiert werden.

### F3 (mittel) Handbuch intern uneinheitlich, Anzeige nicht nachrechenbar

- Kap. 4.1.1: 1,2 kW Heizleistung je Strang bei **JAZ 5** (80 % Entzug) ergibt **0,96 kW Entzug**.
- Ausschreibungstext (7.5): „Ein Strang … leistet i. d. R. **1 kW Entzugsleistung**“. Der Grenzwert 142,61 W/m² × 7 m² = **998 W**.
- Der Faktor 1,2 in Kap. 4.1.3 (Entzugsarbeit → Heizwärme) entspräche JAZ 6; bei JAZ 5 wäre es 1,25.

Das Werkzeug rechnet durchgängig mit 1,2 kW und 4/5. Das liegt etwa 4 % unter dem Entzug, den die Tabelle direkt ergäbe (Potsdam/Sand: 0,902 statt 0,938 kW je Strang). Die Oberfläche zeigt aber „Spez. Entzugsleistung 134 W/m²“ (Tabelle) und darunter eine „Entzugsleistung“, die 126 W/m² (1.800 h) bzw. 95 W/m² (2.400 h) entspricht. Wer n × 7 m² × 134 W/m² nachrechnet, findet eine Abweichung ohne Erklärung.

Empfehlung: Den Unterschied im Tooltip der Zeile „Entzugsleistung“ erklären (Tabellenwert, Kap. 4.1.1-Korrektur, Volllaststunden-Grenze) und bei GeoCollect nachfragen, ob 1,2 kW oder 1,25 kW gemeint ist.

### F4 (mittel) JAZ fest 5, im Sondenmodus COP 4 einstellbar

Der Entzug ist die Größe, die der Boden liefert. Die Heizleistung folgt daraus als Entzug ÷ (1 − 1/COP). Bei COP 4 wären es 1,28 kW statt 1,2 kW je Strang bei 0,96 kW Entzug, bei COP 3,5 rund 1,34 kW. Das Werkzeug unterschätzt die Heizleistung dann und überschätzt sie ab JAZ > 5. Der Hersteller nennt selbst JAZ 4 bis 5 (Anlagebeschreibung S. 12 und 15); 5 ist das obere Ende. Im Sondenmodus ist der COP einstellbar (Standard 4), im Kollektormodus nicht. Ein Vergleich beider Verfahren in der Heizleistung läuft damit mit zwei verschiedenen Annahmen.

Empfehlung: JAZ als Eingabe im Kollektormodus anbieten oder die Heizleistung als abgeleitet kennzeichnen und den Entzug als Leitwert hervorheben.

### F5 (mittel) Volllaststunden: Handbuch nennt 1.860 h, Werkzeug 1.800 h

Handbuch Kap. 4.1: „i. d. R. 2.400 h für Heizen und Warmwasserbereitung bzw. 1.860 h für reinen Heizbetrieb“. Das Werkzeug bietet 1.800 h (Standard des Companion, aus der Sondenrechnung übernommen) und 2.400 h. Bei Potsdam/Sand liegt die Umschaltgrenze zwischen Kap. 4.1.1 und 4.1.3 bei 1.766 h. Der Handbuchwert 1.860 h liegt darüber, der Standard 1.800 h kaum: Heizleistung 1,106 statt 1,070 kW (+3 %). Für Berliner Bestandsgebäude mit Warmwasser ist 2.400 h die realistischere Wahl und senkt das Ergebnis gegenüber 1.800 h um 25 %. Der Standardwert sieht deshalb günstiger aus, als das Handbuch es vorsieht.

Empfehlung: 1.860 h im Kollektormodus anbieten oder den Standard auf den Handbuchwert setzen; Hinweis, dass 2.400 h bei Warmwasser gilt.

### F6 (mittel) Nutzbare Fläche: Ausschlüsse des Handbuchs fehlen, ohne Hinweis

Gerechnet wird mit 1 m zu Gebäuden (Kap. 2.2) und 3 m bzw. Kronenradius zu Bäumen. Nicht berücksichtigt und in der App nicht genannt:

| Handbuch | Anforderung | Werkzeug |
|---|---|---|
| Kap. 2.2 | 1 m zur Grundstücksgrenze (sofern keine größeren kommunalen Abstände) | ALKIS nur als Anzeige-Layer, kein Abzug |
| Kap. 2.2 | 1 m zu Lichtschächten, Wasser- und Regenwasserleitungen; 0,3 bis 0,5 m zu Grauwasser, Drainage, anderen Medien | keine Daten, kein Hinweis |
| Kap. 2.4 | Überbauung „generell nicht möglich“; Ausnahme versickerungsfähiges Pflaster mit ≥ 270 l/(s·ha) | kein Hinweis, auch bei versiegelter Fläche |
| Kap. 2.3 | Gefälle höchstens 15 % | im README genannt als nicht berücksichtigt, in der App nicht |
| Kap. 2.1, 5.3 | 7 m² gilt „ohne Anbindeleitungen“; Verteilerschacht höchstens 20 m vom Haus | keine Zuschläge für Verteiler und Trassen |
| Kap. 2.3 | Baumabstand: Überpflanzung ist erlaubt, Wurzeltiefe höchstens 80 cm | 3 m bzw. Krone, vorsichtig (kein Befund) |

Ausgeführte Anlagen brauchen eher etwas mehr als 7 m² je Strang (Winsen 7,4 m², Lüneburg 7,6 m², Hotel 7,0 m²). Das Werkzeug packt auf 7,0 m² ohne Korridore.

Empfehlung: Unter den Ergebnissen und im Export einen festen Hinweis „Nicht berücksichtigt: Grundstücksgrenze (1 m), Leitungen, Überbauung/Versiegelung, Verteilerschächte, Gefälle“. Für Berlin lohnt der Abgleich mit der Versiegelungskarte des Umweltatlas.

### F7 (niedrig) Geometrie: Teilung in Reihenrichtung und Randeffekt

- Beim Schema „5 m, U-förmig“ liegen Stränge in Reihenrichtung im Abstand von genau 5,0 m. Das Handbuch nennt in Anlage 7.2 „Grabenlänge 5 bis 5,5 m“. Bei 5,5 m Teilung wären es bei einem 100 × 70 m großen Feld 900 statt 1.000 Stränge (−10 %). Für „10 m, gerade“ gilt dasselbe in kleinerem Maß (Länge eines Modulstrangs „10 m“).
- Die äußeren Reihen liegen auf der Polygonkante, ihre Wirkbreite von 0,35 m ragt außerhalb. Bei 5 × 5 m ergibt das 4 statt 3 Stränge, bei 10 × 10 m 14 (wie Fläche ÷ 7), ab 20 m Breite unter 3 %.
- Bestätigt: 100 × 70 m → 1.000 (Fläche ÷ 7 = 1.000), 100 × 100 m → 1.420 (1.428), gedreht 40 × 20 m → 116 (114), 1 km² → 142.800 in 7 s im Node-Test.

### F8 (niedrig) Grundwasser: Maßstab mittlerer statt höchster Stand

Das Handbuch bezieht den Abstand von 1 m (Anlage 7.7) und die Schwellen aus Kap. 4.7 auf den **höchsten** Grundwasserstand. Das Werkzeug nutzt den Flurabstand 2020 bei **mittlerem** Stand (das steht im Tooltip). Der höchste Stand liegt über dem mittleren, die Schwellen 1,5 / 2,5 / 3,5 m schlagen deshalb tendenziell zu spät an. Schichtenwasser wird nicht erfasst. Bei Flurabstand unter 1,5 m (−6 °C-Auslegung, Kap. 2.3) und bei kompaktem Lehm rechnet das Werkzeug trotzdem mit der Tabelle (−7/−10 °C) weiter und weist nur im Text darauf hin, dass die Anlage größer wird. Das Ergebnis ist dann zu hoch.

Empfehlung: Sicherheitszuschlag oder Datensatz für den höchsten Stand; bei Flurabstand unter 1,5 m die Zahlen als „nicht gültig“ kennzeichnen oder die Anzeige warnfarben setzen.

### F9 (niedrig) Bodenart Lehm/Ton

Das Handbuch verlangt für eingesandete Anlagen die Auslegung nach Sand (Kap. 2.3). Die Verfüllung mit Sand oder steinfreiem Material ist Standard (Kap. 2.1, 5.7). Lehm/Ton erhöhen den Entzug um 10 bis 21 %. Der Hinweis in der App ist vorhanden; Sand als Standard ist vorsichtig und richtig.

### F10 (niedrig) Plausibilität der Herstellerwerte

Die Anlagebeschreibung (S. 14) nennt 200 bis 250 kWh Ernte je m² unversiegelter Fläche. Die Tabelle 7.1 liegt für Sand in 13 von 15 Zonen darüber (bis 304 kWh/m²). Für Berlin (Zone 4: 237 bis 256) passt es. Die Entscheidungshilfe nennt veraltete Bezüge (EnEV, BAFA-Zuschuss bis 40 %). Sie fließen nicht ins Werkzeug ein und sollten es auch nicht.

## 4 Was geprüft und in Ordnung ist

- Tabelle 7.1 vollständig und fehlerfrei übernommen; Zone 4 (Potsdam) passt zu Berlin (DWD-Region Nordostdeutsches Tiefland).
- Kap. 4.1.1: Heizleistung je Strang 1,2 kW, anteilig weniger unter 142,61 W/m², darüber gedeckelt. Umsetzung korrekt (Zonen 1, 3, 5 ergeben 1,2 kW).
- Kap. 4.1.3: Jahresheizwärme = n × 7 m² × Tabellenwert × 1,2. Umsetzung korrekt; „kleinerer Wert gilt“ entspricht „ungünstigste Auslegung bestimmt“.
- Einbautiefe 1,5 m als Unterkante, Schwellen für Bentonit (Kap. 4.7: unter 2 m Abstand) und Anlage 7.7 (1 m) stimmen mit dem Handbuch.
- Wasserschutzgebiete: Aussage zu Zone III A/B wie Handbuch und Anlagebeschreibung; zu Zone I/II sagt das Werkzeug nur „keine Angabe“. Das ist ehrlich.
- Abschlagsfaktor stetig und monoton (Gesamtleistung steigt mit n weiter), Auto-Wert gerundet wie angezeigt, Referenzzeilen der Doku rechnerisch richtig (alle zehn Anteile nachvollzogen).
- Entzug wird richtig auf Heizleistung × 4/5 zurückgeführt, jährliche Werte begrenzen die Leistung sauber.
- Modell kennt nur eine Ebene. Das Handbuch erlaubt zwei Ebenen (Mindestabstand 65 cm) und der Hersteller wirbt mit einem Fünftel der Gebäudefläche. Das ist eine Lücke nach unten (vorsichtig), kein Fehler.

## 5 Empfohlene Reihenfolge

1. F1: Basis des Abschlags festlegen und Info-Dialog anpassen.
2. F6: Hinweisblock „nicht berücksichtigt“ in App und Export.
3. F3 und F5: Tooltips und Volllaststunden 1.860 h.
4. F4: JAZ als Eingabe oder Kennzeichnung.
5. F2 und F8: Spanne beim Abschlag, Warnung bei Grundwasser unter 1,5 m.
6. F7: bei Bedarf Teilung 5,5 m als Option.
