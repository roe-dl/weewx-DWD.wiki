## What is Open-Meteo?

[Open-Meteo](https://open-meteo.com) is an open-source weather API, that can be used for free in non-commercial domain. It provides forecast and historical data from various weather services including NOAA, DWD, Meteofrance, MSC-CSC etc. No API key is required to use the service.

## Using Open-Meteo API with WeeWX

weewx-DWD supports retrieving actual weather data from Open-Meteo by their API.

## Forecast

For WeeWX packet installation:

```shell
dwd-mosmix --weewx --openmeteo=LIST_OF_WEATHER_MODELS --html --daily --hourly LATITUDE,LONGITUDE
```

For WeeWX pip installation:

```shell
dwd-mosmix --config=/path/to/your/weewx.conf --openmeteo=LIST_OF_WEATHER_MODELS --html --daily --hourly LATITUDE,LONGITUDE
```

To create the Belchertown forecast file, use the option `--belchertown` instead of or additional to the options `--html --daily --hourly` above.

Use `dwd-mosmix --help` for a complete list of options.

To download the forecast automatically put the call to dwd-mosmix into /etc/crontab.
