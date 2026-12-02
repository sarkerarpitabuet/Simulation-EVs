# Simulation-EVs
Simulation of Mixed Electric and Conventional Vehicle Traffic Using SUMO

# Project Description
I developed a microscopic traffic simulation in SUMO to model mixed traffic consisting of Electric Vehicles (EVs) and Internal Combustion Engine Vehicles (ICEVs) at an urban intersection. I defined different vehicle types and configured EV-specific parameters, including battery capacity and emission classes, using SUMO's electric vehicle battery model. Also, I simulated vehicle movements under different traffic signal conditions to investigate electricity consumption, vehicle deceleration, and regenerative braking. Additionally, I exported simulation outputs in XML format, processed the data using Python, and visualized EV energy consumption and recovery patterns using Excel.

# Key activities
- Created and configured an urban intersection network using SUMO Netedit.
- Defined ICEV and EV vehicle types with different vehicle attributes.
- Configured EV battery capacity and emission parameters.
- Simulated traffic signal operations and vehicle braking behavior.
- Analyzed electricity consumption and regenerative braking energy.
- Extracted and converted SUMO XML simulation outputs into CSV using Python.
- Visualized and compared EV energy consumption patterns.

# Figure title: SUMO Simulation Configuration File (.sumocfg)

![EV](EV.png)

## EV Energy Consumption Pattern

![Energy Consumption over Time](Energy%20Consumption%20over%20time.png) 

The figure showcases the variation in electric vehicle (EV) energy consumption throughout the simulation period. Initially, energy consumption fluctuates considerably, exhibiting both positive and negative values. Negative values may indicate regenerative energy recovery during vehicle deceleration or braking. After that, the energy profile remains approximately zero for an extended period, indicating little or no recorded electrical energy consumption. Toward the end of the simulation, another period of increased energy consumption is observed, reaching a peak before gradually declining.

Overall, the energy consumption pattern demonstrates variations in electrical energy demand and potential regenerative energy recovery throughout the simulation.

