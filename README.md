# CMOS Inverter Design & Verification (SKY130A)

## 📌 Overview

This repository documents the end-to-end custom IC design and physical verification of a standard CMOS inverter built with the **SkyWater 130nm (SKY130A) open-source PDK**. The workflow spans transistor-level schematic capture, transient simulation, custom layout, Design Rule Check (DRC), and Layout Versus Schematic (LVS) verification using open-source EDA tools.

## 🎯 Goals

- Build a CMOS inverter using complementary PMOS and NMOS devices.
- Capture and review the transistor-level circuit schematic.
- Run transient simulations to verify logical inversion through input/output waveforms.
- Draw the physical layout following SKY130A foundry design rules.
- Run DRC to confirm the layout is free of geometric rule violations.
- Run LVS to confirm the extracted layout netlist matches the original schematic.

## 🛠️ Toolchain & Environment

- **OS:** Ubuntu Linux (running in Oracle VirtualBox)
- **Process Design Kit:** SKY130A
- **Schematic Capture:** Xschem
- **Circuit Simulator:** Ngspice
- **Layout & DRC:** Magic VLSI
- **LVS Verification:** Netgen

## ⚙️ Design Flow

1. **Schematic Capture:** Construct the CMOS inverter schematic in Xschem with PMOS and NMOS transistors.
2. **Simulation:** Stimulate the input and verify the inverted output response in Ngspice.
3. **Physical Layout:** Draft the inverter layout in Magic according to SKY130A layer and spacing rules.
4. **DRC Check:** Validate the layout geometry against foundry rules using Magic DRC.
5. **LVS Check:** Extract the layout netlist and compare it against the schematic netlist in Netgen.

## 📸 Results & Screenshots

The files below capture the outputs from each stage of the flow:

| File | Purpose |
|---|---|
| `inverter_schematic.png` | Transistor-level CMOS inverter schematic |
| `layout.png` | Custom physical layout in Magic |
| `waveform.png` | Input vs. output transient simulation waveforms |
| `drc_result.png` | Clean DRC verification output |
| `lvs_result.png` | Netgen LVS netlist match report |

*Note: Replace the example filenames above with the actual image filenames uploaded to your repository.*

## ✅ Verification Status

- **Schematic:** Completed and verified.
- **Simulation:** Correct inversion confirmed via transient waveforms.
- **DRC:** Passed with 0 design-rule violations.
- **LVS:** Passed with netlists matching uniquely.

## 📚 Takeaways

- Understanding CMOS inverter switching behavior at the transistor level.
- Hands-on experience with schematic capture and SPICE simulation.
- Drawing custom IC layouts using open-source EDA tools.
- Performing physical verification (DRC and LVS) on custom cells.

## 🚀 Next Steps

- Optimize transistor sizing (W/L ratios) for balanced rise and fall times.
- Measure propagation delay, rise/fall times, and power dissipation.
- Perform post-layout simulation with extracted parasitic capacitances.

## 📄 License

Created for academic and learning purposes. Please refer to the individual licenses of the SKY130A PDK and the open-source EDA tools used.
