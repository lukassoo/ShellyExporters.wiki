## Shelly Plug Exporter

Exporter for the Shelly Plug / Shelly Plug S

_Not to be confused with the [[Shelly Plus Plug S|ShellyPlusPlug]]_

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-plug-exporter

x86 64 bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:latest

ARMv8 64bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignorePowerMetric
- ignoreTemperatureMetric
- ignoreRelayStateMetric
- ignoreTotalEnergyMetric:

(Note: The Temperature is only available in the Shelly Plug **S**)

## Grafana Dashboard

Example Grafana dashboard using Prometheus as a data source:
![image](images/shellyPlugDashboard.png)