# NXP Application Code Hub
[<img src="https://mcuxpresso.nxp.com/static/icon/nxp-logo-color.svg" width="100"/>](https://www.nxp.com)

## FRDM-RW610FML sensors over Wi-Fi HTTP server

This demo uses the light and temperature sensor on the FRDM-RW610FML board and sends the data from the sensors over Wi-Fi to be displayed on HTTP server available when connecting to the access point created by the board.


#### Boards: FRDM-RW610FML
#### Categories: Sensor, User Interface, Wireless Connectivity, RTOS
#### Peripherals: SENSOR, Wi-Fi
#### Toolchains: VS Code

## Table of Contents
1. [Software](#step1)
2. [Hardware](#step2)
3. [Setup](#step3)
4. [Results](#step4)
5. [Support](#step5)
6. [Release Notes](#step6)

## 1. Software<a name="step1"></a>

* MCUXpresso for VS Code
* GCC Toolchain and development environment updated
* FRDM-RW610FML SDK (SDK26.12 or above)
* FRDM-RW610FML Sensors over Wi-Fi with http server demo project

The needed tools to build and debug the project can be installed or updated using the MCUXpresso Installer available from the Quickstart panel on the MCUXpresso for VS Code plugin.

<p align="center">
<img style="center" src="images/MCUX_Installer.png" width="400"/>
</p>

## 2. Hardware<a name="step2"></a>

### FRDM-RW610FML Board
[<img src="images/FRDM-RW610FML Board-Top-HR.png" width="400"/>](https://mcuxpresso.nxp.com/mcuxsdk/latest/boards/Wireless/frdmrw610fml/index.html)

## 3. Setup<a name="step3"></a>

This demo requires you to connect your computer or smartphone to the Wi-Fi access point created by the FRDM board. The default setting for this connection are the following:

    SSID: RW610_Sensors
    Password: 123456789

You can always change these in the source code in the wifi_httpsrv.c file:
```C
#ifndef AP_SSID
#define AP_SSID "RW610_Sensors"
#endif

#ifndef AP_PASSWORD
#define AP_PASSWORD "123456789"
#endif
```

1. Connect your FRDM-RW610FML board to your computer with the MCU link USB-C connector.
2. Build and flash the project to your board.
3. Run the example and open a serial terminal
4. Connect a device to the RW610 AP with the given SSID and Password, open an internet browser and type the IP given on the serial terminal.

#### Use the following settings for the serial terminal:

    * Port: COM Port of your device
    * Baudrate: 115200
    * Data: 8 bit
    * Parity: none
    * Stop bits: 1 bit
    * Flow control: none

## 4. Results<a name="step4"></a>

When the application is running you will see the following on the serial terminal:
<p>
<img src="images/terminal.png" width="400"/>
</p>
Double-click on the IP or type it into the search bar of your web browser on the device you connected to the access point and you will see the following webpage:

<p align="center">
<img style="center" src="images/srv1.png" width="500"/>
</p>

The top part of the webpage shows the information from the two sensors on the FRDM board. The sensors are located on the top part of the board:

<p align="center">
<img style="center" src="images/Sensors.png" width="500"/>
</p>

On the bottom part of the webpage you will see these 3 buttons that each control one color of the RGB LED:

<p align="center">
<img style="center" src="images/srv2.png" width="500"/>
</p>


## 5. Support<a name="step5"></a>

#### Project Metadata

<!----- Boards ----->
[![Board badge](https://img.shields.io/badge/Board-FRDM&ndash;RW610FML-blue)]()

<!----- Categories ----->
[![Category badge](https://img.shields.io/badge/Category-SENSOR-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=sensor)
[![Category badge](https://img.shields.io/badge/Category-USER%20INTERFACE-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=ui)
[![Category badge](https://img.shields.io/badge/Category-WIRELESS%20CONNECTIVITY-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=wireless_connectivity)
[![Category badge](https://img.shields.io/badge/Category-RTOS-yellowgreen)](https://mcuxpresso.nxp.com/appcodehub?category=rtos)

<!----- Peripherals ----->
[![Peripheral badge](https://img.shields.io/badge/Peripheral-SENSOR-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=sensor)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-WI&ndash;FI-yellow)](https://mcuxpresso.nxp.com/appcodehub?peripheral=wifi)

<!----- Toolchains ----->
[![Toolchain badge](https://img.shields.io/badge/Toolchain-VS%20CODE-orange)](https://mcuxpresso.nxp.com/appcodehub?toolchain=vscode)

Questions regarding the content/correctness of this example can be entered as Issues within this GitHub repository.

>**Note**: For more general technical questions regarding NXP Microcontrollers and the difference in expected functionality, enter your questions on the [NXP Community Forum](https://community.nxp.com/)

[![Follow us on Youtube](https://img.shields.io/badge/Youtube-Follow%20us%20on%20Youtube-red.svg)](https://www.youtube.com/NXP_Semiconductors)
[![Follow us on LinkedIn](https://img.shields.io/badge/LinkedIn-Follow%20us%20on%20LinkedIn-blue.svg)](https://www.linkedin.com/company/nxp-semiconductors)
[![Follow us on Facebook](https://img.shields.io/badge/Facebook-Follow%20us%20on%20Facebook-blue.svg)](https://www.facebook.com/nxpsemi/)
[![Follow us on Twitter](https://img.shields.io/badge/X-Follow%20us%20on%20X-black.svg)](https://x.com/NXP)

## 6. Release Notes<a name="step6"></a>
| Version | Description / Update                           | Date                        |
|:-------:|------------------------------------------------|----------------------------:|
| 1.0     | Initial release on Application Code Hub        | December 18<sup>th</sup> 2026 |
