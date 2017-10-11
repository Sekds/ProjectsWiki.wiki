* [Abstract](#abstract)

* [Introduction](#introduction)

* [Hardware Description](#hardware-description)

* [PCB Layout](#pcb-layout)

* [Suggested Improvements for Further Versions](#Suggested-improvements-for-further-versions)


## Abstract	
											
Flying PCB Version 1 is a single four Layer PCB, frameless multicopter solution with only one Microcontroller XMC4500 for Flightcontrol and Motorcontrol.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442153-bcd620ec-ae95-11e7-8925-b2cffbb2a5b4.jpg)   
_Flying PCB Version 1 with satellite receiver_

## Introduction	

Flying PCB V1 was designed to fully integrate a quadcopter copter solution on one single PCB, with one Microcontroller XMC4500, including Flightcontroller and Motorcontrol for all four BLDC Motors with Blockkommutation as well as BEMF sensing. Invensense MPU9250 and Pressure Sensor DPS310 are the only external Sensors apart from the XMC4500.

## Hardware description

The Flying PCB V1 consists of one XMC4500-144Pin µC, power convertion from Bat+ to 5V and 3.3V including lots of buffer capacitors on each cantilever. The Blockdiagram is shown in figure \ref{fig:flying_pcb_blockdiagram}

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442161-c1755366-ae95-11e7-89ef-b921315f0478.png)   
_Blockdiagram of the Flying PCB V1_

The overview schematic design is shown in \ref{fig:flying_pcb_schematics_overview} where it can be seen, four instances of pinus inverter are added to the board.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442173-cbcd6f88-ae95-11e7-94d8-ebd210ec5f5b.png)   
_Schematics of the Flying PCB V1_

The pinus board layout is shown in \ref{fig:flying_pcb_pinus_schematics}, the main components are the dual Channel Mosfet BSC0925 with driver IR2301S. Compared to our Pinus design, no additional microcontroller is needed to control the four motors while this task is computed inside the main µC XMC4500-144pin. Current measurement (BEMF sensing) of all of the four times three phases are sensed.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442176-d06c539c-ae95-11e7-90d2-4450fa560b79.png)   
_Pinout GPIOs on the XMC4500_

The schematics of the sensors and Bluetooth can be seen in figure \ref{fig:flying_pcb_pinus_schematics_sensors}.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442177-d1ce83a4-ae95-11e7-80fa-bb32e4b3450f.png)   
_Schematic flying PCB Bluetooth and Sensors_

## PCB Layout

The flying pcb consists of 4 Layers, where everything is within the standard pool of your manufacturers design rules to ensure low manufacturing costs and short time production.


![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31442185-d6e3c700-ae95-11e7-8bc9-cfb260960775.png)   
_Altium designer output for the Larix LTE PCB design_

## Suggested improvements for further Versions

Somehow, the Netlist information in Altium designer was wrong and therefore some pins have been interchanged in the PCB only. The pinout was corrected already in the actual version v1.2.
