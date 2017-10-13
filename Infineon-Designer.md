* [Introduction](#introduction)

* [Project Overview](#project-overview)

## Introduction	
Infineon Designer is the first online prototyping engine combining analog and digital simulation functionalities in an internet application. Requiring a web browser only, it is a perfect match for supporting customers in selecting the right product for a defined application. Infineon Designer works intuitively in a very short time and neither installation nor licenses are needed.

## Project Overview
The EAL task was to create and to simulate circuits. Therefore a lot of circuits application notes from the Infineon homepage were used. Also all circuits from the different projects of the EAL were implemented. For example the PINUS Board which is employed to drive the motors of the drones.

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)   
*_PINUS board simulation_*

<figure>
  <img src="https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg" alt="PINUS Board Simulation"/>
  <figcaption>_PINUS Board Simulation_</figcaption>
</figure>

| ![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg) | 
|:--:| 
| *_PINUS Board Simulation_* |

![PINUS Board Simulation](https://user-images.githubusercontent.com/32700804/31432900-1ba72a26-ae78-11e7-8f20-bf16a8c9a360.jpg)

{:.image-caption}
*_PINUS Board Simulation_*

The unique feature of the Infineon Designer is the combination of the analog simulation and the digital simulation. During the project more and more XMC Spice models were available. To test these models, small circuits were made.

For example a simple boost converter with an XMC2Go Kit was created. The output voltage is controlled by the XMC. Therefore a PI controller was written in DAVE.

![Boost Converter Simulation](https://user-images.githubusercontent.com/32700804/31432935-372388c6-ae78-11e7-804a-dbdb7a18e9ad.jpg)   
_Boost converter simulation_

To compare the simulation results with the "real world" the boost converter was also designed as hardware.

![Boost Converter Board Design](https://user-images.githubusercontent.com/32700804/31432941-3c1b7852-ae78-11e7-8944-d00e3ba95d4f.jpg)   
_Boost converter board design_

In the following figures the results of the simulation compared to the oscilloscope are shown.

![Simulation Result Boost Converter Half to Full Load](https://user-images.githubusercontent.com/32700804/31432957-46e4f8a8-ae78-11e7-936a-954dd4a677d7.jpg)   
_Simulation result boost converter half to full load_

![Measurement Results Boost Converter Half to Full Load](https://user-images.githubusercontent.com/32700804/31432973-4f21953a-ae78-11e7-9e6c-dd8be1c2d4e5.jpg)   
_Measurement results boost converter half to full load_

Another project where we are working on is the E-cigarette. The task is to control the temperature of the heating coil via the thermal behavior of the resistance of the heating coil. Therefore the current through the coil is measured. (Detailed explanations see project overview EZITROL)
In a first approach a PROFET-TM BTS50050 is used to drive the coil and measure the current through the coil. To simulate the coil with a PTC behavior following circuit is used.

![E Cigarette schematic](https://user-images.githubusercontent.com/32700804/31432989-56df3912-ae78-11e7-8892-f62bf3cc9dae.jpg)   
_E cigarette schematic_

The switch on behavior is similar to a PT1 system. Therefore the output voltage of the PROFET-TM is connected to a PT1 simulation block. To get the resulting temperature the output of the PT1 block is boosted. To influence the coil resistance a voltage source in placed in series to the coil. This voltage source changes its output depending on the temperature. The current is measured via the sense pin IS of the PROFET-TM. 

The simulation results of a unit step at the input IN of the PROFET-TM can be seen in the next figure.

![Simulation Result Of The E-Cigarette Power Stage](https://user-images.githubusercontent.com/32700804/31433018-63c87486-ae78-11e7-982d-e7e41f279f7a.jpg)   
_Simulation result Of The E-cigarette power stage_

In the next phase it is planned to verify all the peripherals of the XMC's models as well as to design and implement more circuits and fill the simulator with more content. All the different circuits can be found on the [Infineon Homepage](https://www.infineon.com/cms/en/tools/landing/ifxdesigner.html?intc=0520029ifxd).