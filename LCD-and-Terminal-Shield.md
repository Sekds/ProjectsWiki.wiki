* [Abstract](#abstract)

* [Introduction](#introduction)

* [Block diagram XMC 4500 RELAX/RELAX LITE KIT-V1](#block-diagram-xmc-4500-relax/relax-lite-kit-v1)

* [Terminal Shield](#terminal-shield)

* [LCD shield](#lcd-shield)


## Abstract

The LCD and Terminal Shield are designed to connect easily and quickly hardware and a Display to the Infineon XMC 4500 Relax/Relax Lite Kit. For more information about the Relax Kit please visit the website of Infineon. \url{http://www.infineon.com/dgdl/Board_Users_Manual_XMC4500_Relax_Kit-V1}

## Block diagram XMC 4500 RELAX/RELAX LITE KIT-V1	

The block diagram in Fig. \ref{fig:XMCRK} shows the main components of the XMC4500 Relax/Relax Lite Kit-V1 and their interconnections. There are following main building blocks:

+ XMC4500 Microcontroller
+ On-board USB debugger
+ Ethernet Phy with RJ45 Plug
+ Two 40pin header X1 and X2
+ On-Board power supply for XMC4500 and debug IC
+ 2 User Buttons and 2 User LED's
+ USB Plug
+ MicroSD Card Slot

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446268-36f9cec8-aea0-11e7-8726-a0c36f3448fe.jpg)   
_Block diagram of the XMC4500 Relax/Relax Lit Kit-V1_

## Terminal Shield

### Hardware Description
The Terminal Shield connect Hardware to the XMC Relax/Relax Lite Kit and supply the XMC Board with an onboard Buck Converter. The Input Voltage of the Buck con-verter is 10V to 30V DC on Terminal X7. Output is 
5V DC/1A max. on Header X1: Pin 39,40,79,80 and X8. All GND Pins are connected together. For use with XMC Relax/Relax Lite remove Pin Header 13.

### Pin Header and Terminals

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446883-ec51e2f6-aea0-11e7-828c-0d1b8c3599b1.png)   
_Pin connections_

All ports marked with $^*$ are used on LCD shield.

### Part List

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446347-3f38d75a-aea0-11e7-8e74-1d7ad840bf54.png)   
_Terminal Shield top (l) and bottom (r) view_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446919-047e78bc-aea1-11e7-8a0f-97c34e6bd2b6.png)   
_Part list_

### Schematics

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446389-438a73cc-aea0-11e7-9953-cc1887533096.png)   
_Schematics of the terminal shield_

## LCD shield

### Hardware description
The LCD Shield is developed to connect a Displaytech 204A Display to the XMC Re-lax/Relax Lite Kit. It is also possible to use I/O Ports, IR-Reciver (P2) and Analog Ports they are connected to Terminals. To route the second Pin of the Terminals to +3.3 V or GND use J1-J8. (solder Jumper $1-2$ set GND to the Terminal, solder Jumper 2-3 set +3.3 V to the Terminal). J9 set the voltage to the AREV input of the Relax Kit. (solder Jumper 1-2 = +3.3 V, solder Jumper 2-3 = +5 V) There are also 4 buttons, an Incremental encoder with push button, and a piezo buzzer on P1.13 equipped. The Buttons are de-bounced on Hardware (R3-R7, C1-C5). The brightness of the display can be adjusted with R2.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446932-0e74a3e6-aea1-11e7-980c-acdd011bb2ee.png)   
_Buttons_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446940-104657e6-aea1-11e7-81a6-46ed0d344dab.png)   
_P1 display header_

### Pin header and terminals

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446944-168b4f80-aea1-11e7-9329-d8ddb9806c76.png)   
_Pin connections_

### Part list

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446463-4bd4cc62-aea0-11e7-8027-263102b620b2.png)   
_LCD Shield top (l) and bottom (r) view_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446958-1c5fcf94-aea1-11e7-8f34-c0c84deb6237.png)   
_Add caption_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446485-4e4d505e-aea0-11e7-9231-8b7e2016cc40.png)   
_LCD Shield_

### Schematics

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31446502-50075e9e-aea0-11e7-9daa-3a94e1094352.png)   
_Schematics for the LCD connection with XMC_

