* [Abstract](#abstract)

* [Introduction](#introduction)

* [Hardware Description](#hardware-description)

* [PCB Layout](#pcb-layout)

* [Suggested Improvements for further Versions](#suggested-improvements-for-further-versions)


## Abstract
																								
The ball throwing maschine (BWM) is a cooperation priject between MCI and Swarco Raiders. Within a project in the Master studies, a fully functional BWM is designed. The designed Mainboard will replace NI Industrial hardware for higher integration and lower costs due to mass production purpose. The 3d design is shown in the next figure.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31443105-c2c7e834-ae98-11e7-8416-da86deaf047a.png)   
_3D design ball throwing maschine in altium designer_

## Introduction

This PCB is designed to be the mainboard for the American Football throwing maschine, which is designed within MCI in cooperation with our partner Swarco Raiders. The Mainboard contains one µController out of the cortex 4 family from Infineon (XMC4500) and provides Wifi access point, Audio module, daisy chain communication interface over Ethernet connectors as well as the interface for two Servocontroller and two Encoder. Several Digital I/Os are available on-board. A universal Motor control board is designed at the moment, where different motor types should be connected, namely Stepper motor with encoder, DC motor, Industrial Inverter, Industrial servo controller.
The µC will get the desired ball position (receiver coordinates relative to the machine) and the hang time of the ball. Based on the Mathematical model of the ball and the machine, the trajectory and the needed angles as well as the ball speed will be calculated. The mainboard will be able to drive (closed loop) the actuators to reach the desired point. 

## Hardware Description

The Schematics are derived from the XMC4500 Relax kit, where additional interfaces for the Encoders including Level shift to 24 V, an audio module, XBee Wifi module and the daisy chain communication is added. The schematics are shown in the following figure.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31443109-c699fb32-ae98-11e7-968f-0a4df762d26b.png)   
_Ball throwing machine mainboard_

## PCB Layout

The PCB is realised within two Layers, all of the unused Pins from the XMC are connected to a header, in case of additional interfaces needed during the project development.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31443117-cf2d15d6-ae98-11e7-89e3-2800fe0bd615.png)   
_Altium designer output for the Ball throwing machine design_

## Suggested Improvements for further Versions

No design optimization so far, the PCB is ordered on 12.12.2016 and will be delivered within 10 Working days.





