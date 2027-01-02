# surfcast feed

Machine-generated surf forecasts, refreshed about every six hours by
[surfcast](https://github.com/harrykeen18/surfcast)'s scheduled job. Read by the
Light Phone "Surf" tool.

- `index.json`: every spot, to browse and pick from.
- `s/<id>.json`: one spot's next 10 days plus a 3-hourly series for 3 days.
- `feed.json`: the hand-tuned spots in one file (the original format).

Schemas are in `surfcast/feed.py`.

Waves: NOAA GFS-Wave (public domain). Wind and waves: contains modified ECMWF open data incl. AIFS and ensemble (CC-BY-4.0); DWD ICON-EU (CC-BY-4.0, Source: Deutscher Wetterdienst). Tides: TICON-4 (CC-BY-4.0). Buoys: Copernicus Marine, Marine Institute Ireland.
