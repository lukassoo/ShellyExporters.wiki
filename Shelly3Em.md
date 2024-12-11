## Shelly 3EM Exporter

Exporter for the Shelly 3 EM

_Not to be confused with the [[Shelly Pro 3 EM|ShellyPro3Em]]_

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-3em-exporter  

x86 64 bit:

    docker run --name Shelly3EmExporter -d -p 9946:9946 -v /etc/shelly3EmExporter:/Config lukassoo/shelly-3em-exporter:latest

ARMv8 64bit:

    docker run --name Shelly3EmExporter -d -p 9946:9946 -v /etc/shelly3EmExporter:/Config lukassoo/shelly-3em-exporter:armv8

ARMv7 32bit:

    docker run --name Shelly3EmExporter -d -p 9946:9946 -v /etc/shelly3EmExporter:/Config lukassoo/shelly-3em-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignorePower
- ignoreVoltage
- ignoreCurrent
- ignorePowerFactor
- ignoreTotal
- ignoreTotalReturned

Note: There are 3 meters on this device and each of them will have these settings so you can configure them individually.

## Grafana Dashboard

Example Grafana dashboard using Prometheus as a data source:
![image](images/shelly3EmDashboard.png)

Dashboard link: https://grafana.com/grafana/dashboards/19500-solar-power/