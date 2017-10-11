* [Introduction](#introduction)

* [Project Overview](#project-overview)

* [Transient Analysis](#transient-analysis)

## Introduction
													
Infineon Designer is the first program capable of simulating both an electrical circuit and a microcontroller. The main goal of this project is to validate the simulation results of a digitally controlled buck converter topology. As the project is still in progress just a brief introduction is given.

## Project Overview

The following figure shows the main layout of the buck topology used in this project. Both, the input and the output voltage are measured with a voltage divider. The XMC-1100 microcontroller is used for PWM regulation.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31434827-d69b37f0-ae7d-11e7-99a0-6806749d0558.jpg)   
_Buck converter schematic_

The next figure shows the PCB Layout of the project.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31435430-c83100a8-ae7f-11e7-9a48-be995818d05f.jpg)   
_PCB layout_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31434849-e85925f6-ae7d-11e7-9895-3ca32092f8ee.PNG)   
_3D model_

A PID controller regulates the PWM output of the microcontroller according to the output voltage. The two time controlled switches perform a rapid change of the load resistor. The switching frequency of the PWM signal is 80\,kHz.

## Transient Analysis

The transient analysis of the buck converter design is shown in figure \ref{fig:Transient}. Validation of the derived results will be done soon.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31434859-ef6c3f90-ae7d-11e7-86f5-c005d1e7f855.jpg)   
_Transient analysis_
