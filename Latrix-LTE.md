* [Abstract](#abstract)

* [Introduction](#introduction)

* [Hardware Description](#hardware-description)

* [PCB Layout](#pcb-layout)

* [Suggested Improvements for Further Versions](#Suggested-improvements-for-further-versions)

## Abstract												
Larix LTE is world's first drone demonstration board that is equipped with a LTE modem. The flightcontroller forwards specific data to the modem which streams this information into a cloud. That allows wireless monitoring current information like rotor speed or orientation of the drone in realtime. It would be also possible to control the drone by setting different waypoints and allow autonomous flying.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

## Introduction
The communication between the microcontroller and the LTE modem is done via UART. The modem is controlled with standard AT commands. After hardware initialization a SIM-card is used for connection to the mobile network. HTTP-Post is used to transmit data into the cloud. Therefore provider specific apn settings has to be done and different services has to be configured in the LTE modem.

## Hardware description

The LTE module from Gemalto (ELS61) provides full integrated IP stack and communication profiles. The XMC4500 on the Flightcontroller Board communicates via UART communication with the Gemalto module, where Level shifters are needed due to different Logic levels. The Gemalto module provides 1.8 Volts on all I/O pins. To ensure a stable communication a Highspeed Levelshifter LSF0108 was used to fulfill this task. The Level shifter could be equipped with external pullups, alternatively for the CTS0 it could be pulled to GND, as it was suggested to provide this option in the reference design. None of the pullups was then soldered on the final PCB. Addiationally, the time of flight camera (VL53L0X) was placed on the board, to implement automatic starting and landing. With additional solder joints on the PCB, it is possible to either connect the TOF directly to the XMC, or to the Gemalto module. As shown in figure \ref{fig:larix_lte_schematics} a micro sim and SD-card holder was placed on the board.
The Gemalto module is very sensitive to the power supply, where VCC should be between 4.1 and 4.2 volts. The powersupply for the Gemalto module was realized with the IFX1963TEV, the voltage was adjusted to 4,138Volts by the resistors R48 and R51.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

The additional pinout on the XMC is shown in \ref{fig:larix_lte_schematics_xmc}. The RXD0 needs to be conntected to the RX Pin of the XMC and the TXD0 to the TX Pin of the XMC. On our board, the two signal wires need to be interchanged at RN6, near the gemalto module. The SD card was not tested, the recources from the XMC have been used to communicate with an external 24GHz Radar.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

## PCB Layout

The pcb constsis of 6 Layers, mainly to ensure save operating conditions, for shielding purpose and stable power supply. The Design could be realised within four Layers, where save operation could not be granted within the first attemt. The strict project timeline alowed only one singe try to produce a working PCB, which justifies the additional costs for the six layer print. The PCB Layout from Altium Designer is shown in figure \ref{fig:larix_lte_pcb}.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PINUS Board Simulation_

## Suggested improvements for further Versions

An automatic reset was implemented, where after 130ms stable power supply the Gemalto module was reset to get a defined initial state. This is necessary to startup the Gemalto module in save operating conditions. The automatic reset was taken from the reference design but it did not work as intended. The reset pin was then connected directly to the XMC GPRIO P3.2 (LED3). During software developement, the reset pin was used to restart the Gemalto module in case of malfunction.

