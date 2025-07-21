## Shelly Pro 4PM Exporter

Exporter for the Shelly Pro 4PM

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-pro-4pm-exporter  

x86 64 bit:

    docker run --name ShellyPro4PmExporter -d -p 10037:10037 -v /etc/ShellyPro4PmExporter:/Config lukassoo/shelly-pro-4pm-exporter:latest

ARMv8 64bit:

    docker run --name ShellyPro4PmExporter -d -p 10037:10037 -v /etc/ShellyPro4PmExporter:/Config lukassoo/shelly-pro-4pm-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyPro4PmExporter -d -p 10037:10037 -v /etc/ShellyPro4PmExporter:/Config lukassoo/shelly-pro-4pm-exporter:armv7

## Config

[[Common Config info|Config]]

Exporter specific ignores:

- ignoreVoltage
- ignoreCurrent
- ignoreActivePower
- ignorePowerFactor
- ignoreFrequency
- ignoreTotalActiveEnergy
- ignoreTotalReturnedActiveEnergy
- ignoreTemperature
- ignoreOutput

Note: There are 4 channels on this device and each of them will use these settings.  
If you need support for ignoring individual metrics per-channel - open an issue.

## Grafana Dashboard

I do not own this device and the exporter is tested/used by someone else.  
Someone might contribute a dashboard in the future.