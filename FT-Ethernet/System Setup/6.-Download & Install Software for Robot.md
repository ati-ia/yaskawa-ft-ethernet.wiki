# Download & Install Software

## For Smart Pendant Users

If using a Smart Pendant, it is recommended to install the ATI Ethernet F/T Smart Pendant Extension `.yip`. The Extension makes it easy to use the functions of the MotoPlus Application. The `.yip` will include both the Extension and the MotoPlus application, but the user is not required to interact with the MotoPlus Application directly. Refer to the Extension section of this Wiki.

**NOTE**: Do not install the MotoPlus Application `.out` as a standalone application if installing the Extension `.yip`!

### 1. Enable MotoPlus on the Controller

Refer to the [Yaskawa Robot Setup](https://github.com/ati-ia/yaskawa-ft-ethernet/wiki/System-Setup/4.-Yaskawa-Robot-Setup) section of this wiki.

### 2. Download

From the [Code](https://github.com/ati-ia/yaskawa-ft-ethernet) page of this `yaskawa-ft-ethernet` GitHub repository, download the following files and save them to a USB:
  - ATI's Ethernet F/T YIP: `ATI_FTEthernet_x_x_x.yip`, where x indicates latest version.

### 3. Install the YIP

  1. Insert the USB with the YIP into the Smart Pendant
  2. Navigate to the Packages Screen
  3. Click Install and select the desired YIP
  4. Confirm the installation steps
  5. The robot will need to cycle power in order to install the MotoPlus Application Component. After cycling power, it will resume the rest of the YIP install.

### 4. Confirm YIP Component Installation

The YIP should install the following components:
1. ATI Ethernet F/T (NETFTS) Extension
   - Visible from the Packages > Extensions page
2. ATI NETFTS MotoPlus Application
   - Visible from the Controller page
3. Robot Jobs
    - The following robot jobs should be available under the tag "NETFTS":
      - `NETFTS_BIAS.JBI`
      - `NETFTS_FORCESEARCH.JBI`
      - `NETFTS_TT.JBI`
      - `NETFTS-DEMO-X&YSEARCH.JBI`
      - `NETFTS-DEMO-ZSEARCH.JBI`
4. Variable Configuration:
    - Variables 80 through 84 should now be labeled and reserved for ATI Ethernet F/T (NETFTS)

## For Standard Pendant (YRC Pendant) Users

Users without a Smart Pendant cannot use the YIP or Extension. The MotoPlus Application can be installed and used on its own.

### 1. Enable MotoPlus on the Controller

Refer to the [Yaskawa Robot Setup](https://github.com/ati-ia/yaskawa-ft-ethernet/wiki/System-Setup/4.-Yaskawa-Robot-Setup) section of this wiki.

### 2. Check for robot variables currently in use by other programs. 

The MotoPlus Application requires exclusive use of [several robot variables](https://github.com/ati-ia/yaskawa-ft-ethernet/wiki/3.-MP-Robot-Variable-Mapping). It is the user's responsibility to ensure that these are not being used by other programs. The MotoPlus application will overwrite them.

### 3. Download

From the [Code](https://github.com/ati-ia/yaskawa-ft-ethernet) page of this `yaskawa-ft-ethernet` GitHub repository, download the following files and save them to a USB:
  - ATI's NETFTS MotoPlus Application `.out` file
    - Available for YRC1000, YRC1000µ, and DX200.
    - Choose the corresponding `.out` file for the robot controller model being used.
  - Robot Jobs:
    - `NETFTS_BIAS.JBI`
    - `NETFTS_FORCESEARCH.JBI`
    - `NETFTS_TT.JBI`
    - `NETFTS-DEMO-X&YSEARCH.JBI`
    - `NETFTS-DEMO-ZSEARCH.JBI`

### 4. Install MotoPlus Application

Install the MotoPlus Application on the robot and power cycle the controller. 
  - Note: MotoPlus Applications must be Valid on the robot controller
  - See robot controller manual for _New Language Environment MotoPlus_, _Installation and Start-up Application Program_ section.
      - [YRC1000](https://www.motoman.com/getmedia/9C1DA41B-DC88-4BB7-A127-525C22D1F2E3/178940-1CD.pdf.aspx?ext=.pdf#page=34)
  - For convenience, a summary is provided here:
    - Copy the `.out` file (compiled for the correct controller model) to a USB drive known to work with the Yaskawa controller. Insert the USB into the YRC Pendant.
    - Press and hold _Main Menu_ on the Teach Pendant while powering on the robot to enter into _Maintenance Mode_.
    - Log in as _Management_ from the Security menu
	- Open the _MotoPlus Appl._ menu and select _Load User Application_
	- Navigate to the desired `.out` file on the USB. Select and load the file.
  - Power cycle the controller.

### 5. Install Jobs

Load the provided Jobs onto the robot.

### 6. Label Robot Variables

The MotoPlus Application uses several robot variables, but does not automatically name them. Label robot BVars 80 through 84 according to the [Robot Variable Mapping](https://github.com/ati-ia/yaskawa-ft-ethernet/wiki/3.-MP-Robot-Variable-Mapping#hardcoded-bvars-for-user-defined-variable-index-definition) of this NETFTS Application. Exact labels/names do not matter. This is for user reference only.


## (Optional) Related Software:

- [F/T Data Viewer](https://www.ati-ia.com/Products/ft/software/FT%20Data%20Viewer%20Installer.msi): PC software program for viewing F/T data when not used on the robot.
- [NET F/T Demo](https://www.ati-ia.com/Library/software/net_ft/ATINetFT.jar): Simple, Java-based software program for viewing F/T data, when not used on the robot. Compatible with Linux.