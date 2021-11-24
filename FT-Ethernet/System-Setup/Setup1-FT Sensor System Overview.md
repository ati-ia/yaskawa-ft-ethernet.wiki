# ATI F/T Sensor System Overview
## Compatible ATI F/T Sensor Systems
ATI offers many types of six-axis Force/Torque sensor systems. The following are compatible with the ATI Ethernet F/T Yaskawa software in this repository:

  | Sensor Body Type | System Interface Type | Electrical Accessories | Mechanical Accessories |
  |----|---|---|---|
  | Axia | Ethernet Axia <br>(Net Axia) | From ATI: Ethernet Axia Cables <br><br> User-Supplied: 24V power supply to connect Axia power leads to (can use robot I/O block) | Required: Interface plate(s) and fasteners for mounting to robot <br><br> Optional: Tool-side interface plate for replicating robot flange pattern on tool-side of sensor |
  | Nano, Mini, Gamma, Delta, or Omega | Ethernet F/T <br>(NET F/T) | From ATI: Net Box, Cable from sensor to Net Box, Power Supply, (optional) M12 to RJ45 adapter for Ethernet <br><br> User-Supplied: Ethernet cable from Net Box to robot (supplied by user) | Required: Interface plate(s) and fasteners for mounting to robot <br><br> Optional: Tool-side interface plate for replicating robot flange pattern on tool-side of sensor|

## ATI’s Yaskawa-Ready F/T Sensor Kits:
Sensor hardware kits are available for common sensor and robot model combinations. Other sensor models may also be used, but accesories like compatible cables and interface plates (if available) will need to be purchased individually.

### Available Kits:
| Kit Part Number | ATI Sensor Model | Yaskawa Robot Model |
| --- | --- | --- |
| 9105-COB-GP12-AXIA80-01 | Net Axia80-M20 | GP12 | 
| 9105-COB-GP8-AXIA80-01 | Net Axia80-M20 | GP8 |
| 9105-COB-HC10-AXIA80-01 | Net Axia80-M20 | HC10 |

### Kits Include:
  - **Sensor** with communication electronics compatible with Yaskawa robots, such as:
    - Axia sensor model with Ethernet Axia (Net Axia) interface type  
    - Non-Axia sensor model (Mini, Gamma, Delta, Omega, etc) with Ethernet F/T or (NET F/T) interface type and Net Box
  - **Mounting Interface plate(s)** and fasteners for mounting to the robot
  - **Tooling-side Interface plate(s)** and fasteners for adapting the sensor's tooling side to mimic the robot's flange pattern
    - This allows the user to mount tooling designed for the robot wrist directly to the sensor
  - **Cables** and any other ATI-supplied system electronics
 #### Example Kit
![](https://github.com/ati-ia/yaskawa-ft-ethernet/wiki/images/kitExample.png)

#### More Info
 For drawings and more information about exact contents of each kit part number, see www.ati-ia.com/yaskawaftsw, or [contact ATI](https://www.ati-ia.com/company/contacts.aspx).

# ATI Sensor Documentation
ATI Website: www.ati-ia.com

## Sensor Specs, Drawings, and Models
Each sensor model page has tabs for _Ranges and Resolutions_, _Specifications_, _Drawings_, and _3D CAD Models_
- [All sensor body models](https://www.ati-ia.com/products/ft/ft_ModelListing.aspx)
- [Axia80-M8](https://www.ati-ia.com/products/ft/ft_models.aspx?id=Axia80-M8)
- [Axia80-M20](https://www.ati-ia.com/products/ft/ft_models.aspx?id=Axia80-M20)
- [Axia80-M50](https://www.ati-ia.com/products/ft/ft_models.aspx?id=Axia80-M50)
## Manuals
- [Net Axia Manual](https://www.ati-ia.com/app_content/documents/9610-05-Ethernet%20Axia.pdf)
- [Net F/T (Net Box) Manual](https://www.ati-ia.com/app_content/documents/9620-05-NET%20FT.pdf)
- [Transducer Section Manual](https://www.ati-ia.com/app_content/documents/9620-05-Transducer%20Section.pdf)
  - For non-Axia sensor body models, such as those using a Net Box
## Frequently Asked Questions
General questions about F/T sensor operation and troubleshooting are addressed in ATI's F/T [FAQ](https://www.ati-ia.com/library/documents/FT_FAQ.pdf).

# Related ATI F/T Software:
Optional PC software is also available from ATI:
- [F/T Data Viewer](https://www.ati-ia.com/Products/ft/software/FT%20Data%20Viewer%20Installer.msi): PC software program for viewing F/T data when not used on the robot.
- [NET F/T Demo](https://www.ati-ia.com/Library/software/net_ft/ATINetFT.jar): Simple, Java-based software program for viewing F/T data, when not used on the robot. Compatible with Linux.
- [All ATI F/T Software](https://www.ati-ia.com/Library/download.aspx) (includes source code and code examples)