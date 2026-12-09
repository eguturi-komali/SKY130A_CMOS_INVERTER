# CMOS Inverter Implementation and Physical Verification Using SKY130A

## Overview

This project focuses on the design, simulation, layout implementation, and physical verification of a CMOS inverter using the **SkyWater 130nm (SKY130A) open-source Process Design Kit (PDK)**.

The complete design process is carried out using open-source VLSI tools, starting from transistor-level schematic development and circuit simulation to physical layout creation and verification through Design Rule Check (DRC) and Layout Versus Schematic (LVS).

## Project Objectives

- Implement a CMOS inverter using complementary PMOS and NMOS transistors.
- Develop the circuit schematic at the transistor level.
- Analyze inverter functionality through transient analysis and waveform observation.
- Create a physical layout based on SKY130A technology specifications.
- Check layout compliance using Design Rule Check (DRC).
- Verify the consistency between the schematic and physical layout using LVS.

## Tools and Technologies

- **Operating System:** Ubuntu Linux (Oracle VirtualBox)
- **Technology Node:** SkyWater 130nm (SKY130A)
- **Schematic Design:** Xschem
- **Circuit Simulation:** Ngspice
- **Layout Design and DRC:** Magic VLSI
- **LVS Verification:** Netgen

## Implementation Methodology

1. **Circuit Design:** Designed the CMOS inverter circuit in Xschem by connecting PMOS and NMOS transistors in the required configuration.

2. **Functional Simulation:** Applied an input signal and performed transient analysis using Ngspice to examine the corresponding output response and confirm inverter operation.

3. **Layout Development:** Implemented the physical representation of the inverter in Magic VLSI while following the SKY130A technology specifications.

4. **Design Rule Verification:** Executed DRC checks in Magic to identify and eliminate any layout geometry or spacing violations.

5. **Schematic-to-Layout Comparison:** Used Netgen to extract and compare the layout netlist with the reference schematic netlist to ensure design consistency.



## Project Outcomes

- **Schematic Design:** Successfully created and checked the transistor-level circuit.
- **Simulation:** Verified the inverter's logical operation through input and output waveforms.
- **DRC Verification:** Achieved a clean layout with zero reported design-rule violations.
- **LVS Verification:** Obtained a successful match between the schematic and extracted layout netlists.
