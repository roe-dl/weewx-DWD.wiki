# Bewölkung

Die Bewölkung wird von den Meteorologen in Achteln gemessen: 0/8 entspricht wolkenlosem Himmel, 8/8 vollständig bedecktem Himmel. Bei den Symbolen für Nicht-Meteorologen, die hier verwendet werden, hat die Einteilung weniger Stufen. 

Die Bewölkungssymbole werden nur benutzt, wenn keine Wetterereignisse zu symbolisieren sind.

## Belchertown-Symbole (ursprüngliche Version)

Diese Symbole sind Bestandteil der Belchertown-Skin für WeeWX. 

Himmel | Tag | Nacht |
-------|----|-------|
wolkenlos, sonnig, klar | ![klar, Tag](https://www.woellsdorf-wetter.de/images/clear-day.png) clear-day.png | ![klar, Nacht](https://www.woellsdorf-wetter.de/images/clear-night.png) clear-night.png
heiter, leicht bewölkt |![heiter, Tag](https://www.woellsdorf-wetter.de/images/mostly-clear-day.png) mostly-clear-day.png | ![heiter, Nacht](https://www.woellsdorf-wetter.de/images/mostly-clear-night.png) mostly-clear-night.png
wolkig | ![wolkig, Tag](https://www.woellsdorf-wetter.de/images/partly-cloudy-day.png) partly-cloudy-day.png | ![wolkig, Nacht](https://www.woellsdorf-wetter.de/images/partly-cloudy-night.png) partly-cloudy-night.png
stark bewölkt | ![stark bewölkt, Tag](https://www.woellsdorf-wetter.de/images/mostly-cloudy-day.png) mostly-cloudy-day.png | ![stark bewölkt, Nacht](https://www.woellsdorf-wetter.de/images/mostly-cloudy-night.png) mostly-cloudy-night.png
bedeckt, trüb | ![bedeckt](https://www.woellsdorf-wetter.de/images/cloudy.png) cloudy.png | wie Tag

## DWD-Symbole

Der Deutsche Wetterdienst stellt Symbole bereit, die bei der Darstellung von Daten des Deutschen Wetterdienstes (und nur da) verwendet werden dürfen.

 wolkenlos, sonnig, klar | leicht bewölkt | stark bewölkt | bedeckt, trüb |
------------------------|----------------|---------------|---------------|
 <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/0-8.png" width="100px" alt="klar" /> | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/2-8.png" width="100px" alt="leicht bewölkt" /> | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/5-8.png" width="100px" alt="stark bewölkt" /> | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/8-8.png" width="100px" alt="bedeckt" />
0-8.png | 2-8.png | 5-8.png | 8-8.png

# Wetterzustände

## Belchertown-Symbole

Ereignis | ww | Dateiname | Symbol | Symbol (neu)
---------|----|-----------|--------|--------------|
Nieselregen, Sprühregen | 55, 53, 51 | drizzle.png | ![Nieselregen](https://www.woellsdorf-wetter.de/images/drizzle.png) | ![Nieselregen](https://belchertownweather.com/images/drizzle.png)
Regen | 82, 81, 80, 65, 63, 61 | rain.png | ![Regen](https://www.woellsdorf-wetter.de/images/rain.png) | ![Regen](https://belchertownweather.com/images/rain.png)
Schneeregen | 57, 56, 67, 66, 84, 83, 69, 68 | sleet.png | ![Schneeregen](https://www.woellsdorf-wetter.de/images/sleet.png) | ![Schneeregen](https://belchertownweather.com/images/sleet.png)
Schnee | 86, 85, 75, 73, 71 | snow.png | ![Schnee](https://www.woellsdorf-wetter.de/images/snow.png) | ![Schnee](https://belchertownweather.com/images/snow.png)
Gewitter | 95 | thunderstorm.png | ![Gewitter](https://www.woellsdorf-wetter.de/images/thunderstorm.png) | ![Gewitter](https://belchertownweather.com/images/thunderstorm.png)
Wind | | wind.png | ![Wind](https://www.woellsdorf-wetter.de/images/wind.png) | ![Wind](https://belchertownweather.com/images/wind.png)
Nebel | 49, 45 | fog.png | ![Nebel](https://www.woellsdorf-wetter.de/images/fog.png) | ![Nebel](https://belchertownweather.com/images/fog.png)

## DWD-Symbole

Der Deutsche Wetterdienst bietet einen deutlich detaillierteren Satz von Symbolen an, der mehr Wetterzustände einzeln darstellt. Auch hier gilt, daß die Symbole nur zur Darstellung von Daten verwendet werden dürfen, die vom DWD stammen.

Nur Ereignisse und Symbole, bei denen in der Spalte "MOSMIX-Priorität" eine Zahl steht, können in MOSMIX-Wettervorhersagen auch vorkommen. Wenn mehrere Ereignisse zutreffen, wird das Symbol des Ereignisses mit der höchsten Priorität ausgewählt.

Ereignis | ww | Dateiname | Symbol | MOSMIX-Priorität
---------|----|-----------|--------|------------------
Gewitter | | 28.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/28.png" width="100" alt="Gewitter" />
Gewitter | 95 | 27.png    | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/27.png" width="100" alt="Gewitter" /> | 1
Gewitter mit Hagel | | 30.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/30.png" width="100" alt="Gewitter/Hagel" />
Gewitter mit Hagel | | 29.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/29.png" width="100" alt="Gewitter/Hagel" />
Gewitter ohne Regen | | 26.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/26.png" width="100" alt="Gewitter" />
starker gefrierender (Sprüh)Regen | 57, 67| 67.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/67.png" width="100" alt="Sprühregen" /> | 2, 4
leichter gefrierender (Sprüh)Regen | 56, 66 | 66.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/66.png" width="100" alt="Sprühregen" /> | 3, 5
starker Schneeschauer | 86 | 86.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/86.png" width="100" alt="Schneeschauer" /> | 6
leichter Schneeschauer | 85 | 85.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/85.png" width="100" alt="Schneeschauer" /> | 7
starker Schneeregenschauer | 84 | 84.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/84.png" width="100" alt="Schneeregenschauer" /> | 8
leichter Schneeregenschauer | 83 | 83.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/83.png" width="100" alt="Schneeregenschauer" /> | 9
starker Regenschauer | 82, 81 | 82.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/82.png" width="100" alt="Regenschauer" /> | 10, 11
leichter Regenschauer | 80 | 80.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/80.png" width="100" alt="Regenschauer" /> | 12
starke Hagelschauer | | 88.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/88.png" width="100" alt="Hagelschauer" /> |
leichte Hagelschauer | | 87.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/87.png" width="100" alt="Hagelschauer" /> |
starker Schneefall | 75 | 16.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/16.png" width="100" alt="Schneefall" /> | 13
mäßiger Schneefall | 73 | 15.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/15.png" width="100" alt="Schneefall" /> | 14
leichter Schneefall | 71 | 14.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/14.png" width="100" alt="Schneefall" /> | 15
starker Schneeregen | 69 | 13.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/13.png" width="100" alt="Schneeregen" /> | 16
leichter Schneeregen | 68 | 12.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/12.png" width="100" alt="Schneeregen" /> | 17
starker (Sprüh)Regen | 55, 65 | 9.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/9.png" width="100" alt="Regen" /> | 18, 21
mäßiger (Sprüh)Regen | 53, 63 | 8.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/8.png" width="100" alt="Regen" /> | 19, 22
leichter (Sprüh)Regen | 51, 61 | 7.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/7.png" width="100" alt="Regen" /> | 20, 23
Nebel mit Reifansatz | 49 | 48.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/48.png" width="100" alt="Nebel/Reif" /> | 24
Nebel | 45 | 40.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/40.png" width="100" alt="Nebel" /> | 25
Hagel | | 17.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/17.png" width="100" alt="Hagel" />
Wind | | 18.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/18.png" width="100" alt="Wind" />
Glätte | | eis.png | <img src="https://www.woellsdorf-wetter.de/dwd/wettericons/eis.png" width="100" alt="Glätte" />

# Quellen

* [Belchertown-Symbole](https://github.com/poblabs/weewx-belchertown)
* [Wettersymbole des Deutschen Wetterdienstes](https://www.dwd.de/DE/wetter/warnungen_aktuell/objekt_einbindung/piktogramm_node.html)

# Verweise

* [Bewölkung](https://www.woellsdorf-wetter.de/info/clouds.html)
* [Christoph Hartmann: Wie ist das Wetter (ww)? DWD, Offenbach, 2016](https://www.dwd.de/DE/wetter/thema_des_tages/2016/2/7.html)
* [Wettercodes (ww) in CAP-Warnungen](https://www.dwd.de/DE/leistungen/opendata/help/warnungen/warning_codes_pdf.pdf?__blob=publicationFile&v=5)
* [Aeris weather icons](https://www.aerisweather.com/support/docs/api/reference/icon-list/)
* [SVG-Wetter-Icons](https://github.com/roe-dl/weathericons)
