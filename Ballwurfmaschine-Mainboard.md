* [Introduction](#introduction)

* [Project Overview](#project-overview)

* [Abstract](#abstract)

* [Introduction](#introduction)

* [Hardware Description](#hardware-description)

* [PCB Layout](#pcb-layout)

* [Suggested Improvements for Further Versions](#Suggested-improvements-for-further-versions)


## Abstract
												
Flying PCB Version 2 is the sencond version of the frameless multicopter solution with only one Microcontroller XMC4500 for Flightcontrol and Motorcontrol. With Version two, integrated powerstages TDA21240 are used to drive the current for the BLDC motors.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442474-dacb36d6-ae96-11e7-9aac-e7d1cc9295df.png)   
_Flying PCB version 1 with satellite receiver_

## Introduction

Flying PCB V2 was designed to fully integrate a quadcopter solution on one single PCB, with one Microcontroller XMC4500, including Flightcontroller and Motorcontrol for all four BLDC Motors with Blockkommutation as well as BEMF sensing. Invensense MPU9250 and Pressure Sensor DPS310 are the only external Sensors apart from the XMC4500. In this second version, three TDA21240 integrated power stages are used to drive one of the four BLDC motors, therefore 12 powerstages are used overall.

## Hardware description

The Flying PCB V2 consists of one XMC4500-144Pin µC, power convertion from Bat+ to 5V and 3.3V including lots of buffer capacitors on each cantilever. As it can be seen in the Blockdiagram in the following figure.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442528-fc58b742-ae96-11e7-939f-5ce2a9e6addb.png)   
_Blockdiagram of the flying PCB V2_

The overview schematic design is shown in the subsequent figure where it can be seen, four instances of the new inverter design, based on the TDA21240 are added to the board.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442577-28fd2a30-ae97-11e7-8899-a52d929b0692.png)   
_Schematics of the flying PCB V2_

The inverter layout is shown in the next figure, the main components are the dual Channel Mosfet BSC0925 with driver IR2301S. Compared to our Pinus design, no additional microcontroller is needed to control the four motors while this task is computed inside the main µC XMC4500-144pin. Current measurement (BEMF sensing) of all of the four times three phases are sensed.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442584-2d053eb0-ae97-11e7-96c2-78689dda0787.png)   
_Inverter layout for the flying PCB V2_

## PCB layout

The flying pcb consists of six layers, where everything is within the standard pool of your manufacturers design rules to ensure low manufacturing costs and short time production. The six Layer board offers higher torsional stiffness compared to Version 1, where only four layers are used.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442589-311aa378-ae97-11e7-833d-03c0fdef6cc2.png)   
_Altium designer output for the flying PCB design_

## Suggested improvements for further Versions

No design optimisation so far.



