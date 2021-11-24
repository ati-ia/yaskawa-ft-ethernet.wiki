# ATI Ethernet F/T Sensor Setup
Refer to the [F/T Sensor System Overview] section of this Wiki for informatin on the ATI sensor system components and relevant documentation and software.

## Ethernet Settings
### Initial Ethernet Communication with PC
1. Establish communication with the sensor using a computer.
   - For Axias, refer to the [Connecting Through Ethernet](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=39) section of the Ethernet Axia manual. 
   - For Net Boxes, refer to either [NET F/T Quickstart Guide](https://www.ati-ia.com/app_content/documents/9610-05-1022%20Quick%20Start.pdf) or the [NET F/T Manual](https://www.ati-ia.com/app_content/documents/9620-05-NET%20FT.pdf).
   - Note: The ATI sensor manuals refer to a software program, "ATI NET FT Demo". An alternative program, "F/T Data Viewer", can also be used.
2. The sensor's default IP address is 192.168.1.1, but it can be changed by the user. To change the sensor's IP address:
     1. Access the sensor's [Communications Page](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=52) with a PC.
     2. Set the _IP Address Mode_ to Static
     3. Change the IP Address as desired. 
     4. You can leave the IP Subnet Mask as 255.255.255.0 and the IP Deault Gateway as the default.
     5. Click Apply and power cycle the sensor.
     6. If you changed the IP address to a different local network, you will need to change the IP address of your PC in order to reestablish communication.

### Network Setup for Use with Robot

1.  Check the IP address of the Robot.
    - [Smart Pendant](https://www.motoman.com/getmedia/B0793234-D85A-478B-B17C-6456372EA2DB/184775-1cd.pdf.aspx?ext=.pdf#page=336)
    - [YRC Pendant](https://www.motoman.com/getmedia/c33e5eac-0118-452e-833c-3efbf7b73a4d/181257-1CD.pdf.aspx?ext=.pdf#page=493)
2.  If needed, change the IP address of either the sensor or the robot. The following conditions must be met:
    1. The sensor and robot must be connected to the same network, with Ethernet cables and optionally, Ethernet switch(es).
    2. The sensor and robot IP address must be on the same local network.
    2. No other devices on the network share an identical IP address with the sensor or robot.
    - <details><summary>[Click here] Examples of valid IP address configurations:</summary>

      | Sensor/Net Box | Robot |
      | ------ | ------ |
      | 192.168.1.1 | 192.168.1.31 |
      | 172.168.1.1 | 172.168.1.31 |
      | 10.1.5.20 | 10.1.5.4 |
      | 192.168.1._x_, where _x_ and _y_ are unique numbers between 0 and 255 | 192.168.1._y_, where _x_ and _y_ are unique numbers between 0 and 255 |
      | _a.b.c.x_ | _a.b.c.y_, where the numbers in _a.b.c_ match between sensor and robot, but _x_ and _y_ are unique |
      </details>
3. Test the network setup.
    1. Connect the sensor, robot, and computer all to the same Ethernet switch and configure their IP addresses to be on the same local network. 
    2. Open the web browser of the sensor (type the sensor's IP address into the computer's browser), or ping the sensor. 
    3. Open the web browser of the robot controller (type the robot's IP address into the computer's browser), or ping the robot controller. 
    4. If the computer can ping and bring up the web browsers of both the sensor and the robot controller, then the sensor and robot should be able to communicate.
4. **NOTE: The user must be prepared to enter the sensors's known IP address into the Smart Pendant Extension or MotoPlus Application, and it must already be on the same local network as the robot!**

## Other Sensor Settings
### Speed Settings
  1. (Axias only) From the [ADC Settings](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=47) web page, adjust the sensor's **ADC rate** if needed. 
     - This is the sensor's internal sampling rate. A high ADC rate (7912 Hz or 8 kHz) is preferred for this application.
  2. From the [Communications](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=52) web page, adjust the sensor's **RDT rate** if needed. 
     - This is how fast it streams data to the robot. A high RDT rate is preferred for this application. The RDT rate cannot be higher than the ADC rate.
### Filter Settings
  1. (Optional) From the [ADC Settings](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=47) web page, adjust the sensor's filter. 
     - Filters may be required in applications with a large amount of mechanical or electrical noise. Filtering will cause a delay (increase latency) in the data. Many applications do not require a filter.
## Accuracy Check
If desired, once communication is established, complete an [Accuracy Check](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf#page=24).