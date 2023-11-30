# <img src="https://raw.githubusercontent.com/kastaniotis/Sups/master/Sups/ups.png" style="width:36px;" valign="middle">sups

sups (for simple ups) is a small application that allows you to do quick queries on usb connected UPS devices with 0 (or minimal) configuration.

![image](https://github.com/kastaniotis/Sups/assets/1822122/d1fa5cc5-8d71-4c1c-851a-eb9369be1087)

It is not meant as a complete replacement for APCUPSD or NUT (or the vendor provided software) 

sups focuses on being flexible and easy to use for simple or complex everyday UPS scenarios. 

APCUPSD or NUT work like a charm for low level things like battery calibration of specific UPS devices, but are difficult to work with when you need to define complex everyday scenarios, like reading multiple UPSs and shutting down multiple remote devices on separate predefined battery levels in case of a power outage.

sups focuses and excels exactly on those scenarios. It is designed to be simple and flexible enough to allow you to define complex use cases by just calling the app multiple times with different arguments. 

For example, if you want to check 4 different UPSs every minute and control 4 remote machines at 4 different battery levels, you can add something like that on your crontab.

```bash
* * * * * sups --port /dev/usb/hiddev0 --remote-monitoring device1.domain.com --threshold 90
* * * * * sups --port /dev/usb/hiddev1 --remote-monitoring device2.domain2.com --threshold 50
* * * * * sups --port /dev/usb/hiddev2 --remote-monitoring 192.168.2.142 --threshold 60
* * * * * sups --port /dev/usb/hiddev3 --local-monitoring --threshold 30
```



