I've set up two Sonoff TH16 Smart Switches with temperature and humidity sensors for environmental monitoring in the lab.

# IP Addresses

- Tasmota-Interior (inside microscope box)
  - Hostname: iot-leb-1
  - IP address: 10.179.89.14
- Tasmota-Exterior (outside microscope box)
  - Hostname: iot-leb-2
  - IP address: 10.179.89.15

# Web UI

1. Enter `http://iot-leb-1` or `http://iot-leb-2` into a web browser. (You must be on the EPFL network or VPN to reach the servers.)
2. Enter `admin` for the username
3. Enter the password (Ask Kyle)

# Mosquitto Command Line Tool

You can use the [mosquitto](https://mosquitto.org/) command line tool for debugging MQTT operations. Again, ask Kyle for the username and password.

```console
# Subscribe to all events from devices in room BSP125
 mosquitto_sub -h lebpc39 -u "USERNAME" -P "PASSWORD" -t "bsp125/#"
```