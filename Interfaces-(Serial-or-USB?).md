The Thymio II robot is currently connected to the host PC using a USB cable. A newer version of the Thymio II will allow wireless communications, but for now have to use USB.

The USB interface looks actually more like a serial interface and [Chrome apps](https://developer.chrome.com/apps/about_apps) can use APIs for [USB devices](https://developer.chrome.com/apps/app_usb) and for [Serial devices](https://developer.chrome.com/apps/app_serial). So the question is "which one too choose?"

The serial API seems a more natural choice, but the main drawback is that the serial interfaces are identified by rather cryptic names. On a mac for example, the Thymio II can be connected to a serial port identified by "/dev/cu.usbmodem1411". This is not really intuitive and this also changes if I connect the robot on another USB port or if I use a USB hub in between.

The USB API is more complex to use, but would allow to identify the port by an appropriated name (such as "Thymio II"). The Operating system uses a driver to make the "hard part" on the USB side and offers a simple serial interface, so it seems weird to do the same in our application. Additionally, having 2 systems (the OS driver and the app) talking to the same USB device does [not seem to be such a great idea](https://developer.chrome.com/apps/app_usb#caveats):

> **Caveats**
>
> Not all devices can be accessed through the USB API. In general, devices are not accessible because either the
> Operating System's kernel or a native driver holds them off from user space code

The best would be to use the serial API and have access to information provided by the USB API. This is actually what ASEBA Studio does and to do the trick, ASEBA Studio relies on the [dasel](https://github.com/aseba-community/dashel) library where OS specific operations are done:

* https://github.com/aseba-community/dashel/blob/master/dashel/dashel-posix.cpp#L133
* https://github.com/aseba-community/dashel/blob/master/dashel/dashel-posix.cpp#L196
* https://github.com/aseba-community/dashel/blob/master/dashel/dashel-posix.cpp#L258
* https://github.com/aseba-community/dashel/blob/master/dashel/dashel-win32.cpp

Dashel is not available for Chrome App and if it would be possible to re-implement it for Chrome App, it would be too much work. But if we study the Serial API closer, we notice that the [getDevices](https://developer.chrome.com/apps/serial#method-getDevices) function returns the path (as expected) and also "vendorId", "productId" and "displayName". Those are the fields typically available for USB devices. So this sounds great and we have our solution... but currently, with the version 44.0.2403.130 on my mac, those fields are always empty. But the API is ready and I hope that a future release of Chrome will provide information here.

**Based on this analysis, I will use the Serial API to connect to the Thymio.**