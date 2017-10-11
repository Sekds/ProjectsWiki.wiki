## Introduction	
Infineon Designer is the first online prototyping engine combining analog and digital simulation functionalities in an internet application. Requiring a web browser only, it is a perfect match for supporting customers in selecting the right product for a defined application. Infineon Designer works intuitively in a very short time and neither installation nor licenses are needed.

## Project Overview
The EAL task was to create and to simulate circuits. Therefore a lot of circuits application notes from the Infineon homepage where used. Also all circuits from the different projects of the EAL where implemented. For example the PINUS Board which is used to drive the motors of the drones.

\begin{figure}[H]
	\centering
	\includegraphics[width=0.7\textwidth]{grafics/PinusBoardSim.jpg}
	\caption{PINUS Board Simulation}
	\label{fig:PinusBoardSim}
\end{figure}
The unique feature of the Infineon Designer is the combination of the analog simulation and the digital simulation. During the project more and more XMC Spice models were available. To test these models, small circuits were made.

For example a simple boost converter with an XMC2Go Kit was created. The output voltage is controlled by the XMC. Therefore a PI controller was written in DAVE.

\begin{figure}[H]
	\centering
	\includegraphics[width=0.7\textwidth]{grafics/BoostConverterSim.jpg}
	\caption{Boost Converter Simulation}
	\label{fig:BoostConverterSim}
\end{figure}

To compare the simulation results with the "real world" the boost converter was also designed as hardware.
\begin{figure}[H]
	\centering
	\includegraphics[width=0.7\textwidth]{grafics/BoostConverterBoardDesign.jpg}
	\caption{Boost Converter Board Design}
	\label{fig:BoostConverterBoardDesign}
\end{figure}

In Fig. \ref{fig:SimulationResultBoostConverterHalfToFullLoad} and Fig. \ref{fig:MeasurementResultsBoostConverterHalfToFullLoad} the results of the simulation compared to the oscilloscope are shown.

\begin{minipage}{7cm}
\begin{figure}[H]
	\centering
	\includegraphics[width=1\textwidth]{grafics/SimulationResultBoostConverterHalfToFullLoad.jpg}
	\caption{Simulation Result Boost Converter Half To Full Load}
	\label{fig:SimulationResultBoostConverterHalfToFullLoad}
\end{figure}
\end{minipage}\hspace{1cm}
\begin{minipage}{7cm}
\begin{figure}[H]
	\centering
	\includegraphics[width=1\textwidth]{grafics/MeasurementResultsBoostConverterHalfToFullLoad.jpg}
	\caption{Measurement Results Boost Converter Half To Full Load}
	\label{fig:MeasurementResultsBoostConverterHalfToFullLoad}
\end{figure}
\end{minipage}\vspace{0.7cm}

Another project where we are working on is the E-cigarette. The task is to control the temperature of the heating coil via the thermal behavior of the resistance of the heating coil. Therefore the current through the coil is measured. (Detailed explanations see project overview EZITROL)
In a first approach a PROFET\textsuperscript{TM} BTS50050 is used to drive the coil and measure the current through the coil. To simulate the coil with a PTC behavior following circuit is used.

\begin{figure}[H]
	\centering
	\includegraphics[width=0.7\textwidth]{grafics/ECigraette.jpg}
	\caption{E Cigarette schematic}
	\label{fig:ECigraette}
\end{figure}

The switch on behavior is similar to a PT1 system. Therefore the output voltage of the PROFET\textsuperscript{TM} is connected to a PT1 simulation block. To get the resulting temperature the output of the PT1 block is boosted. To influence the coil resistance a voltage source in placed in series to the coil. This voltage source changes its output depending on the temperature. The current is measured via the sense pin IS of the PROFET\textsuperscript{TM}. 

The simulation results of a unit step at the input IN of the PROFET\textsuperscript{TM} can be seen in Fig. \ref{fig:SimulationResultOfTheECigarettePowerStage}. 
\begin{figure}[H]
	\centering
	\includegraphics[width=0.7\textwidth]{grafics/SimulationResultOfTheECigarettePowerStage.jpg}
	\caption{Simulation Result Of The E-Cigarette Power Stage}
	\label{fig:SimulationResultOfTheECigarettePowerStage}
\end{figure}

In the next phase it is planned to verify all the peripherals of the XMC's models as well as to design and implement more circuits and fill the simulator with more content.\newline\newline
All the different circuits can be found on the Infineon homepage: \\
\url{https://www.infineon.com/cms/en/tools/landing/ifxdesigner.html?intc=0520029ifxd}