## Shelly Plus PM Mini Exporter

Exporter for the Shelly Plus PM Mini

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-plus-pm-mini-exporter

x86 64 bit:

    docker run --name ShellyPlusPmMiniExporter -d -p 10024:10024 -v /etc/shellyPlusPmMiniExporter:/Config lukassoo/shelly-plus-pm-mini-exporter:latest

ARMv8 64bit:

    docker run --name ShellyPlusPmMiniExporter -d -p 10024:10024 -v /etc/shellyPlusPmMiniExporter:/Config lukassoo/shelly-plus-pm-mini-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyPlusPmMiniExporter -d -p 10024:10024 -v /etc/shellyPlusPmMiniExporter:/Config lukassoo/shelly-plus-pm-mini-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignoreTotalPowerMetric
- ignorePowerMetric
- ignoreVoltageMetric
- ignoreCurrentMetric
- ignoreInputState
- ignoreInputPercent
- ignoreInputCountTotal
- ignoreInputFrequency


## Grafana Dashboard

I do not own this device and the exporter is tested/used by someone else.  
Someone might contribute a dashboard in the future.