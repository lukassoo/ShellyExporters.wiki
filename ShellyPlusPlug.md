## Shelly Plus Plug Exporter

Exporter for the Shelly Plus Plug S

_Not to be confused with the [[Shelly Plug S|ShellyPlug]]_

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-plus-plug-exporter

x86 64 bit:

    docker run --name ShellyPlusPlugExporter -d -p 10009:10009 -v /etc/shellyPlusPlugExporter:/Config lukassoo/shelly-plus-plug-exporter:latest

ARMv8 64bit:

    docker run --name ShellyPlusPlugExporter -d -p 10009:10009 -v /etc/shellyPlusPlugExporter:/Config lukassoo/shelly-plus-plug-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyPlusPlugExporter -d -p 10009:10009 -v /etc/shellyPlusPlugExporter:/Config lukassoo/shelly-plus-plug-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignorePowerMetric
- ignoreVoltageMetric
- ignoreCurrentMetric
- ignoreTemperatureMetric
- ignoreRelayStateMetric

Note: The total power metrics are not here yet as I was previously using the non-Plus Plug and it was always resetting the totals when the plug lost power.  
This doesn't seem to be the case with the Gen 2 / Plus version anymore so I will be adding these metrics.

## Grafana Dashboard

Example Grafana dashboard using Prometheus as a data source:
![image](images/shellyPlusPlugDashboard.png)

Dashboard link: https://grafana.com/grafana/dashboards/20443-shelly-plus-plug/