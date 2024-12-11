## Shelly EM Exporter

Exporter for the Shelly EM

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-em-exporter  

x86 64 bit:

    docker run --name ShellyEmExporter -d -p 9946:9946 -v /etc/shellyEmExporter:/Config lukassoo/shelly-em-exporter:latest

ARMv8 64bit:

    docker run --name ShellyEmExporter -d -p 9946:9946 -v /etc/shellyEmExporter:/Config lukassoo/shelly-em-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyEmExporter -d -p 9946:9946 -v /etc/shellyEmExporter:/Config lukassoo/shelly-em-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific config:

- ignorePower
- ignoreVoltage
- ignoreReactive
- ignorePowerFactor
- ignoreTotal
- ignoreTotalReturned
- computeCurrent - true by default, calculates the current from power and voltage since the device doesn't provide a current metric.

Note: There are 2 meters on this device and each of them will have these settings so you can configure them individually.

## Grafana Dashboard

I do not own this device and the exporter is tested/used by someone else.  
Someone might contribute a dashboard in the future.