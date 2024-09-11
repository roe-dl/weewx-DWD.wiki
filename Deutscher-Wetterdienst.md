## Einleitung

Der Deutsche Wetterdienst bietet ausdrücklich Informationen (Karten, Vorhersagen, Warnungen usw.) zur Einbindung in private Homepages an. Manche Informationen stehen als Dateien zum Verlinken zur Verfügung, andere werden in maschinenlesbaren Formaten zur Weiterverarbeitung durch eigene Programme des Anwenders bereitgestellt.

Erfahrungsgemäß empfiehlt es sich aus Geschwindigkeitsgründen, nicht auf Seiten des Wetterdienstes zu verlinken, sondern die Dateien herunterzuladen und auf eigenem Web-Space bereitzustellen. Der Seitenaufbau wird dadurch deutlich beschleunigt. Das ist auch der Wunsch des Deutschen Wetterdienstes. An manchen Stellen verhindert er die Verlinkung sogar aktiv und ermöglicht nur das Herunterladen durch Skripte.

## Nutzung von Daten des Deutschen Wetterdienstes mit WeeWX

Mit dieser WeeWX-Erweiterung können die verschiedensten Daten vom Deutschen Wetterdienst bezogen und aufbereitet werden. Die dafür nötigen Einstellungen sind entweder in den folgenden Abschnitten oder auf eigenen Seiten beschrieben.

* [Aktuelle Meßwerte von DWD-Wetterstationen als Werte in WeeWX](#aktuelle-meßwerte-von-dwd-wetterstationen-als-werte-in-weewx)
* [Wettervorhersage als HTML-Tabelle, JSON-Datei oder Datenbank für WeeWX](#wettervorhersagen)
* [Pollenflugvorhersage](./Pollenflugvorhersage)
* [Biowettervorhersage](./Biowettervorhersage)
* [Niederschlagsradar](./Niederschlagsradar)
* [Wetterwarnungen](#warnungen)
* [Warnstatuskarten](./Warnstatuskarten)

## Aktuelle Meßwerte von DWD-Wetterstationen als Werte in WeeWX

Die aktuellen Meßwerte der POI- und CDC-Stationen können in WeeWX als Meßwerte (observation type) genutzt werden. Da die Werte vom DWD mit erheblicher Verzögerung bereitgestellt werden, können sie nicht mit in die normale Datenbank gespeichert werden. Stattdessen werden sie in eine eigene SQLITE-Datenbank gespeichert, die in WeeWX als "Binding" eingebunden werden kann. So ist dann auch die Darstellung als Diagramme und der Zugriff auf ältere Werte möglich.

### Konfiguration

Für jede Station muß ein Abschnitt unter `[WeatherServices][[current]]` eingetragen werden.

```
[DataBindings]
    ...
    [[cdc10_binding]]
        database = cdc10_sqlite
        table_name = archive
        manager = weewx.manager.Manager
        schema = schemas.dwd.schema
    ...
[Databases]
    ...
    [[cdc10_sqlite]]
        database_name = weatherservices-readings-DWDsave-10.sdb
        database_type = SQLite
    ...
...
[WeatherServices]
    [[current]]
        # POI-Station
        [[[station_code]]]
            provider = DWD
            model = POI
            prefix = observation_type_prefix_for_station
        # CDC-Station
        [[[station_id]]]
            provider = DWD
            model = CDC
            prefix = observation_type_prefix_for_station
            # Ausstattung der Wetterstation (optional)
            observations = air,wind,gust,precipitation,solar
```

[POI-Stationen in Deutschland](./POI-Stationen-in-Deutschland)

## Wettervorhersagen

Zum Herunterladen und Verarbeiten der Vorhersagedaten dient das Script `dwd-mosmix`. Es kann die Daten auf viererlei Weise aufbereiten:
* als Tabellen im HTML-Format zum Einbinden in Skins mittels `#include` (Option `--html`)
* als Datenbank für WeeWX zur Anzeige als Graphik oder als Tabelle in selbstgeschriebenen WeeWX-Templates (Option `--database`)
* als JSON-Datei für die Belchertown-Skin (Option `--belchertown`)
* als JSON-Datei zur Weiterverarbeitung mittels JavaScript im Browser oder PHP auf dem Web-Server (Option `--json`)

Die Vorhersagen werden für etwa 6000 verschiedene Orte auf der Welt berechnet, die durch ein Kürzel benannt werden:
* [MOSMIX-Stationen Deutschland Nord](./MOSMIX-Stationen-in-Deutschland-(Nord))
* [MOSMIX-Stationen Deutschland Ost](./MOSMIX-Stationen-in-Deutschland-(Ost))
* [MOSMIX-Stationen Deutschland Süd](./MOSMIX-Stationen-in-Deutschland-(Süd))
* [MOSMIX-Stationen Tschechien](./MOSMIX-Stationen-in-Tschechien)
* [MOSMIX-Stationen Österreich](./MOSMIX-Stationen-in-Österreich)
* [MOSMIX-Stationen Schweiz](./MOSMIX-Stationen-Schweiz)

Eine Übersicht über die verfügbaren Wetterelemente gibt:
* [MOSMIX-Elemente](./MOSMIX-Elemente)

## Warnungen

`dwd-cap-warnings`
