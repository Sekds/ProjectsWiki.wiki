* [Abstract](#abstract)

* [Introduction](#introduction)

* [BLE module](#ble-module)

* [Simulation](#simulation)

* [Measurement](#measurement)

## Abstract													
Many huge companies are working and improving on different concepts of wireless charging. The automotive industry uses wireless charging for different on-board applications. Moreover there are projects on using the wireless charging technique for charging an E-car during driving. Currently realized wireless charging applications are more focused on daily used devices such as smartphones, wearable devices and others.

Wireless charging is a huge topic for which several standards are defined where the AIRFUEL standard is probably the most promising of the standards, regarding efficiency and convenience factor. This standard is split up into two independent standards, the AIRFUEL resonance standard (former Rezence standard) and the AIRFUEL inductive standard, where the inductive standard is comparable to the Qi standard. Wireless smartphone charging is currently realized with the Qi standard which operates in the range of some hundreds $kHz$ with closely inductive coupled coils. The AIRFUEL resonant standard in contrast operates at $6.78MHz$ with the principle of loosely coupled inductive resonance energy transport. Due to the loose coupling, the size of the Rx and Tx coil can vary and the distance between them can be much higher compared to a tightly coupled system.				

## Introduction
	
The aim is to rebuild an existing board from EPC, see figure \ref{fig:EPC9506}, further called amplifier board, based on GaN drivers and GaN MosFET's. The amplifier board includes the pre-regulator, an oscillator, a full bridge and a ZVS coil. Onto this amplifier board a transmitting coil can then be connected. The new board design should fulfill the same tasks as the EPC Board but build up with silicon MosFET's and IFX components. Further the pre-regulator circuit is completely new and uses a XMC to measure the output voltage of the step down converter which is an IFX81481. The pre-regulator, controls the supply voltage for the following full bridge. The full bridge works in ZVS mode and delivers the power for the transmitting coil. 

![epc9506](https://user-images.githubusercontent.com/32700804/31436264-beb6e788-ae82-11e7-9f48-483261a02090.jpg)    
_EPC9506 amplifier board used as reference design_

For simulations also the corresponding source coil and a device coil are used. They are represented in the following figures.

![txcoil](https://user-images.githubusercontent.com/32700804/31436277-c867cd92-ae82-11e7-8d9f-b1af232024f4.jpg)   
_Tx coil from Nu current_

![rxcoil](https://user-images.githubusercontent.com/32700804/31436281-cc38541e-ae82-11e7-849e-e9b3f1ccb28c.jpg)   
_Rx coil - device board_

The XMC is additionally used for the data transfer observation between the BLE (bluetooth low energy) -module, placed on the amplifier board and the device. A fairly intelligent system, fulfilling the AIRFUEL resonant standard will be build up. Many simulations and measurements are preformed to obtain knowledge about the functionality of the system. 

The general purpose of wireless power transfer (WPT) system is shown in the next figure. To understand the system, one should start at the power supply which is a DC supply. With a power amplification, in practice a full bridge working in ZVS mode, is used for the voltage conversion to AC. Via coils a power transfer is adjusted. It is important to get a resonant circuit to reach an optimum power factor. The resonator coil of Rx and Tx are coupled and operate at $6,78MHz$. The alternating voltage at the PRU is converted to the desired DC voltage of the load. The information, provided from the PRU via bluetooth (BLE) is used by the PTU to control the power amplification, simply the voltage which shall be used to feed the PRU.  

![wpt](https://user-images.githubusercontent.com/32700804/31436290-d36e3564-ae82-11e7-9b28-25092ed5db20.png)   
_Wireless power transfer system principle_

The interface between the XMC and the BLE module will be established via UART. 

## BLE module
To get familiar with the BLE module from Nordic Semiconductor, the development kit nRF51 is used for testing and programming. Nordic provides a quasi finished software which fulfills the AIRFUEL standard. The development kit is shown in figure \ref{fig:NSDK}.

![nsdk](https://user-images.githubusercontent.com/32700804/31436312-ded0456e-ae82-11e7-960b-3ad6b474f2cc.jpg)   
_NRF51 - Development kit from Nordic Semiconductor_

## Simulation
To get a good understanding of the whole system a simulation is necessary. With its help a first estimation of the behaviour and the losses can be done and here especially where the losses are occurring. 
In the moment there are various simulations on LTSpice and TI-TINA existing. In the LTSpice simulations, see figure \ref{fig:LTSpice_Sim_fullbridge}, the full bridge part of the power amplifier board is simulated. 

![ltspice_sim_fullbridge](https://user-images.githubusercontent.com/32700804/31436317-e7575722-ae82-11e7-8dde-9d94ae8446a2.png)   
_LTSpice simulation of the power amplifier full bridge_

This part consists of the dead-time control, the GaN driver circuit with the LM5113, the full bridge with EPC2014 (40V GaN FETs) and the transmit coil.
This simulation approach showed a clear disadvantage due to the worse simulation speed because of the driver model from the TI driver. To overcome this problem the driver model is substituted by pull up and pull down resistors and switches with the same behaviour as the internal switches of the LM5113 which can be seen in figure \ref{fig:driver_substitution}.

![driver_substitution](https://user-images.githubusercontent.com/32700804/31436326-f123bd18-ae82-11e7-9b39-f04812e9a18a.png)   
_Driver substitution circuit for driving one MosFET_

Recently this substitution was refined by importing the gate voltages of the original driver model to better fit the real world without suffering from a high loss in simulation speed.
In addition to that, inductive parasitics where added to fit the simulated results to the real measured behaviour as seen in figure \ref{fig:simulation_refinement}.

![ltspice_simulation_refinement](https://user-images.githubusercontent.com/32700804/31436741-1e3608d8-ae83-11e7-9dc6-451152cd27ec.png)   
_Simulation refinement_

The next important step is the rebuilding of the receiving side, see figure \ref{fig:receiving_side}, and connecting it to the transmit side by a certain coupling factor which is dependent on the location where the Rx coil is placed on the Tx coil and also on the horizontal distance between each other.

![ltspice_rx_side](https://user-images.githubusercontent.com/32700804/31436747-23888ab8-ae83-11e7-9d2f-b28d5f7e9c64.png)
_Simulation model of the receiving side_

To further refine the simulation a vector network analysis measurement of the transmit and receiving coil needs to be carried out. With this measurement one is able to get the S-Parameters which lead then to the inductances of the coils which are the only unknown still present in the system.
With this knowledge it is then possible to refine the simulation and to verify it to the measured values of the receiving side. Following on top of that one refinement loop of the parasitics need to be carried out.

With this simulation it is then possible to carry out a meaningful efficiency comparison between several MosFETs, in this case GaN and Si.

Additional to the LTSpice simulations, there is also a TI-TINA simulation of the whole circuitry existing. The only problem which is still present is with the MosFET models of the IRL100 (Optimos 5 100V) and the EPC GaN counterparts the simulation is not converging. When this problem is overcome the circuit could be implemented into the TINA IFX designer..

## Measurement

Parallel to the simulations, measurements of the GaN development board where made. In particularly three different types of measurements have been done:

- Peak Performance: fixed load resistance by variable supply voltage,
- Load Variation: fixed supply voltage by variable DC load resistance and
- Load Regulation: fixed load voltage by variable load resistance.\cite{Roo15}

The peak performance test is used to determine the optimal performance of the system, the load variation test is used to determine the efficiency of the system under different load currents and the load regulation test is used to emulate a system with load voltage regulation \cite{Roo15}. In addition also the switching voltages are measured which are used to refine the simulation with parasitics to fit more the real world.

These test where all carried out under the same environmental conditions and with the same lab equipment and setting but with changing z-distance between Tx and Rx coil which has a high influence on the measured efficiencies Following measurements where carried out:

- Peak performance with varying
  + distance
  + load
  + position
  + device board quantity
  + load and two device boards
- Load regulation with varying
  + load voltage
  + distance	
- Load Variation with varying
  + distance


The most important measurement is the Peak Performance measurement over varying distance, see the subsequent figure.

![peak_performance](https://user-images.githubusercontent.com/32700804/31436759-2da5441e-ae83-11e7-810a-cb9455af73e1.png) 
  
_Peak Performance measurement at 23,92 ohms load resistance_

In this measurement one can see the maximum possible efficiency with one device board which is highly dependent on the z-distance. 

With this measurements results knowledge is gained on how the system reacts in varying load conditions and the simulation can be refined to have a meaningful comparison between the different MosFET models. 

The next steps which have to be carried out are the measurements on the upcoming IFX board and especially voltage measurements on the gates of the MosFET's to also gain knowledge of the parasitics of this board.
