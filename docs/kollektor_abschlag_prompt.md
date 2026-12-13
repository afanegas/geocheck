# Abschlag nach Feldgröße für den Grabenkollektor (GeoCollect)

Stand: 13.12.2026. Eingebaut in Geo-Check light 3.6.0 als Eingabe „Abschlagsfaktor“ mit Schalter „auto“ (Standard) und Info-Symbol mit den Referenzprojekten; eigene Werte 0,1 bis 1. Grafik der Projekte: [kollektor_abschlag.html](kollektor_abschlag.html)

## Prompt zum Einbauen

> Baue in `index.html` (Geo-Check light, Modus „Grabenkollektor“) einen Abschlag nach Feldgröße ein.
> Grundlage sind die Referenzprojekte in `docs/kollektor_abschlag_prompt.md`.
>
> **Formel** (n = Anzahl der Stränge, die das Werkzeug geometrisch anordnet):
> - n ≤ 50: Faktor 1,0 (Werte wie Handbuch, kein Abschlag)
> - 50 < n < 300: Faktor = 1,0 − 0,4 · ln(n / 50) / ln(6), also log-linear von 1,0 auf 0,6
> - n ≥ 300: Faktor 0,6
>
> **Umsetzung:**
> 1. Im DOM-freien Block `KOLLEKTOR_BEGIN/END` eine Funktion `kollektorAbschlag(n)` ergänzen (Konstanten
>    `KOLLEKTOR_ABSCHLAG = { ab: 50, bis: 300, min: 0.6 }`). `kollektorPotenzial` wendet den Faktor auf
>    Entzugsleistung, Heizleistung, Jahresentzug und Jahresheizwärme an, nicht auf die Strangzahl und nicht
>    auf den Volumenstrom (300 l/h je Strang bleibt). Die spezifische Entzugsleistung (W/m²) zeigt weiterhin
>    den Tabellenwert; der Abschlag steht in einer eigenen Zeile.
> 2. Ergebnisliste: neue Zeile „Abschlag Feldgröße“ (z. B. „75 %“), nur sichtbar bei n > 50. Tooltip:
>    „Große GeoCollect-Felder werden in ausgeführten Projekten mit weniger Leistung je Strang geplant
>    (Referenzen: bis 50 Stränge wie Handbuch, ab 300 Strängen rund 60 %).“
> 3. Hinweis unter den Ergebnissen bei n > 50: „Für große Felder rechnet das Werkzeug mit X % der Tabellenwerte.
>    Ausgeführte GeoCollect-Anlagen mit 300 und mehr Strängen (z. B. Winsen, Salzgitter-Tiede, Berlin
>    Maikäferpfad) liegen bei 53–68 % der Handbuchwerte je Strang.“
> 4. Export: PDF (Ergebnisse oder Parameter), PNG (Sub-Text bei Entzugsleistung) und GeoJSON
>    (`kollektor.abschlag`) nennen den Faktor. Import rechnet ihn aus der Strangzahl neu.
> 5. Hilfetext „Grabenkollektor“ um einen Satz zum Abschlag und zur Quelle ergänzen.
> 6. Hinweis „Volllaststunden begrenzen …“ (`kollektorHinweise`) prüfen: Er vergleicht Entzug und
>    Tabellenleistung; beide müssen mit bzw. ohne Abschlag gleich behandelt werden.
> 7. Tests: Node-Test für `kollektorAbschlag` (n = 1, 50, 51, 150, 299, 300, 5000: 1,0 / 1,0 / ≈1,0 / ≈0,755 /
>    ≈0,601 / 0,6 / 0,6) und `kollektorPotenzial` mit Abschlag; Browsertest mit einem großen Feld
>    (z. B. 100 × 70 m) und einem kleinen (20 × 7 m), beide Verfahren, Export und Import.
> 8. Changelog-Eintrag und Version (3.6.1 bzw. nächste Version), README-Satz. Daran erinnern, dass der
>    Changelog im Companion-Repo (`backend/data/docs/changelog_light.md`) gespiegelt werden muss und dass
>    `index.html` dort gepflegt wird.
> 9. Die Grafik `docs/kollektor_abschlag.html` so anpassen, dass die gestrichelte Linie die eingebaute
>    Formel zeigt (Funktion `faktor` im Skript, Legende).
>
> Keine anderen Rechenwerte ändern (Tabelle 7.1, JAZ 5, 7 m² je Strang, Abstände).

## Bezugswerte des Werkzeugs (100 %)

Potsdam (Zone 4), Sand, je Strang, Rechnung nach Handbuch Kap. 4.1.1 (1,2 kW × 134 ÷ 142,61) und 4.1.3 (237 kWh/m² × 7 m² × 1,2):
0,90 kW Entzug, 1,13 kW Heizleistung, 1,59 MWh/a Entzug, 1,99 MWh/a Heizwärme, 7 m² Fläche (eine Ebene). Vor der Umstellung auf die Handbuchformeln (Entwicklungsstand 12.12.2026) waren es 0,94 kW, 1,17 kW und 1,66 MWh/a; die Anteile unten sind auf die neuen Werte umgerechnet (rund +4 %).

Hinweis: Die Referenzwerte stehen nicht alle für denselben Standort und Boden; die Tabelle 7.1 schwankt je
Klimazone um etwa ±15 %. Der Vergleich ist deshalb nur grob.

## Referenzprojekte

### Leistung

| Projekt | Stränge | Ebenen | Fläche | Angabe | je Strang | Anteil | Quelle |
|---|---|---|---|---|---|---|---|
| Boardinghaus Hamburg-St. Pauli | 37 (370 Kollektoren) | 1 | 259 m² | 33 kW Entzug, WP 40 kW, JAZ 4,5, 1.085 m² beheizt | 0,89 kW Entzug | 99 % | GeoCollect-Referenzblatt „Hotel Hamburg“ (250728), [geocollect.de/referenzen](https://www.geocollect.de/referenzen) |
| Fitnessstudio MatrixFit, Spelle | 40 (400) | 1 | ca. 400 m² | 40 kW Heizleistung, JAZ 5,2, 1.230 m² beheizt | 1,00 kW Heizleistung | 89 % | Referenzblatt „Fitnessstudio Spelle“ (250704), [Pressemitteilung 2021](https://www.geocollect.de/Presse/GC-PM_2021-05-25_Fit-fuer-eine-klimagerechte-Zukunft-Matrixfit-GeoCollect.pdf) |
| Kita Bruchsal-Heidelsheim | 60 (600) | 2 | 280 m² | 54 kW Heizleistung, 44,9 kW Kühlung, JAZ 4,96, 1.758 m² beheizt | 0,90 kW Heizleistung | 80 % | Referenzblatt „Kita Bruchsal-Heidelsheim“ (250625), [geocollect.de/referenzen](https://www.geocollect.de/referenzen) |
| 2 MFH Lüneburg, Bj. 1962, 44 Wohnungen | 140 (2 × 70) | 1 laut Referenzblatt, 2 laut Präsentation | 2 × 530 m² | 2 × 70 kW Heizleistung, dazu 2 × 40 kW Energiezäune, JAZ 4,5, 2.919 m², 295 MWh/a Bedarf | 1,00 kW Heizleistung | 89 % (Sonderfall: hybrid, Pendelspeicher) | Referenzblatt „MFH Lüneburg“ (250710), [Umweltbundesamt](https://www.umweltbundesamt.de/100-prozent-erneuerbare-waerme-fuer-lueneburger), [Präsentation Geotherm Offenburg](https://www.geotherm-offenburg.de//sites/geotherm-offenburg.de/files/media_document/2024-03/Tag%201_K2_14_50%20Uhr_Frotscher.pdf) |
| Feuer- und Rettungswache Hamburg-Finkenwerder | 150 (1.500) | 2 | 450 m² | 150 kW Heizleistung (ca. 65 % der Höchstlast), 130 kW Kühlung, JAZ ca. 5, ca. 6.000 m² | 1,00 kW Heizleistung | 89 % | Referenzblatt „Feuer- und Rettungswache HH“ (250731), [geocollect.de/referenzen](https://www.geocollect.de/referenzen) |
| Altbausanierung (Ort nicht genannt) | 180 | 2 (1,5 und 2,5 m) | – | 150 kW Heizlast, JAZ 4,7 | 0,83 kW Heizleistung | 74 % | [Präsentation Chemnitzer Energiedialog](https://d2vw8mc5mcb3gm.cloudfront.net/fileadmin/chemnitz/media/unsere-stadt/umwelt/veranstaltungen/250127_Energiedialog/7_GeoCollect_Chemnitzer_Energiedialog.pdf) |
| Kaltes Nahwärmenetz Winsen/Luhe | 300 (3.000) | 1 | 2.220 m² | 150 kW Entzug, 180 kW Heizleistung (B0/W35), JAZ ca. 5, 10.080 m² beheizt, 21 EFH, 12 DH, 5 RH à 3, 2 MFH | 0,50 kW Entzug / 0,60 kW Heizleistung | 55 % / 53 % | Referenzblatt „Kaltes Nahwärmenetz Winsen/Luhe“ (250728), [BWP-Referenz](https://www.waermepumpe.de/verband/referenzobjekte/kaltes-nahwaermenetz-mit-oberflaechennaher-geothermie-in-winsen/) |
| Kaltes Nahwärmenetz (Ort nicht genannt) | 408 | ? | – | 370 kW (Entzug oder Heizleistung unklar) | 0,91 kW | 80–100 % (unklar) | [Präsentation Geotherm Offenburg](https://www.geotherm-offenburg.de//sites/geotherm-offenburg.de/files/media_document/2024-03/Tag%201_K2_14_50%20Uhr_Frotscher.pdf), [Kurzpräsentation Quartierslösungen](https://www.waermepumpe.de/fileadmin/user_upload/bwp_service/Forum_Waermepumpe/Praesentationen/Vortraege_19._Forum_Waermepumpe/Tag_2/GeoCollect_-_Kurzpraesentation_GeoCollect_Quartiersloesungen.pdf) |
| Kaltes Nahwärmenetz Salzgitter-Tiede (größte gebaute Anlage, Stand 1. Hj. 2025) | 500 (5.000) | 2 (1,5 und 3,0 m), 2 Felder | 1.750 m² | 360 kW Heizleistung (B0/W35), JAZ 4,8, 51 WE | 0,72 kW Heizleistung | 64 % | Referenzblatt „Kaltes Nahwärmenetz Salzgitter-Tiede“ (250625), [geocollect.de/referenzen](https://www.geocollect.de/referenzen) |
| Berlin, Maikäferpfad (Sportplatz Reinfelder Schule, 3 Schulgebäude und Turnhalle) | 880 (8.800) | 1 (1,5 m) | – (Sportplatz) | 477 kW Entzug, 9.879 m² angeschlossen | 0,54 kW Entzug | 60 % | [Consulting Janssen](https://consulting-janssen.de/projekte/477-kilowatt-kalte-nahwaerme-aus-8-800-erdwaermekollektoren-fuer-drei-schulen-und-eine-turnhalle/), [entwicklungsstadt.de](https://www.entwicklungsstadt.de/erdwaerme-unter-dem-spielfeld-wie-berlin-einen-fussballplatz-zur-energiequelle-macht/), [stadt+werk](https://www.stadt-und-werk.de/k21-meldungen/kicken-und-waermen/) |
| Sportplatz-Beispiel 100 × 70 m (Planung) | 1.710 (930 oben, 780 unten) | 2 (1,5 und 2,5 m) | ca. 7.000 m² | 1,2 MW Wärmepumpenleistung, JAZ 3,0 bei 90 °C | 0,70 kW Heizleistung | 62 % (Planung) | [Präsentation Chemnitzer Energiedialog](https://d2vw8mc5mcb3gm.cloudfront.net/fileadmin/chemnitz/media/unsere-stadt/umwelt/veranstaltungen/250127_Energiedialog/7_GeoCollect_Chemnitzer_Energiedialog.pdf) |

### Jahresarbeit

| Projekt | Stränge | Angabe | je Strang | Anteil | Quelle |
|---|---|---|---|---|---|
| Berlin, Maikäferpfad | 880 | 954,8 MWh/a Entzugsarbeit (= 2.000 Volllaststunden), ersetzt 1,23 GWh Erdgas | 1,09 MWh/a | 68 % | [Consulting Janssen](https://consulting-janssen.de/projekte/477-kilowatt-kalte-nahwaerme-aus-8-800-erdwaermekollektoren-fuer-drei-schulen-und-eine-turnhalle/) |
| Sportplatz-Beispiel (Planung) | 1.710 | knapp 2.000 MWh/a Entzugsarbeit | 1,17 MWh/a | 73 % (Planung) | [Präsentation Chemnitzer Energiedialog](https://d2vw8mc5mcb3gm.cloudfront.net/fileadmin/chemnitz/media/unsere-stadt/umwelt/veranstaltungen/250127_Energiedialog/7_GeoCollect_Chemnitzer_Energiedialog.pdf) |
| Feld 34 ha mit PVT (Planung) | 4.833 | 5.000 MWh/a Entzugsarbeit, WP 3,1 MW, PVT 6,8 MWp | 1,03 MWh/a | 65 % (Planung, hybrid) | [Präsentation Chemnitzer Energiedialog](https://d2vw8mc5mcb3gm.cloudfront.net/fileadmin/chemnitz/media/unsere-stadt/umwelt/veranstaltungen/250127_Energiedialog/7_GeoCollect_Chemnitzer_Energiedialog.pdf) |
| Winsen/Luhe | 300 | „etwa 100 MWh“ aus dem Verteilnetz | 0,33 MWh/a | 21 % (nicht verwendet: Gebiet vermutlich noch nicht voll bezogen) | [BWP-Referenz](https://www.waermepumpe.de/verband/referenzobjekte/kaltes-nahwaermenetz-mit-oberflaechennaher-geothermie-in-winsen/) |

### Ohne verwertbare Leistung

| Projekt | Angabe | Quelle |
|---|---|---|
| Neubaugebiet Niedersachsen | 500 Stränge, 5.000 Kollektoren, keine Leistung, kein Ort | [Hawle](https://www.hawle.de/en/news/news-overview/news-details/when-technology-meets-sustainability-cold-local-heating-for-lower-saxony/) |
| Gewerbegebäude | 120 kW, keine Strangzahl | [Präsentation Geotherm Offenburg](https://www.geotherm-offenburg.de//sites/geotherm-offenburg.de/files/media_document/2024-03/Tag%201_K2_14_50%20Uhr_Frotscher.pdf) |
| Bivalente Anlage (Ort nicht genannt) | 40 kW WP + 150 kW Gas; Variante A 72 Stränge, realisiert B 40 Stränge | [Präsentation Chemnitzer Energiedialog](https://d2vw8mc5mcb3gm.cloudfront.net/fileadmin/chemnitz/media/unsere-stadt/umwelt/veranstaltungen/250127_Energiedialog/7_GeoCollect_Chemnitzer_Energiedialog.pdf) |
| Neustadt am Rübenberge | 500 kW, 900 MWh/a, Kollektorflächen 6.750 + 3.900 m²; Hersteller nicht genannt | [Leuphana, Präsentation Lindauer](https://www.leuphana.de/fileadmin/user_upload/Forschungseinrichtungen/ibfg/personen/holstenkamp_lars/files/Dieter_Lindauer___Praxisbeispiel_Erfahrungen_mit_der_Finanzierung_eines__kalten_Waermenetzes_in_Neustadt_am_Ruebenberge_und.pdf) |
| Bad Nauheim, Soest | große Kollektorfelder, Hersteller nicht GeoCollect bzw. nicht genannt | [Tagesspiegel Background](https://background.tagesspiegel.de/energie-und-klima/briefing/groesster-erdkollektor-heizt-in-bad-nauheim), [TH Nürnberg KNW-Opt](https://www.th-nuernberg.de/fileadmin/institute/ieg/ieg_bilder/Projekte/Oberfl%C3%A4chennahste_Geothermie/KNW-Opt_de.pdf) |

### Herstellerangaben zur Auslegung

- Handbuch Kap. 4.1.1: Stränge = Heizlast ÷ 1,2 (1,2 kW Heizleistung je Strang); Kap. 4.1.3: Jahreswärmebedarf ÷ Tabellenwert ÷ 7 ÷ 1,2.
- „Ein Strang mit 10 Modulen leistet i. d. R. 1 kW Entzugsleistung“ (Handbuch, Ausschreibungstext).
- „Pro Kilowatt Leistung der Wärmepumpe wird ein Strang mit zehn Kollektoren im Erdreich vergraben“ ([Pressemitteilung April 2021](https://www.geocollect.de/Presse/GC-PM_2021-04-23_Effiziente-Erdwaerme-ohne-Bohren.pdf)).
- Ca. 7 m² je kW Wärmepumpenleistung bei einer Ebene, ca. 4 m² bei zwei Ebenen ([Kurzpräsentation Quartierslösungen](https://www.waermepumpe.de/fileadmin/user_upload/bwp_service/Forum_Waermepumpe/Praesentationen/Vortraege_19._Forum_Waermepumpe/Tag_2/GeoCollect_-_Kurzpraesentation_GeoCollect_Quartiersloesungen.pdf)).
- Flächenbedarf ein Drittel der Gebäudenutzfläche, zwei Ebenen ein Fünftel ([IKZ](https://www.ikz.de/heizungstechnik/news/detail/geocollect-erdkollektoren-als-schluesselkomponente-kalter-nahwaermenetze/)).

### Prüfung des Vorschlags gegen die Referenzen

| Projekt | Stränge | Referenz | Formel |
|---|---|---|---|
| Hotel Hamburg | 37 | 99 % | 100 % |
| Fitnessstudio Spelle | 40 | 89 % | 100 % |
| Kita Bruchsal (2 Ebenen) | 60 | 80 % | 96 % |
| MFH Lüneburg (hybrid) | 140 | 89 % | 77 % |
| Feuerwache Hamburg | 150 | 89 % | 75 % |
| Altbausanierung | 180 | 74 % | 71 % |
| Winsen | 300 | 55 % | 60 % |
| Salzgitter-Tiede | 500 | 64 % | 60 % |
| Maikäferpfad | 880 | 60 % (Leistung), 68 % (Arbeit) | 60 % |
| Sportplatz-Beispiel | 1.710 | 62 % / 73 % | 60 % |

Die Referenzblätter (Dateinamen 2506xx–2507xx, z. B. `250728_Referenz_GeoCollect_Kaltes_Nahwaermenetz_Winsen_Luhe.pdf`)
stammen von GeoCollect und wurden als PDF bereitgestellt. Sie sind vermutlich über
[geocollect.de/referenzen](https://www.geocollect.de/referenzen) abrufbar; die Seite war aus der Arbeitsumgebung nicht erreichbar.

## Literatur zu Simulation und Dimensionierung

Stand der Recherche: Dezember 2026. Es gibt **keine unabhängige wissenschaftliche Arbeit zu
GeoCollect selbst**, also keine Simulation, keine Messauswertung und keine Untersuchung zur Feldgröße.
Die Herstellerwerte (142,61 W/m², 1,2 kW Heizleistung pro Strang) sind nur in eigenen Unterlagen
und im EU-Projekt belegt. Die folgenden Arbeiten behandeln verwandte Kollektortypen und stützen
den Abschlag nur qualitativ.

| Quelle | Thema | Was sie zur Feldgröße bzw. gegenseitigen Beeinflussung sagt |
|---|---|---|
| CORDIS, Projekt 768292 „GeoCollector“ (Holzammer + GeoCollect, 2017–2019, EU-Beitrag 2,09 Mio. €), [cordis.europa.eu/project/id/768292](https://cordis.europa.eu/project/id/768292) | Markteinführung des Moduls | Nennt 142,61 W/m², 1/7 der Fläche herkömmlicher Kollektoren und 35 m² für 5 kW Entzug; „wissenschaftlich nachgewiesen“, aber ohne veröffentlichte Messreihen. Nichts zur Feldgröße. |
| Rammler, M.; Bertermann, D. (2025): Großkollektoranlage Bad Nauheim. *Grundwasser*, [doi:10.1007/s00767-024-00580-x](https://doi.org/10.1007/s00767-024-00580-x) | Messdaten eines großen Flächenkollektorfelds (2 Ebenen, 1,5 und 2,9 m, ca. 22.000 m², kein GeoCollect) | Entzug 0,81 GWh (2022) und 1,01 GWh (2023) bei Auslegung auf 2,3 GWh/a. In der **Feldmitte kühlt der Boden stärker ab**, die Autoren führen das auf die gegenseitige Beeinflussung der Kollektorabschnitte zurück. Das ist der einzige gemessene Hinweis auf einen Feldgrößeneffekt. Rund 92 kWh/m² Grundfläche und Jahr. |
| Stockinger, V. (2025): KNW-Opt II – Kalte Nahwärme skalieren mit echten Messdaten. *Geothermische Energie* 112 | Forschungsprojekt 2025–2029 (Bad Nauheim, Soest 31.700 m²) | Noch keine Ergebnisse. Ziel sind Planungsregeln für Großkollektoranlagen; **später prüfen**, ob daraus ein belastbarer Abschlag ableitbar ist. |
| Van de Ven, A.; Bayer, P.; Koenigsdorff, R. (2024): Finite plane source model for planar trench collectors. *Geothermics* 124, 103123, [doi:10.1016/j.geothermics.2024.103123](https://doi.org/10.1016/j.geothermics.2024.103123) | Analytisches Modell für Plattengrabenkollektoren (Versuchsfeld Biberach, Platte 7 × 1,2 m) | Ein einzelner Kollektor. Benachbarte Kollektoren lassen sich per räumlicher Superposition ergänzen; damit wäre ein Feldabschlag berechenbar. |
| Van de Ven et al. (2025): Freezing and thawing around ground heat collectors. *Geothermal Energy* 13:43, [doi:10.1186/s40517-025-00367-0](https://doi.org/10.1186/s40517-025-00367-0) | Vereisung um Horizontal- und Grabenkollektoren | Die maximale Frostausbreitung ist ein Auslegungskriterium, damit Frostzonen benachbarter Kollektoren nicht zusammenwachsen. Für GeoCollect mit 0,7 m Abstand relevant, aber nicht beziffert. |
| Van de Ven et al. (2025): Thermal response test data of ground heat collectors. *Scientific Data*, [doi:10.1038/s41597-025-06072-8](https://doi.org/10.1038/s41597-025-06072-8) | Messdatensatz Biberach | Einspeisung 105–183 W/m², Entzug ca. 83 W/m² im Kurzzeittest. Einzelkollektoren, keine Felddaten. |
| Van de Ven, A. (2025): Contributions to analytical, consistent modelling of borehole heat exchangers and ground heat collectors. Dissertation, Universität Halle-Wittenberg (opendata.uni-halle.de) | Modellrahmen für Sonden und Kollektoren | Nennt die **thermische Charakterisierung von Kollektorfeldern**, also die gegenseitige Beeinflussung benachbarter Kollektoren, ausdrücklich als **offene Forschungsfrage**. Langzeitdaten zur Validierung fehlen noch. |
| Mirchev, N. (2014): Numerische Simulation von Flächen-, Graben- und Steilkollektoren. Diplomarbeit, TU Wien | 2D-FE-Simulation eines einzelnen Grabens (4,8 m tief, 1,5 m breit, 26 Rohre) | Grabenkollektor ca. 17,5 W/m² (2400 h/a) bzw. 23,3 W/m² (1800 h/a). Die Leistung sinkt ohne Regeneration über 4 Jahre um ca. 6 %. Breitere Gräben bringen mehr Leistung, weil sich die beiden Rohrspalten weniger beeinflussen. Kein Mehrgraben- oder Feldmodell. |
| Zschoke, K. et al.: Machbarkeitsstudie Erdwärme in sächsischen Quartieren. Abschlussbericht für das LfULG | Quartiersversorgung mit oberflächennaher Geothermie | Nur allgemein: Flächenkollektoren brauchen etwa die doppelte beheizte Wohnfläche; versiegelte oder beschattete Oberflächen mindern die Leistung erheblich. In den Fallstudien werden Kollektoren als „nicht machbar“ bzw. „nicht zu empfehlen“ eingestuft. Keine Werte zur Feldgröße. |

### Folgerung für den Abschlag

- Der Abschlag bleibt **empirisch** aus den Referenzprojekten abgeleitet. Kein Modell und keine
  Norm liefert dafür einen Wert.
- Die Messung in Bad Nauheim und die Forschungsliteratur bestätigen die Richtung:
  Große Felder kühlen in der Mitte stärker ab, weil sich die Kollektoren gegenseitig beeinflussen.
- Ein berechneter Abschlag wäre mit dem Superpositionsansatz von Van de Ven et al. möglich.
  Dafür bräuchte man die Bodenparameter und Lastprofile je Standort; das geht über ein Potenzialwerkzeug hinaus.
- Sobald KNW-Opt II Ergebnisse veröffentlicht (Laufzeit bis April 2029), sollte der Abschlag damit
  überprüft werden.
