## Shelly Pro EM Exporter

Exporter for the Shelly Pro EM

_Not to be confused with the [[Shelly EM|ShellyEm]]_

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-pro-em-exporter  

x86 64 bit:

    docker run --name ShellyProEmExporter -d -p 10036:10036 -v /etc/shellyProEmExporter:/Config lukassoo/shelly-pro-em-exporter:latest

ARMv8 64bit:

    docker run --name ShellyProEmExporter -d -p 10036:10036 -v /etc/shellyProEmExporter:/Config lukassoo/shelly-pro-em-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyProEmExporter -d -p 10036:10036 -v /etc/shellyProEmExporter:/Config lukassoo/shelly-pro-em-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignoreVoltage
- ignoreCurrent
- ignoreActivePower
- ignoreApparentPower
- ignorePowerFactor

Note: There are 2 meters on this device and each of them will have these settings so you can configure them individually.

Additionally, there are total power stats that can be ignored:

- ignoreTotalActiveEnergyPhase1
- ignoreTotalActiveEnergyPhase2
- ignoreTotalActiveReturnedEnergyPhase1
- ignoreTotalActiveReturnedEnergyPhase2

## Grafana Dashboard

Example Grafana dashboard using Prometheus as a data source:
![image](images/shellyPro3EmDashboard.png)

Dashboard link: https://grafana.com/grafana/dashboards/20444-shelly-pro-3-em/