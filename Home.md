# Welcome to the ii1302-hardware wiki!
This wiki will explain which components has been used and thier fetures, how they are connected and how to install the system.
## Hardware
### Microcontroller STM32L476 Discovery
This MCU can be powered with a battery or a USB-mini-B cable. 
It has:
* ARM Cortex -M4 CPU running at 80 MHz
* 1 Mbyte of Flash
* 128 Kbytes of SRAM
* 9-axis motions sensors
* MEMs microphone 
* LCD display (4x24)
* 128-Mbit QuadSPI Flash
* Audio DAC with 3,5 mm connector
* ST-LINK

### ESP8266 01
This is the WIFI module and it is pre-installed with AT-Commands

### OLED Display
An OLED display is used to print messages

### Push-button
This button is used to toggle between showing a message or a QR-code to a website on the OLED display

## How they are connected
* The MCU is connected to the WIFI module via UART (TX -> RX and RX -> TX)
* The OLED display communicates with the MCU over I2C
* Push-button i connected with an external pull down resistor and the pin on the MCU is configured as FLOATING
* The MCU will ask the WIFI module to set up a TCP connection to a TCP server which will return a message. This message is forwarded from the WIFI module to the MCU and then the MCU tells the OLED display to print that message.

## Installation
Before connecting to a WIFI for the first time, remove the comment on line 39 in the file project.c located at Code/CubeMX/Door Kommunication/Core/Src/project.c and edit one line of code (add your WIFI username and pasword on line 51) in the file project_functions.c located at Code/CubeMX/Door Kommunication/Core/Src/project_functions.c. After started the module with this code you can add // to line 39 in the file project.c located at Code/CubeMX/Door Kommunication/Core/Src/project.c. The WIFI module remembers you WIFI and only needs to run this code if it should connect to a another WIFI.


 
