* [Introduction](#introduction)

* [Project Overview](#project-overview)

## Abstract	
											
Flying PCB Version 1 is a single four Layer PCB, frameless multicopter solution with only one Microcontroller XMC4500 for Flightcontrol and Motorcontrol.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

## Introduction	

Flying PCB V1 was designed to fully integrate a quadcopter copter solution on one single PCB, with one Microcontroller XMC4500, including Flightcontroller and Motorcontrol for all four BLDC Motors with Blockkommutation as well as BEMF sensing. Invensense MPU9250 and Pressure Sensor DPS310 are the only external Sensors apart from the XMC4500.

# Hardware description

The Flying PCB V1 consists of one XMC4500-144Pin µC, power convertion from Bat+ to 5V and 3.3V including lots of buffer capacitors on each cantilever. The Blockdiagram is shown in figure \ref{fig:flying_pcb_blockdiagram}

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

The overview schematic design is shown in \ref{fig:flying_pcb_schematics_overview} where it can be seen, four instances of pinus inverter are added to the board.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

The pinus board layout is shown in \ref{fig:flying_pcb_pinus_schematics}, the main components are the dual Channel Mosfet BSC0925 with driver IR2301S. Compared to our Pinus design, no additional microcontroller is needed to control the four motors while this task is computed inside the main µC XMC4500-144pin. Current measurement (BEMF sensing) of all of the four times three phases are sensed.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

The schematics of the sensors and Bluetooth can be seen in figure \ref{fig:flying_pcb_pinus_schematics_sensors}.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

# PCB Layout

The flying pcb consists of 4 Layers, where everything is within the standard pool of your manufacturers design rules to ensure low manufacturing costs and short time production.


![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

# Suggested improvements for further Versions

Somehow, the Netlist information in Altium designer was wrong and therefore some pins have been interchanged in the PCB only. The pinout was corrected already in the actual version v1.2.
