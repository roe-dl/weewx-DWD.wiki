## DWD-Warnkarte "Gebietszusammenfassung mit Legende"

Die Karten zeigen vor dem Hintergrund eines Satellitenbildes den aktuellen Warnstatus mit Farbflächen und verkehrzeichenähnlichen Symbolen. Die Karten werden in unregelmäßigen Abständen mehrmals täglich aktualisiert.

### Konfiguration

Die Konfiguration steht im Abschnitt `[WeatherServices]` der `weewx.conf`.

Der Unterabschnitt `[[[Schilder]]]` kann sich mit unterschiedlichen Namen (z.B. `SchilderEM`, `SchilderHA` usw.) wiederholen, wenn mehrere Karten heruntergeladen werden sollen.

```
[WeatherServices]
    path = /etc/weewx/skins/SKINNAME/dwd
    ...
    [[download]]
        [[[Schilder]]]
            provider = DWD
            model = warning-map-with-symbols
            area = ...
```

Die Schlüssel haben folgende Bedeutung:

* `path`: Ort, an den die heruntergeladene Karte gespeichert werden soll
* `provider`: hier `DWD`, da die Karte vom Deutschen Wetterdienst bereitgestellt wird
* `model`: hier `warning-map-with-symbols` für diese Karte
* `area`: Gebiet, für das die Karte heruntergeladen werden soll

Damit die Warnkarte auf den Server hochgeladen wird, muß sie in `skin.conf` ergänzt werden, zum Beispiel:

```
[CopyGenerator]
    ...
    copy_always = ...,dwd/SchilderLZ.jpg
```

`LZ` ist durch den Gebietscode zu ersetzen, der beim Schlüssel `area` angegeben wurde.

### Gebiete

Folgende Karten werden bereitgestellt:

`area` | Gebiet
-------|--------
`EM`   | Nordrhein-Westfalen
`HA`   | Schleswig-Holstein, Niedersachsen, Hamburg, Bremen, Nordrhein-Westfalen
`LZ`   | Sachsen, Sachsen-Anhalt, Thüringen
`MS`   | Bayern
`OF`   | Hessen, Rheinland-Pfalz, Saarland
`PD`   | Berlin, Brandenburg, Mecklenburg-Vorpommern
`SU`   | Baden-Württemberg
`Bodensee` | Bodensee
`D`    | Deutschland insgesamt

### Verwendung in Skins

Die Datei wird als Graphik eingebunden. 

```
<img src="$relative_url/dwd/SchilderLZ.jpg?v=<%=os.path.getmtime("/etc/weewx/skins/SKINNAME/dwd/SchilderLZ.jpg")%>" />
```

`LZ` ist durch den Gebietscode zu ersetzen, der beim Schlüssel `area` angegeben wurde. `os.path.getmtime` ist erforderlich, damit beim Nutzer bei einem Update die aktuelle Datei vom Server geladen und nicht eine veraltete Version aus dem Cache angezeigt wird. `$relative_url` steht für den relativen Pfad zwischen der Webseite, in die die Graphik eingebunden wurde, und dem Grundverzeichnis der Skin. Aufgelöst ist das typischerweise entweder `.` oder `..`.

## Copyright/Urheberrechtsangaben/Nutzungsbedingungen

Bitte beachten Sie die Nutzungsbedingungen des Herausgebers, hier des Deutschen Wetterdienstes. 

## Verweise

* [DWD-Homepagewetter](https://www.dwd.de/DE/wetter/warnungen_aktuell/objekt_einbindung/objekteinbindung_node.html#doc582840bodyText6)
