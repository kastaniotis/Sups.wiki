# <img src="https://raw.githubusercontent.com/kastaniotis/Sups/master/Sups/ups.png" style="width:36px;" valign="middle">sups

sups (for simple ups) is a simple application to do quick queries on usb connected UPS devices that support the HID protocols.

It is not meant as a complete replacement for APCUPSD or NUT. 

It is meant as an easy to maintain and use alternative that provides the most common functionality required by a UPS. This includes

- Query for basic battery and AC power presence information
``` json
{
    "Port": "/dev/usb/hiddev0", 
    "Charge": 100,
    "ACPresent": true,
    "Time": 40,
    "ChargerStatus": "Charged",
    "ShutdownThreshold": 50,
    "Monitoring": false
}
```
- Allow shutting down local or remote machines based on battery charge levels.