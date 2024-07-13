## Deutscher Wetterdienst DWD

Der Deutsche Wetterdienst stellt Pollenflugvorhersagen einerseits in Form von Warnstufen, jeweils gültig für größere Gebiete, und andererseits als Konzentrationswerte in einem regulären Gitter bereit. Da dieses Modul das für das Gitter verwendete Format NetCDF im Moment noch nicht lesen kann, können nur die Warnstufen verarbeitet werden. 

Der DWD berechnet die Werte einmal täglich und stellt sie ca. 11:00 Uhr bereit. Bis dahin liefert die Vorhersage vom Vortag einen Wert für den aktuellen Tag.

Die Werte reichen von 0 (keine Belastung) bis 3 (hohe Belastung) in 0,5er Schritten. Sie stehen für Hasel, Erle, Esche, Birke, Gräser, Roggen, Beifuß und Ambrosia zur Verfügung.

Die Gebiete werden durch eine Zahl beschrieben:

`area` | Gebiet
-------|----------
10 | Schleswig-Holstein und Hamburg 
11 | Inseln und Marschen 
12 | Geest,Schleswig-Holstein und Hamburg 
20 | Mecklenburg-Vorpommern 
30 | Niedersachsen und Bremen
31 | Westl. Niedersachsen/Bremen 
32 | Östl. Niedersachsen 
40 | Nordrhein-Westfalen 
41 | Rhein.-Westfäl. Tiefland
42 | Ostwestfalen 
43 | Mittelgebirge NRW 
50 | Brandenburg und Berlin 
60 | Sachsen-Anhalt 
61 | Tiefland Sachsen-Anhalt 
62 | Harz
70 | Thüringen
71 | Tiefland Thüringen
72 | Mittelgebirge Thüringen
80 | Sachsen
81 | Tiefland Sachsen
82 | Mittelgebirge Sachsen
90 | Hessen
91 | Nordhessen und hess. Mittelgebirge
92 | Rhein-Main
100 | Rheinland-Pfalz und Saarland
101 | Rhein, Pfalz, Nahe und Mosel 
102 | Mittelgebirgsbereich Rheinland-Pfalz
103 | Saarland
110 | Baden-Württemberg
111 | Oberrhein und unteres Neckartal 
112 | Hohenlohe/mittlerer Neckar/Oberschwaben 
113 | Mittelgebirge Baden-Württemberg
120 | Bayern
121 | Allgäu/Oberbayern/Bay. Wald
122 | Donauniederungen
123 | Bayern nördl. der Donau, o. Bayr. Wald, o. Mainfranken 
124 | Mainfranken

Quelle: [Pollenflug-Gefahrenindex](https://opendata.dwd.de/climate_environment/health/alerts/Beschreibung_pollen_s31fg.pdf)
