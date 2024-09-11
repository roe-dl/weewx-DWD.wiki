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

POI, CDC

[POI-Stationen in Deutschland](./POI-Stationen-in-Deutschland)

## Wettervorhersagen

Zum Herunterladen und Verarbeiten der Vorhersagedaten dient das Script `dwd-mosmix`. Es kann die Daten auf viererlei Weise aufbereiten:
* als Tabellen im HTML-Format zum Einbinden in Skins mittels `#include`
* als Datenbank für WeeWX zur Anzeige als Graphik oder als Tabelle in selbstgeschriebenen WeeWX-Templates
* als JSON-Datei für die Belchertown-Skin
* als JSON-Datei zur Weiterverarbeitung mittels JavaScript im Browser oder PHP auf dem Web-Server

## Warnungen

`dwd-cap-warnings`
