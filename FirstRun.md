# First run

Running an exporter will generate a YAML config file with default values.

Settings usually include target device name, address/url, authentication and the ability to ignore any metric you don't need.

Common configs and their purpose are [here](Config.md)

Example default config for a Shelly Plug:

    targets:
    - name: Your Name for the device
      url: Address (usually 192.168.X.X - the IP of your device)
      username: Username (leave empty if not used but you should secure your device from unauthorized access in some way)
      password: Password (leave empty if not used)
      ignorePowerMetric: false
      ignoreTemperatureMetric: false
      ignoreRelayStateMetric: false

Example working config:

     targets:
     - name: ServerPlug
       url: 192.168.1.7
       username: SomeUser
       password: VerySecurePassword
       ignorePowerMetric: false
       ignoreTemperatureMetric: false
       ignoreRelayStateMetric: true

## Multi-target support

The exporters are setup to be able to export multiple targets/devices with a single instance.  
In theory it's not recommended to do so as each exporter is supposed to export a single device.  
In practice there might be situations where you don't need separate instances (That would require setting up different config directories and ports so they don't collide).

Example multi-target config:

     targets:
     - name: ServerPlug
       url: 192.168.1.7
       username: SomeUser
       password: VerySecurePassword
       ignorePowerMetric: false
       ignoreTemperatureMetric: false
       ignoreRelayStateMetric: true
     - name: ServerPlug2
       url: 192.168.1.8
       username: SomeUser
       password: VerySecurePassword2
       ignorePowerMetric: false
       ignoreTemperatureMetric: false
       ignoreRelayStateMetric: true