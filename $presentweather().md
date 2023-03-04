Die Searchlist-Erweiterung `$presentweather()` liefert Wettersymbole aus verschiedenen Symbolsätzen nach dem Wetterzustand "ww" bzw. "w<sub>a</sub>w<sub>a</sub>" und der Wolkenbedeckung "N". Symbole, die als Bilddateien (.png) vorliegen, müssen auf der Website abgelegt und mittels `<img>` eingebunden werden. Die Symbole von Erik Flowers sind ein Zeichensatz (Font), der im `<head>` der HTML-Seite mittels `<link>` eingebunden werden muß. Die WMO-Symbole sind Vektorgraphiken (SVG), die von `$presentweather()` direkt eingebunden werden. Ein Beispiel ist unten angegeben.

## Symbolübersicht 

### Bewölkungssymbole

![image](https://user-images.githubusercontent.com/73126506/222884767-5cf02132-bd46-4ee5-89e2-efe80fc23ea0.png)

### Symbole für den Wetterzustand

Die Liste ist für eine direkte Darstellung an dieser Stelle zu lang. Eine Übersicht bietet die Wiki-Seite
[Wettersymbole (Icons)](https://github.com/roe-dl/weewx-DWD/wiki/Wettersymbole-(Icons)) und die Übersichtsseite
[Wetterzustand](https://www.woellsdorf-wetter.de/info/presentweather.html).


## Beispiel

Als Beispiel dient hier ein Template, das eine Tabelle der ganzen Symbole erzeugt, die mit `$presentweather()` dargestellt werden können. Das ist natürlich nicht der eigentliche Verwendungszweck, bietet aber die Gelegenheit, alle Möglichkeiten zu zeigen.

```
<!DOCTYPE html>
#set $font_url = '//fonts.googleapis.com/css?family=Roboto%3A300%2C400%2C700&#038;ver=1.0'
#set $wi_url = '//cdnjs.cloudflare.com/ajax/libs/weather-icons/2.0.9/css/weather-icons.min.css?ver=4.7.4'
#set $bootstrap_url = '//stackpath.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css'
#set global $belchertown_icon_url = "https://www.woellsdorf-wetter.de/images"
#set global $dwd_icon_url = "https://www.woellsdorf-wetter.de/dwd/wettericons"
#set global $aeris_icon_url = "https://cdn.aerisapi.com/wxicons/v2"
#set custom_css_exists = True
<html lang="$lang">
  <head>
        <link rel='stylesheet' href='$font_url' type='text/css' media='all' />
        <link rel='stylesheet' href='$wi_url' type='text/css' media='all' />
        <link rel='stylesheet' href='$bootstrap_url' type='text/css' media='all' />
        <style>
          html { 
          }
          body {
            font-family: Roboto, sans-serif;
            font-size: 18px;
            font-weight: 300;
            line-height: 1.625;
            margin: 0;
          }
          table {
            border-collapse: collapse;
            border-spacing: 0;
            #line-height: 2;
            width: 100%;
          }
          tbody {
          }
          th {
            /* top right bottom left */
            padding: 0.25em 0.5em 0.25em 0.5em;
          }
          td {
            /* top right bottom left */
            padding: 0.25em 0.5em 0.25em 0.5em;
          }
          .wi-size {
            font-size: 35px;
            line-height: 1;
          }
        </style>
  </head>
  <body>
    <h1>Wettersymbole für \$presentweather()</h2>
    <h2>Wetterzustand</h2>
    <table class="table-striped" cellpadding="5px">
      <tr>
        <th>ww</th>
        <th>Belchertown</th>
        <th>DWD</th>
        <th>Aeris</th>
        <th>E. Flowers</th>
        <th>WMO</th>
        <th>ww</th>
        <th>Beschreibung</th>
      </tr>
      #for $ww in range(0,100)
        <tr>
          <td>$('%02d' % $ww)</td>
          <td>
            #if $ww>3 and $ww not in (5,6,7,8,14,15,16,20,21,22,23,24,25,26,27,28,29)
            #set $fn=$presentweather($ww).belchertown_icon
            <img src="$belchertown_icon_url/$fn" width="50px" title="$fn" />
            #else if $ww==0
            #set $fn=$presentweather($ww,n=0,night=False).belchertown_icon
            <img src="$belchertown_icon_url/$fn" width="50px" title="$fn" />
            #set $fn=$presentweather($ww,n=0,night=True).belchertown_icon
            <img src="$belchertown_icon_url/$fn" width="50px" title="$fn" />
            #else
            <span title="Bei diesem Code ist das passende
Bewölkungssymbol nach dem 
Parameter n darzustellen.">Bewölkung</span>
            #end if
          </td>
          <td>
            #if $ww>3
            #set $fn=$presentweather($ww).dwd_icon
            <img src="$dwd_icon_url/$fn" width="40px" title="$fn" />
            #else if $ww==0
            #set $fn=$presentweather($ww,n=0).dwd_icon
            <img src="$dwd_icon_url/$fn" width="40px" title="$fn" />
            #else
            <span title="Bei diesem Code ist das passende
Bewölkungssymbol nach dem 
Parameter n darzustellen.">Bewölkung</span>
            #end if
          </td>
          <td>
            #if $ww>3
            #set $fn=$presentweather($ww).aeris_icon
            <img src="$aeris_icon_url/$fn" width="40" title="$fn" />
            #else if $ww==0
            #set $fn=$presentweather($ww,n=0,night=False).aeris_icon
            <img src="$aeris_icon_url/$fn" width="40" title="$fn" />
            #set $fn=$presentweather($ww,n=0,night=True).aeris_icon
            <img src="$aeris_icon_url/$fn" width="40" title="$fn" />
            #else
            <span title="Bei diesem Code ist das passende
Bewölkungssymbol nach dem 
Parameter n darzustellen.">Bewölkung</span>
            #end if
          </td>
          <td>
            #if $ww>3
            <span class="wi-size">$presentweather($ww).wi_icon</span>
            #else if $ww==0
            <span class="wi-size">$presentweather($ww,n=0,night=False).wi_icon
            $presentweather($ww,n=0,night=True).wi_icon</span>
            #end if
          </td>
          <td>$presentweather($ww).wmo_symbol(width=40)</td>
          <td>$('%02d' % $ww)</td>
          <td>$presentweather($ww).text</td>
        </tr>
      #end for
    </table>
    <h2>Bewölkung</h2>
    <table class="table-striped" cellpadding="5px">
      <tr>
        <th>N</th>
        <th>Belchertown</th>
        <th>DWD</th>
        <th>Aeris</th>
        <th>E. Flowers</th>
        <th>WMO</th>
        <th>Okta</th>
        <th>Beschreibung</th>
      </tr>
      #for $n in (0,12.5,25,37.5,50,62.5,75,87.5,100,112.5,125):
        <tr>
          <td>$presentweather(n=$n).n</td>
          <td>
            #set $fn=$presentweather(n=$n,night=False).belchertown_icon
            <img src="$belchertown_icon_url/$fn" width="50px" title="$fn" />
            #set $fn=$presentweather(n=$n,night=True).belchertown_icon
            <img src="$belchertown_icon_url/$fn" width="50px" title="$fn" />
          </td>
          <td>
            #set $fn=$presentweather(n=$n).dwd_icon
            <img src="$dwd_icon_url/$fn" width="40px" title="$fn" />
          </td>
          <td>
            #set $fn=$presentweather(n=$n,night=False).aeris_icon
            <img src="$aeris_icon_url/$fn" width="40" title="$fn" />
            #set $fn=$presentweather(n=$n,night=True).aeris_icon
            <img src="$aeris_icon_url/$fn" width="40" title="$fn" />
          </td>
          <td>
            <span class="wi-size">$presentweather(n=$n,night=False).wi_icon</span>
            <span class="wi-size">$presentweather(n=$n,night=True).wi_icon</span>
          </td>
          <td>$presentweather(n=$n).wmo_symbol(width=30)</td>
          <td>$presentweather(n=$n).okta</td>
          <td>$presentweather(n=$n).text</td>
        </tr>
      #end for
    </table>
  </body>
</html>
```

Das Ergebnis ist [hier](https://www.woellsdorf-wetter.de/info/symbols.html) zu sehen.

