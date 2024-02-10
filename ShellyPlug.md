## Shelly Plug Exporter

Exporter for the Shelly Plug / Shelly Plug S

_Not to be confused with the [Shelly **Plus** Plug S](ShellyPlusPlug.md)_

### Docker

Read the [setup info](Setup.md) if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-plug-exporter

x86 64 bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:latest

ARMv8 64bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyPlugExporter -d -p 9918:9918 -v /etc/shellyPlugExporter:/Config lukassoo/shelly-plug-exporter:armv7

## Config

[Common Config info](Config.md)

Exporter specific ignores:

- ignorePowerMetric
- ignoreTemperatureMetric
- ignoreRelayStateMetric

(Note: The Temperature is only available in the Shelly Plug **S**)

I left out the total power since it resets every time the device restarts so there is not much use of it.  
You are far better off using the current power metric and just calculating the total power used.  
If someone actually has a good use case for the total power - let me know, I will add it.

## Grafana Dashboard

Example Grafana dashboard using Prometheus as a data source:
![image](images/shellyPlugDashboard.png)

Dashboard link: https://grafana.com/grafana/dashboards/19506-power-usage/