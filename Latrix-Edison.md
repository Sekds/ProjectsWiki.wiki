* [Abstract](#abstract)

* [Introduction](#introduction)

* [Hardware Description](#hardware-description)

* [PCB Layout](#pcb-layout)

* [Suggested Improvements for Further Versions](#Suggested-improvements-for-further-versions)

# Abstract	

Larix Edison is the first Multicopter which combines the calculation units, both from Infineon and Intel. The Flightcontroller is implemented on the XMC4500 and comunicates over several protocols with the Intel Edison board. Intel Edison provides Wifi and Bluetooth 4.0. The produces PCB is shown in 	\ref{fig:larix_edison_assembled_top} and 			

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31441757-82f3ff44-ae94-11e7-82e2-fcf2c4dac427.jpg)   
_Larix with Edison computation module top_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31441766-8887cee0-ae94-11e7-8557-df861a590532.jpg)   
_Larix with Edison computation module bottom_

# Introduction

The Larix Edison Flightcontroller Board allows to connect additional Sensors and USB peripheral, without occupying additional calculation power at the XMC. The signal processing is done by the Edison computation module, where the Edison does not provide analog GPIOs, but could be used for example to do video processing and path planning. Additionally you do not need any Bluetooth or Wifi module, Edison provides both options.

# Hardware description

The Larix Edison board is equipped with standard larix hardware which allows to fully implement a working set of drone. Larix is equipped with MPU9250 from Invensense, Pressure Sensor DPS310 from Infineon, Power convertion from Bat+ downto 5V and 3V3 by IFX91041V50 and IFX1117MEV33, two Level shifter for PWM output 5 V - uintended to use with commercial Motor controller,  . Additionally to this standard hardware, Larix Edison provides a TOF (Time of Flight) Sensor VL53L0X on bottom Layer, to measure the distance to ground, intended to use for automated starting and landing in combination with the DPS310 pressure sensor - Sensor fusion needed. Two Levelshifter (LSF0108)interfacing XMC4500(3V3) and Edison(1v8) as well as TOF. The Pinout of the Edison board is shown in \ref{fig:larix_edison_schematics_edison}.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31441804-967f3a06-ae94-11e7-8ce2-7c75ac378cc7.png)   
_Schematics of the Edison computation module_

The  pinout on the XMC4500 is shown in \ref{fig:larix_edison_schematics_xmc}. The Time of flight sensor communictes over SPI protocol and is connected to Pin P2.5 and PIN P2.4 which are shared with the DPS310 Pressure sensor. The board is designed to be a 4 Layer PCB, VCC Region on Top and GND Region on Bottom Layer. Several solder joints allow to selectively connect the peripherals either to XMC or Larix or both. Additional Headers are provided on the PCB with different logic levels, namely 3V3 and 1V8. 

# PCB layout

The Edison PCB consists of 4 Layers, which are the minimum requirements, not violating the design rules from our manufacturer regarding the standard pool and therefore lowest production price. Due to the very small footprint of the Edison connector (Hirose 70 pin female with 0.2 mm pich), the PCB design in this region is complex and leaves no space for creativity. 

# Suggested improvements for further Versions

The enable pin was not connected to any GRIO on the XMC, where the Intel Edison did not start automatically. For further versions make sure, DCIN Pin on the Edison footprint is connected to VDD3.3
Additionally it should be evaluated, if the pullups are needed at the Level shifter. If not, it would decrease the complex routing neat the Edison module.

