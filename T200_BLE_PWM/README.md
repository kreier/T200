# Analog robot control with BLE

This program creates a receiver for the GoBLE remote app from [DFRobot](https://en.wikipedia.org/wiki/Zhiwei_Robotics_Corp) in the iOS App Store. With the documentation provided and some reverse engineering the original receiver from DFRobot could be replicated and used for our AISVN robot project.

[GoBLE in the iOS App Store](https://apps.apple.com/us/app/goble-bluetooth-4-0-controller/id950937437)

With [`T200_BLE_PWM.ino`](T200_BLE_PWM.ino) on the ESP32 you have access to an analog joystick and 6 additional buttons that can be used for any purpose. The joystick values (`0`–`255`) are mixed for differential steering and output as 8-bit, 22 kHz hardware PWM on `GPIO 16`–`19` (compatible with both `arduino-esp32` 2.x and 3.x). The interface looks like this:

<img src="GoBLE.jpg" width=21%> <img src="GoBLE2.png" width=38%> <img src="GoBLE3.png" width=38%>

## History

`2019/04/08`

Remote control with iOS and BLE finally works! BLE server is configured, the services declared, server can be started and advertised - and can be connected to!
