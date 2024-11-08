[**English version below**](#english)

## Deutsch

### Wettersymbole darstellen

Völlig unabhängig von einzelnen Wetterdiensten können mittels [`$presentweather`](./$presentweather()) Wettersymbole dargestellt werden. Symbolsätze mehrerer Anbieter werden unterstützt.

### Daten von Wetterdiensten abholen und aufbereiten

Viele Wetterdienste bieten Informationen (Karten, Vorhersagen, Warnunungen usw.) frei verfügbar an. Die Daten werden teilweise in direkt darstellbaren Formaten wie Texten und Bildern bereitgestellt, teilweise aber auch in binärer Form, die eine Decodierung und Aufbereitung beim Nutzer erfordert. 

Wetterdienst | Wiki-Seite | erhältliche Informationen
--------------|------------|---------------------------
DWD | [Übersicht](./Deutscher-Wetterdienst) | Stationsmeßwerte, [Vorhersagen](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#dwd-mosmix), Warnungen, [Niederschlagsradar](./Niederschlagsradar), [Pollenflugvorhersage](./Pollenflugvorhersage), [Biowettervorhersage](./Biowettervorhersage), [Warnstatuskarten](./Warnstatuskarten), Bodenwetterkarte
ZAMG | [Stationsmeßwerte](./Zentralanstalt-für-Meteorologie-und-Geodynamik-(ZAMG)---GeoSphere-Austria) | Stationsmeßwerte
KNMI | [Übersicht](./Koninklijk-Nederlands-Meteorologisch-Instituut-(KNMI)) | Textvorhersagen, Karten, Niederschlagsradar
FMI | | [Radarbilder, Straßenverkehrszustand u.a.](./Query-Open-Geospatial-Consortium-(OGC)-Servers-(English)#finnish-meteorological-institute-fmi)
NOAA |  | [Karten](Query-Open-Geospatial-Consortium-(OGC)-Servers-(English)), (Vorhersagen über Open-Meteo)
MSC |  | [Warnungen](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#msc-warnings), (Vorhersagen über Open-Meteo)
Open-Meteo | [Übersicht](./Open%E2%80%90Meteo-(English)) | aktuelle Wetterwerte, Vorhersagen, aggregierte Werte aller Wetterdienste
OpenWeather | [Übersicht](./OpenWeather-(English)) | berechnete aktuelle Wetterwerte, Vorhersagen
EUMETSAT | | [Satellitenbilder](./Open-Geospatial-Consortium-(OGC)-Server-abfragen)
VAISALA Xweather | [Übersicht](./VAISALA-Xweather-(formerly-Aeris)-(English)) | aktuelles Wetter, Blitze, Liste der tropischen Wirbelstürme etc.
andere | [Übersicht](./General-Download-Interface-(English)) | jede Datei, die über ein API zugänglich ist

---

## English

### Display weather symbols

Independent of certain weather services you can display weather icons and symbols in skins by using the searchlist extension [`$presentweather`](./$presentweather()-(English)), provided by this WeeWX extension.

### Download and process data from weather services

A lot of weather services around the world provide information (maps, forecasts, warnings etc.) for free. Some of it can be used directly as it is in a text or image format. Others need to be converted and processed by the user.

Weather Service | Wiki Page | Available Data
----------------|-----------|----------------
DWD | [overview](./Deutscher-Wetterdienst) | readings, [forecasts](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#dwd-mosmix), warnings, [precipitation radar](./Niederschlagsradar), [pollen forecast](./Pollenflugvorhersage), [weather and health forecast](./Biowettervorhersage), [warning maps](./Warnstatuskarten), ground level weather map
ZAMG | [readings](./Zentralanstalt-für-Meteorologie-und-Geodynamik-(ZAMG)---GeoSphere-Austria) | station readings
KNMI | [overview](./Koninklijk-Nederlands-Meteorologisch-Instituut-(KNMI)) | text forecasts, maps, precipitation radar
FMI | | [radar maps, traffic state, etc.](./Query-Open-Geospatial-Consortium-(OGC)-Servers-(English)#finnish-meteorological-institute-fmi)
NOAA |  | [maps](Query-Open-Geospatial-Consortium-(OGC)-Servers-(English)), (forecast via Open-Meteo or [weewx-nws by John A Kline](https://github.com/chaunceygardiner/weewx-nws))
MSC |  | [warnings](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#msc-warnings), (forecast via Open-Meteo)
Open-Meteo | [overview](./Open%E2%80%90Meteo-(English)) | current weather, forecasts, summarized data of all weather services
OpenWeather | [overview](./OpenWeather-(English)) | current weather, forecasts
EUMETSAT | | [satellite pictures](./Query-Open-Geospatial-Consortium-(OGC)-Servers-(English))
VAISALA Xweather | [overview](./VAISALA-Xweather-(formerly-Aeris)-(English)) | current weather, lightning, tropical cyclones list etc.
other | [overview](./General-Download-Interface-(English)) | every file available by an API

The german weather service DWD offers several information (maps, forecasts, warnings etc.) to include in websites and home pages. Some information is available for direct display, other come in machine readable formats for post-processing by the user.

According to experience it is better not to link to the website of the DWD directly because of speed issues. Instead, download the files to your web server and provide them for your users there. Sometimes the DWD prevents the user from linking actively. Then, downloading is the only option.