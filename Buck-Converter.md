* [Abstract](#abstract)

* [Introduction](#introduction)

* [Transient Analysis](#transient-analysis)

## Abstract
													
Infineon Designer is the first program capable of simulating both an electrical circuit and a microcontroller. The main goal of this project is to validate the simulation results of a digitally controlled buck converter topology. As the project is still in progress just a brief introduction is given.

## Introduction

The following figure shows the main layout of the buck topology used in this project. Both, the input and the output voltage are measured with a voltage divider. The XMC-1100 microcontroller is used for PWM regulation.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_Buck Converter Schematic_

The next figure shows the PCB Layout of the project.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_PCB Layout_

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_3D Model_

A PID controller regulates the PWM output of the microcontroller according to the output voltage. The two time controlled switches perform a rapid change of the load resistor. The switching frequency of the PWM signal is 80\,kHz.

## Transient Analysis

The transient analysis of the buck converter design is shown in figure \ref{fig:Transient}. Validation of the derived results will be done soon.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
_Transient Analysis_
