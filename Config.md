## Config

Configuration files contain settings that allow you to customize how the exporter will work.

### Target device

All exporters contain settings for the device they should export from.

Two fields setup the name and address of the target device:
- name - The name of the device (will be in the exported metrics)
- url - The URL address or IP of the device

Examples:

	name: ServerPlug
	url: 192.168.1.7

---

	name: ServerPlug
	url: http://test.mydomain.com

(I have not tested it with a https endpoint but it probably should just work - let me know if it doesn't)

### Authentication / Security

All exporters also include authentication settings:
- username
- password

Make a secure username + password combo for your device to ensure only you and your exporters have access.

       username: SomeUser
       password: VerySecurePassword

You can leave these empty if you are not using authentication but it is highly recommended that you do.

If you leave a shelly device without authentication - anyone on the WiFi/LAN network can just type its address in a browser and do whatever they want with it - including setting their own password and locking you out until you factory reset the device.

There are ways to scan for devices on the network so it's not even a guessing game to get the address.

If you know what you are doing and know how to prevent unauthorized access to the device without needing to setup passwords then you can also leave them empty.


### Ignores

Each exporter exports different metrics - some have more, some have less.

All exporters allow you to ignore specific metrics if you don't need them.  
For example you may not need to know about the state of a unused relay in a power meter.

Ignores a exporter specific and information about them will be in specific exporter sections.

An example from the Shelly Plug:

       ignorePowerMetric: false
       ignoreTemperatureMetric: false
       ignoreRelayStateMetric: true

This config ignores the relay state, leaving only the power and temperature metrics.