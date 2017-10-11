* [Introduction](#introduction)

* [Project Overview](#project-overview)

* [Concept](#concept)

* [Realization and Perspective](#realization-and-perspective)

## Introduction													
Electric driven vehicles gain more and more attention. Also electric skateboards are a consumer oriented means of transport, particularly in cities. A chinese delivery company guaranties to provide $15,000$ pieces per week which indicates a high demand of such boards. The boards are driven by BLDC motors with corresponding power electronics. Latter fits very well to the Infineon market segment, power management. This fact yields to the concept and the current development of the power electronic and the control design of an electric driven Hover Board. 

## Project Overview
To get an overview of the functionality of the existing boards and to know the state of the art, two Boards from Yuneec were bought (Fig. \ref{fig:Yuneec}). 

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

This board got disassembled in its single components. It can be seen that one wheel is driven by a belt drive with a gear ratio of about $2.6$. This gear reduction serves to use a BLDC with a higher revolution speed (advantageous using BLDC) and to absorb shocks; the motor does not get the shocks on the shaft. The single components are mentioned in Fig.\ref{fig:Achse} and \ref{fig:Rad}. 

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

The PCB  with the power electronic in shown in Fig.\ref{fig:PCBtop} and \ref{fig:PCBbot}. Yuneec uses Texas Instruments FET driver, IRL MosFET's and a ATMEL micro controller. 

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

## Concept
The block diagram in figure \ref{fig:BlockHover} gives the functional overview and structure of the electronic concept. Particulalry the power electronics is form interest. The power electronic will be realized with a power stage, the TDA21470. This power stage replaces respectively includes the conventional motor excitation; the Mos driver and the MosFET itself. The usage of this IC gives also the boundary regarding the battery, as the input voltage shall not exceed $16V$. The desired speed of the board will be realized with a slice potentiometer, coupled via cable to the control unit. A  further important role plays the motor control, implemented as field oriented control (FOC). For the realization a XMC4500 will be necessary. 

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

## Realization and Perspective
The board itself has been manufactured already (Fig.\ref{fig:Boardtop} and \ref{fig:Boardbot}). Out of a Burton Snowboard, the shape of a skateboard has been designed by a tyrolian employee. 

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435638-9516d21e-ae80-11e7-870e-4a96a836e2fe.png)   
_Yuneec Skateboard with E-drive_




