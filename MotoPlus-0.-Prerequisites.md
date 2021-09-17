**1. System Components**

**From ATI**\
Sensor & Sensor System Interface: 
- Axia model with Ethernet Axia (NET Axia) interface type \
or 
- Any NET F/T interface-type sensor (Nano/Mini/Gamma/Delta/Theta/Omega models) using a Net Box

This Software:
- YIP (Yaskawa Installation Package), or MotoPlus *.out file, containing the ATI Ethernet F/T Sensor MotoPlus Driver

Reference Materials:
- Ethernet Axia Manual: https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf 
- NET F/T (Net Box) Manual: https://www.ati-ia.com/app_content/documents/9620-05-NET%20FT.pdf

Related Software:
- Yaskawa Smart Pendant Extension for 
- F/T Data Viewer: https://www.ati-ia.com/Products/ft/software/FT%20Data%20Viewer%20Installer.msi
   - PC software program for viewing F/T data, when not used on the robot
- NET F/T Demo: https://www.ati-ia.com/Library/software/net_ft/ATINetFT.jar 
   - Simple, Java-based software program for viewing F/T data, when not used on the robot. Compatible with Linux.

**From Yaskawa**

_Contact your Yaskawa sales or applications representative to ensure you have the correct components for your robot and controller._

Hardware
- Controller must be compatible with Yaskawa MotoPlus Extensions
- Controller must have an Ethernet adapter (Ethernet port)
- Known compatible controllers:
  - YRC1000
  - YRC1000 micro (YRC1000µ)
- If using the Smart Pendant Extension and YIP, must have a Smart Pendant. The MotoPlus application can be used by itself, without a Smart Pendant.

Software
- min version #???

**2. Network Setup**

This guide assumes that the user has already set the IP address of their sensor to be on the same local network as the robot, and that no other devices on the network share an identical IP address with the sensor or robot. See NET F/T or Ethernet Axia manual for how to set the sensor IP address. See Yaskawa Smart Pendant manual or YRC ???? manual for how to set the robot IP address.

The user must enter the sensors's known IP address into the software, and it must already be on the same local network as the robot. This can be checked by connecting a computer that is also on same network. If the computer can ping and bring up the web browsers of both the sensor and the robot controller, then the sensor and robot should be able to communicate.

<details><summary>Examples of valid IP address configurations (click here):</summary>

| Sensor/Net Box | Robot |
| ------ | ------ |
| 192.168.1.1 | 192.168.1.31 |
| 172.168.1.1 | 172.168.1.31 |
| 10.1.5.20 | 10.1.5.4 |
| 192.168.1._x_, where _x_ and _y_ are unique numbers between 0 and 255 | 192.168.1._y_, where _x_ and _y_ are unique numbers between 0 and 255 |
| _a.b.c.x_ | _a.b.c.y_, where the numbers in _a.b.c_ match between sensor and robot, but _x_ and _y_ are unique |

</details>