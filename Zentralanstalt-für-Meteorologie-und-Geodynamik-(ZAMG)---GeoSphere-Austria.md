## Wer ist ZAMG / GeoSphere Austria

Die Zentralanstalt für Meteorologie und Geodynamik (ZAMG) war der österreichische Wetterdienst. Er wurde 2023 mit einer anderen Behörde zur *GeoSphere Austria* zusammengelegt.

## Nutzung der Daten in WeeWX

Es ist gar nicht so leicht herauszufinden, wo und in welcher Form der österreichische Wetterdienst Daten bereitstellt. Momentan können deshalb nur aktuelle Meßwerte der österreichischen Wetterstationen abgerufen werden.

## Aktuelle Meßwerte der ZAMG-Wetterstationen

### Konfiguration

```
[WeatherServices]
    [[current]]
        [[[Station]]]
            provider = zamg
            prefix = observation_type_prefix_for_station
            # Ausstattung der Station (optional)
            observations = air,wind,gust,precipitation,solar
```

[Liste der Stationen](https://dataset.api.hub.geosphere.at/v1/station/current/tawes-v1-10min/metadata)

### Meßgrößen

Die Namen der Meßgrößen entsprechen den Standardnamen, die WeeWX verwendet, jeweils mit dem Präfix laut Konfiguration. Der erste Buchstabe des Namens wird in einen Großbuchstaben verwandelt. Für die Außentemperatur `outTemp` wäre das bei einem Präfix `xyz` demzufolge `xyzOutTemp`.

Wenn die Daten auch per MQTT ausgegeben werden sollen, empfiehlt es sich, im Präfix *keine* Unterstreichstriche zu verwenden,
da diese in den MQTT-Topics zur Trennung von Meßgrößenname und Einheit genutzt werden. Das gilt ganz besonders bei Nutzung der Belchertown-Skin.

Folgende Meßgrößen sind definiert, aber nicht immer verfügbar:
* Zeitstempel der Meßwertaufnahme: 
  * `dateTime`: Zeitstempel der Messung 
  * `interval`: Meßinterval (1h bei POI, 10min. bei CDC)
* Sensorgruppe `air`: 
  * `pressure`: Stationsluftdruck QFE
  * `barometer`: auf Meeresniveau umgerechneter Luftdruck
  * `barometerDWD`: nach der Formel des DWD auf Meeresniveau 
  * `outTemp`: Lufttemperatur 2m über dem Boden 
  * `extraTemp1`: Lufttemperatur 5cm über dem Boden
  * `outHumidity`: relative Luftfeuchtigkeit
  * `dewpoint`: Taupunkttemperatur
* Sensorgruppe `wind`: 
  * `windSpeed`: Windgeschwindigkeit 
  * `windDir`: Windrichtung
* Sensorgruppe `gust`: 
  * `windGust`: Böengeschwindigkeit 
  * `windGustDir`: Böenrichtung
* Sensorgruppe `precipitation`: 
  * `rainDur`: Niederschlagsdauer im Meßintervall 
  * `rain`: Niederschlagsmenge im Meßintervall 
  * `rainIndex`: Niederschlagsart
* Sensorgruppe `solar`: 
  * `solarRad` 
  * `radiation`
  * `sunshineDur`: Sonnenscheindauer im Meßintervall 
  * `LS_10`
* Koordinaten:
  * `latitude`: geographische Breite der Station
  * `longitude`: geographische Länge der Station
  * `altitude`: Höhe der Station

`icon`, `icontitle`, `station_id` und `MESS_DATUM_ENDE` sind Textfelder, die nur mit `.raw` benutzt werden können.

## Vorhersage

Frei verfügbare Vorhersagen des österreichischen Wetterdienstes habe ich nicht gefunden. Aber der Deutsche Wetterdienst stellt auch für einige österreichische Orte Vorhersagen bereit.

[MOSMIX-Stationen in Österreich](./MOSMIX-Stationen-in-Österreich)

Außerdem kann man über [Open-Meteo](./Open%E2%80%90Meteo-(English)) Wettervorhersagen von verschiedenen Wetterdiensten für jeden Ort in Österreich beziehen.