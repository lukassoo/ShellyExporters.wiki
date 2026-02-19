## Shelly H&T Exporter

Exporter for the Shelly H&T (Gen 3)

### Docker

Read the [[setup info|Setup]] if you haven't already 

DockerHub: https://hub.docker.com/r/lukassoo/shelly-ht-exporter  

x86 64 bit:

    docker run --name ShellyHtExporter -d -p 10038:10038 -p 10039:10039 -v /etc/ShellyHtExporter:/Config lukassoo/shelly-ht-exporter:latest

ARMv8 64bit:

    docker run --name ShellyHtExporter -d -p 10038:10038 -p 10039:10039 -v /etc/ShellyHtExporter:/Config lukassoo/shelly-ht-exporter:armv8

ARMv7 32bit:

    docker run --name ShellyHtExporter -d -p 10038:10038 -p 10039:10039 -v /etc/ShellyHtExporter:/Config lukassoo/shelly-ht-exporter:armv7

## Device specific

The Shelly HT device works differently than many of the other Shelly devices and requires a different export approach.  
The device sleeps for most of the time to minimize power usage and to eliminate self-heating which would cause inaccurate temperature readings.

It only wakes up for very short periods of time when the temperature or humidity noticeably changes.  
Once awake, it sends specified requests containing the temperature and humidity data, and goes back to sleep.

This results in the device being disconnected in a low-power mode for most of its life, meaning we can not simply connect to it to scrape the data we need.  
Instead, the exporter has to wait for the device to send its data through a plain HTTP request.  
**Note: HTTPS is not recommended as it increases power usage signifficantly and can cut battery lifetime in half or more!**

### Details

Trying to understand the device I had to dig around to find the details.
So I am now keeping the important ones here:

- You can change the threshold for triggering a wakeup and sending an update. - For temperature: 0.5 - 5 °C, humidity: 1 - 20 %. I suggest keeping it at the lowest possible value for each to keep the exporter up to date.
- The device only sends updates at a **5 minute interval**, even if readings change faster - This is to prevent self-heating and invalidating the temperature readings.
- The device has a button beside the USB-C connector (under the cover) that does the following:  
    - Pressing it will either **toggle Setup mode** (ON>OFF>ON>OFF>ON)  
    - Holding it for 5 seconds (after you activate Setup mode) will **enable the access point (AP)**
    - Holding it for 10 seconds (after you activate Setup mode) will **factory reset the device**

- **Setup mode will only remain active for 3 minutes** - prevents battery death by accidentally leaving it in this mode. You have to be quick to change settings before it goes to sleep.
- Setup mode keeps the device active and connected for configuration.
- When the access point is available, you can access the device by connecting to it and going to http://192.168.33.1 (**not https**, some browsers may attempt that and be unable to connect)
- When activating Setup mode, the device **runs all configured actions**. - Useful for testing if requests are reaching the exporter without waiting. Just toggle Setup mode with the button after saving.
- **The device should run its actions at least once every 2 hours**, even if the readings didn't change. I assume this is to indicate the device is still active and didn't run out of power. Which is useful for monitoring.

## Configuration

As mentioned earlier, the exporter has to wait for the device to report data.  
That is done by configuring Actions on the device when a reading changes.

But first, the exporter needs to be ready to receive them.  
This exporter uses additional key-value settings as seen in the shellyHtExporter.yml file:

    additionalKeyValuePairs:
      allowAnyName: true
      deviceListenPort: 10039

- **allowAnyName** - Defaults to true and allows any device name to report data. This disables filtering by device name from targets.
- **deviceListenPort** - This is the port where the exporter listens for device requests. **Keep in mind to update the docker run command if you change it**.

By default you can export all of your Shelly HT devices from just one exporter.  
It will export each device metrics with their name label when it receives an update from it.

### Targets

If you choose to set **allowAnyName*** to **false**, you will have to setup targets the exporter will accept requests from.  
You can start the exporter after setting it to false and it will generate an example target like this:

    targets:
    - name: Your name for the device - like "living_room" - keep it formatted like that, lowercase with underscores
      onlyAcceptFromAddress: false
      address: Address (usually 192.168.X.X - the IP of your device), used if onlyAcceptFromAddress is true

A working example of a couple devices would look like this:

    targets:
    - name: living_room
      onlyAcceptFromAddress: true
      address: 192.168.1.80
    - name: kitchen
      onlyAcceptFromAddress: false
      address: ''


### Device setup

Once you access the web interface, there is a "Actions" tab where you can add actions and configure them to make HTTP requests when a sensor value changes.  
(Keep them plain HTTP, not HTTPS to double battery lifetime as mentioned above)

When adding an action, you eventaully reach the part where you provide a URL.  
Set it to something like this:

    http://<exporter ip address>:<deviceListenPort>/?name=<YourDeviceName>&temperature=$temperature

or 

    http://<exporter ip address>:<deviceListenPort>/?name=<YourDeviceName>&humidity=$humidity

Working example:

    http://192.168.1.30:10039/?name=living_room&temperature=$temperature
    http://192.168.1.30:10039/?name=living_room&humidity=$humidity

**NOTE: Depending on which sensor action you are configuring, $temperature or $humidity will be available.**  
So use the temperature URL for the temperature change action, and humidity for humidity change.  
The exporter expects needs the name and either humidity or temperature set in the URL per request.  

After all is configured, it is recommended to disable the access point, as its accessible without a password.  
In a ddition, if you don't need it, disable the Cloud connection and Bluetooth as well to save even more on battery life.

## Exporter behaviour

Once the exporter starts, it waits to receive requests with the data from devices.  
Once it does, it publishes/exports what it received from each device with the device name as a label for later filtering in queries in tools like Grafana.

Additionally, there is a "shelly_time_since_update_seconds" metric added for each device to indicate the  time since the last received an update.  
This metric can be used for adding an alert if the device hasn't sent and update for over 2 hours.  
As mentioned earlier, device actions should be called every 2 hours regardless of meter readings.  
Otherwise the device has stopped working, ran out of power, or is unable to connect to the network.