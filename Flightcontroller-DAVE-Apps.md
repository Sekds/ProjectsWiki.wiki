* [Abstract](#abstract)

* [Introduction](#introduction)

* [Flightcontroller App](#flightcontroller-app)

* [Remote Control](#remote-control)

* [MPU9X50](#mpu9X50)

* [Zerocrossing](#zerocrossing)

* [Daisychain](#daisychain)


## Abstract
													
The Flightcontroller App project contains software which is needed to drive the MCI-own multicopters. The used environment is Infineon's DAVE. This is an IDE to develop software for Infineon's ARM Cortex based microcontrollers. Depending on the App Configuration different source code is automatically generated. The software is of modular design. Each component is encapsulated in its own App. That allows a very flexible design that is needed to control different types of copters with the same software.

## Introduction

MCI designed different PCB's to drive multicopters. Because of different IMU orientations, different remote controller, different ESC's, etc. a very flexible software architecture is necessary. The source code for each component is encapsulated in its own App and provide API's for interacting. The configuration which is done in the top-level app defines which Apps are loaded and how they interact. Currently there are three different types of boards. The first controls the ESC's via a PWM, the second via UART with a MCI-own protocol and the third implements the motor control on the same board. With the Flightcontroller Apps these three types can be controlled by the same app.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440544-9dc43cfc-ae90-11e7-8049-8ff0e1493135.jpg)   
_App configuration for FlyingPCB - Flightcontrol and control of power electronics to drive four BLDC’s_

## Flightcontroller App

The flightcontroller app is the top level app. Depending on the board selection different child apps are generated. By selecting \textit{Widefield} the resources for generating four independent PWM's are reserved. Selecting \textit{Larix} define the usage of the MCI-own daisy chain protocol. \textit{FlyingPCB} stands for the single chip solution of MCI. The cycle time of the control algorithm, the parameters for the three PID-controllers and also the scaling of the reference values can be done in a GUI. The yaw control depends on the direction of rotation of the four BLDC motors. Therefore these directions can be deposited in the flightcontroller app.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440554-a736ded4-ae90-11e7-917c-b6b35d4f1489.jpg)   
_Possible configurations in the top level app_

## Remote control
The remote control ca be SPEKTRUM's DX6i or any Android phone via Bluetooth. Two different modules have been implemented on the FlyingPCB. On the one hand the RN42 module and on the other hand Panasonic's PAN1026. The GUI of the Remote Control App allows to configure which control mode is used. Depending on this different communication protocols are implemented.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440560-ac07a66e-ae90-11e7-8553-22319d052792.jpg)   
_Configuration of the remote control app_

## MPU9X50
Different motion processing units from Invensense are used as IMU on the different drone PCB's. The MPU9X50 App encapsulated the I2C configuration for communicating with the sensor. A transformation matrix allows to transform the raw data in any coordination system. The raw data is forwarded to the Flightcontroller App which calculates the current orientation of the drone.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440566-afeb6e82-ae90-11e7-95e9-1fc9410eedea.jpg)   
_The MPU9x50 app allows to transform raw data into any coordinate system_

## Block commutation with CCU8 and CCU4

In sum 12 half bridged are controlled by one microcontroller to drive four motor independently. The BC_CCU8 app uses one CCU8 to drive a motor while the BC\_CCU4 app combines two CCU4 to get the same functionality. The app configuration allows to change the motor direction of rotation, takes dead time configuration and also the PWM-frequency that is applied to the half bridges.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440577-b5628f80-ae90-11e7-8bf6-8a372815bcc6.jpg)   
_Configuration of block commutation app_

## Zerocrossing
The zerocrossing app is an app that is used by the two block commuation apps. The app observes the phase voltages and triggers for the zerocrossing while the floating duration of each phase. It notifies its parent apps when a zerocrossing takes place.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440583-b869fec0-ae90-11e7-920e-cdcdf78ffbbb.jpg)   
_Configuration of zerocrossing app_

## Daisychain
The daisychain is the protocol for communication between the flightcontroller board (Larix) and the ESC's (Pinus). It is based on UART and transfers the reference speed for each of the four motors. The first host is the flightcontroller app while all following ESC is linked serial. The last ESC transmit the collected data back to the flightcontroller. The data of each host is aligned to a fixed position inside one data frame. Therefore it is possible to configure the order of each host in the configuration GUI.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31440588-bc396612-ae90-11e7-8d10-bb9ad0ce86d3.jpg)   
_Configuration of daisychain app_

