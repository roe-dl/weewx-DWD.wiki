Mit der SearchList-Erweiterung `$presentweather` kann auch das Stationsmodell aus Wetterkarten als SVG-Graphik erzeugt werden.

Beispiel:
```
$presentweather(ww=$current.ww,n=$hour($data_binding='dwd_binding').cloudcover.avg.raw,windDir=$current.windDir,windSpeed=$current.windSpeed,outTemp=$current.outTemp,dewpoint=$current.dewpoint,barometer=$span(hour_delta=3).barometer).station(format='DWD',width=40)
```

Parameter von `$presentweather`:
* `ww`: Hier wird der Wert aus den aktuellen Meßwerten genommen. Das setzt ein Meßgerät voraus, das ihn liefert. Alternativ kann der Wert auch aus der Vorhersage genommen werden. Wie das geht, zeigt beispielhaft der Parameter `n`.
* `n`: So sieht es aus, wenn man einen Parameter der Vorhersage entnehmen will.
* `windDir`, `windSpeed`: Wenn diese Parameter vorhanden sind, wird der Wind in das Stationsmodell aufgenommen.
* `outTemp` (alternativ `TTT`), `dewpoint` (alternativ `Td`): Wenn diese Parameter vorhanden sind, werden Temperatur und Taupunkt in das Stationsmodel aufgenommen.
* `barometer` (alternativ `PPPP`): Wenn dem Parameter ein einzelner Wert wie etwa `$current.barometer` zugewiesen wird, dann wird nur der aktuelle Luftdruck in das Stationsmodell aufgenommen. Wenn dagegen eine Zeitspanne übergeben wird wie im Beispiel gezeigt, werden aktueller Luftdruck, Luftdrucktendenz und das Symbol der Luftdrucktendenz dargestellt.

Parameter von `station`:
* `format`: Die Anordnung der Wetterelement ist nicht einheitlich. Die Norm der WMO sagt etwas anderes als der DWD. Mögliche Werte sind momentan `WMO` und `DWD`.
* `width`: Durchmesser des Stationssymbols und abhängig davon die Größe aller anderen Elemente.
* `color`: Darstellung des ganzen Symbols in der angegebenen Farbe
