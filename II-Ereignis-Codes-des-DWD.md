In den Meldungen im CAP-Format ist das Wetterereignis durch einen Code beschrieben, der dort mit der Kennung II markiert ist. Die Codes haben folgende Bedeutung:

Spalten:
* II: II-Code
* type: Ereignis-Code wie in warnings.json verwendet
* c: Abschnitt der Liste
* event: Bezeichnung des Ereignisses beim DWD

# Warnungen

 II | type | c | event
---:|-----:|--:|--------------------------------------------------------------
 22 |    5 | 0 | Frost
 24 |    6 | 0 | Glätte
 31 |    0 | 0 | Gewitter
 33 |    0 | 0 | starkes Gewitter
 34 |    0 | 0 | starkes Gewitter
 36 |    0 | 0 | starkes Gewitter
 38 |    0 | 0 | starkes Gewitter
 40 |    0 | 0 | schweres Gewitter mit Orkanböen
 41 |    0 | 0 | schweres Gewitter mit extremen Orkanböen
 42 |    0 | 0 | schweres Gewitter mit heftigem Starkregen
 44 |    0 | 0 | schweres Gewitter mit Orkanböen und heftigem Starkregen
 45 |    0 | 0 | schweres Gewitter mit extremen Orkanböen und heftigem Starkregen
 46 |    0 | 0 | schweres Gewitter mit heftigem Starkregen und Hagel
 48 |    0 | 0 | schweres Gewitter mit Orkanböen, heftigem Starkregen und Hagel
 49 |    0 | 0 | schweres Gewitter mit extremen Orkanböen, heftigem Starkregen und Hagel
 51 |    1 | 0 | Windböen
 52 |    1 | 0 | Sturmböen
 53 |    1 | 0 | schwere Sturmböen
 54 |    1 | 0 | orkanartige Böen
 55 |    1 | 0 | Orkanböen
 56 |    1 | 0 | extreme Orkanböen
 57 |    1 | 0 | Starkwind
 58 |    1 | 0 | Sturm
 59 |    4 | 0 | Nebel
 61 |    2 | 0 | Starkregen
 62 |    2 | 0 | heftiger Starkregen
 63 |    2 | 0 | Dauerregen
 64 |    2 | 0 | ergiebiger Dauerregen
 65 |    2 | 0 | extrem ergiebiger Dauerregen
 66 |    2 | 0 | extrem heftiger Starkregen
 70 |    3 | 0 | leichter Schneefall
 71 |    3 | 0 | Schneefall
 72 |    3 | 0 | starker Schneefall
 73 |    3 | 0 | extrem starker Schneefall
 74 |    3 | 0 | Schneeverwehung
 75 |    3 | 0 | starke Scheeverwehung
 76 |    3 | 0 | extrem starke Schneeverwehung
 79 |    5 | 0 | Leiterseilschwingungen
 82 |    5 | 0 | strenger Frost
 84 |    6 | 0 | Glätte
 85 |    6 | 0 | Glatteis
 87 |    6 | 0 | Glatteis
 88 |    7 | 0 | Tauwetter
 89 |    7 | 0 | starkes Tauwetter
 90 |    0 | 0 | Gewitter
 91 |    0 | 0 | starkes Gewitter
 92 |    0 | 0 | schweres Gewitter
 93 |    0 | 0 | extremes Gewitter
 95 |    0 | 0 | schweres Gewitter mit extremem, heftigem Starkregen und Hagel
 96 |    0 | 0 | extremes Gewitter mit Orkanböen, extrem heftigem Starkregen und Hagel
 98 | None | 0 | Test-Warnung
 99 | None | 0 | Test-Unwetterwarnung

# Küsten-Warnungen

 II | type | c | event
---:|-----:|--:|--------------------------------------------------------------
 11 |    1 | 1 | Böen
 12 |    1 | 1 | Wind
 13 |    1 | 1 | Sturm

# Hochsee-Warnungen

 II | type | c | event
---:|-----:|--:|--------------------------------------------------------------
 14 |    1 | 2 | Starkwind
 15 |    1 | 2 | Sturm
 16 |    1 | 2 | schwerer Sturm

# Medizin-Meteorologische Warnungen

 II | type | c | event
---:|-----:|--:|--------------------------------------------------------------
246 |    9 | 3 | UV-Index
247 |    8 | 3 | starke Hitze
248 |    8 | 3 | extreme Hitze

# Vorabinformationen Unwetter

 II | type | c | event
---:|-----:|--:|--------------------------------------------------------------
 40 |    0 | 4 | Vorabinformation schweres Gewitter
 55 |    1 | 4 | Vorabinformation Orkanböen
 65 |    2 | 4 | Vorabinformation heftiger/ergiebiger Regen
 75 |    3 | 4 | Vorabinformation starker Schneefall/Schneeverwehung
 85 |    6 | 4 | Vorabinformation Glatteis
 89 |    7 | 4 | Vorabinformation starkes Tauwetter
 99 | None | 4 | Test-Vorabinformation Unwetter

Quelle: [CAP-DWD-Profil](https://www.dwd.de/DE/leistungen/opendata/help/warnungen/cap_dwd_profile_de_pdf_1_11.pdf?__blob=publicationFile&v=6)