**English version below**

Völlig unabhängig von einzelnen Wetterdiensten können mittels [`$presentweather`](./$presentweather()) Wettersymbole dargestellt werden. Symbolsätze mehrerer Anbieter werden unterstützt.

Viele Wetterdienste bieten Informationen (Karten, Vorhersagen, Warnunungen usw.) frei verfügbar an. Die Daten werden teilweise in direkt darstellbaren Formaten wie Texten und Bildern bereitgestellt, teilweise aber auch in binärer Form, die eine Decodierung und Aufbereitung beim Nutzer erfordert. 

* DWD: [Übersicht](./Deutscher-Wetterdienst), Stationsmeßwerte, [Vorhersagen](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#dwd-mosmix), Warnungen, [Niederschlagsradar](./Niederschlagsradar), [Pollenflugvorhersage](./Pollenflugvorhersage), [Biowettervorhersage](./Biowettervorhersage), [Warnstatuskarten](./Warnstatuskarten)
* ZAMG: [Stationsmeßwerte](./Zentralanstalt-für-Meteorologie-und-Geodynamik-(ZAMG)---GeoSphere-Austria)
* KNMI: [Übersicht, Textvorhersagen, Karten, Niederschlagsradar](/Koninklijk-Nederlands-Meteorologisch-Instituut-(KNMI))
* NOAA: [Beispiel](Query-Open-Geospatial-Consortium-(OGC)-Servers-(English))
* MSC: Warnungen
* Open-Meteo: [Übersicht, aktuelle Wetterwerte, Vorhersagen, aggregierte Werte aller Wetterdienste](/Open%E2%80%90Meteo-(English))
* OpenWeather: [Übersicht, berechnete aktuelle Wetterwerte, Vorhersagen](/OpenWeather-(English))

---

Independent of certain weather services you can display weather icons and symbols in skins by using the searchlist extension [`$presentweather`](./$presentweather()-(English)), provided by this WeeWX extension.

A lot of weather services around the world provide information (maps, forecasts, warnings etc.) for free. Some of it can be used directly as it is in a text or image format. Others need to be converted and processed by the user.

* DWD: [overview](./Deutscher-Wetterdienst), readings, [forecasts](https://github.com/roe-dl/weewx-DWD?tab=readme-ov-file#dwd-mosmix), warnings, [precipitation radar](./Niederschlagsradar), [pollen forecast](./Pollenflugvorhersage), [weather and health forecast](./Biowettervorhersage), [warning maps](./Warnstatuskarten)
* ZAMG: [readings](./Zentralanstalt-für-Meteorologie-und-Geodynamik-(ZAMG)---GeoSphere-Austria)
* KNMI: [overview, text forecasts, maps, precipitation radar](/Koninklijk-Nederlands-Meteorologisch-Instituut-(KNMI))
* NOAA: [example](Query-Open-Geospatial-Consortium-(OGC)-Servers-(English))
* MSC: warnings
* Open-Meteo: [overview, current weather, forecasts, summarized data of all weather services](/Open%E2%80%90Meteo-(English))
* OpenWeather: [overview, current weather, forecasts](/OpenWeather-(English))


The german weather service DWD offers several information (maps, forecasts, warnings etc.) to include in websites and home pages. Some information is available for direct display, other come in machine readable formats for post-processing by the user.

According to experience it is better not to link to the website of the DWD directly because of speed issues. Instead, download the files to your web server and provide them for your users there. Sometimes the DWD prevents the user from linking actively. Then, downloading is the only option.