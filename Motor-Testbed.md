* [Abstract](#abstract)

* [System Overview](#system-overview)

* [Preliminary Findings](#preliminary-findings)


## Abstract
												
Motor performance and efficiency are important factors in todays society. Electric motors account for an estimate 55\% of the electrical power consumed and are found in a wide range of applications ranging from factory automation, transportation and home appliance\footnote{ZVEI, Infineon, 2008}. To determine the efficiency of the drive it is necessary to take into account both the efficiency of the inverter as well as the motor itself.
Using a testbed a motor can be modeled and brought to a simulation environment. This can assist in predicting the drive performance using various inverters and control schemes.

## System Overview
	
The testbed is constructed based on a distributed measurement system consisting of one master and 4 measurement nodes, as seen on Figure \ref{fig:system_overview_testbench}. Due to the high switching frequency used for creating the commutation patterns, ($\approx 25kHz$), the sample frequency of the measurement nodes needs to be sufficiently high to capture this behavior. Using the high speed performance of the XMC ADCs a sample frequency of $1.6MHz$ at $12 bit$ resolution is achieved. By using a distributed design, measurement nodes can be added to ensure the future expandability of the system.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444013-395bc234-ae9b-11e7-9ff8-012c91e68bce.png)   
_System overview of motor testbed_

## Preliminary Findings
The efficiency of the drive can be determined using a torque-speed plot as seen on the following figure. Here the efficiency of the drive is determined at different speeds using the DC link currents and voltages and the output power of the motor. The brake acts as a variable load and can be controlled from the master.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31443975-188b07ae-ae9b-11e7-905d-1cf6397ab562.png)   
_Drive efficiency using the DJI motor controller courtesy of D. Goger_

Using test routines the characteristics of a motor can be determined for simulation purposes. In the next figure shows the phase currents and voltages of a motor under test.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31444031-4c328758-ae9b-11e7-80be-3af9fdff5f8c.png)   
_Phase currents and voltages of a BLDC motor under test_







