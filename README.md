# Joel Obinna-Eze

**Electrical & Computer Engineering at the University of Calgary** · FPGA and digital design · Computer architecture · Embedded systems

I build FPGA systems and write the firmware and verification tools that bring them up. My current projects cover model-specialized AI hardware, graphics pipelines, and wireline link validation.

I’m the Technical Coordinator for NSBE UCalgary and contribute to avionics with the Student Organization for Aerospace Research (SOAR).

[LinkedIn](https://www.linkedin.com/in/joel-obinna-eze/) · [All repositories](https://github.com/JoelObinnaEze?tab=repositories)

## Selected projects

### [SiliconLM — Model-Specialized AI Hardware](https://github.com/JoelObinnaEze/siliconlm)

Compiles trained transformer weights into fixed SystemVerilog arithmetic. All 4,770 benchmark requests matched the integer reference on a Tang Nano 20K, and three routed SKY130 projection kernels passed DRC and LVS.

*Next step — Scale to larger models and evaluate mixed-precision arithmetic.*

`SystemVerilog` · `Python` · `Verilator` · `OpenROAD` · `SKY130`

[Board demo](https://github.com/JoelObinnaEze/siliconlm/blob/main/results/v2/respecialization.gif) · [Research report](https://github.com/JoelObinnaEze/siliconlm/blob/main/docs/research_report.md)

### [RTL Detective — SystemVerilog Debugging and Verification](https://github.com/JoelObinnaEze/rtl-detective)

Uses Verilator and executable reference models to find cycle-level RTL failures. NVIDIA Nemotron proposes a fix, and the tool independently replays the failure case and runs a locked regression suite. All 10 FIFO and arbiter benchmark cases produced their expected outcomes.

*Next step — Reuse the regression tooling across my hardware projects.*

`SystemVerilog` · `Verilator` · `Python` · `NVIDIA Nemotron`

[Live demo](https://rtl-detective.onrender.com) · [Evaluation](https://github.com/JoelObinnaEze/rtl-detective/blob/main/docs/EVALUATION.md)

### [Rasterion — FPGA 2D Graphics Accelerator](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator)

Runs autonomous Pong on a Tang Nano 20K and RP2040, with a double-buffered SDRAM framebuffer and 640 × 480 DVI-compatible output. The FPGA memory controller closes timing at 162 MHz, and the project has 22 self-checking RTL and C tests.

*Next step — Add hardware triangle rasterization as the first stage of a 3D pipeline.*

`SystemVerilog` · `FPGA` · `SDRAM` · `RP2040` · `SPI` · `DVI`

[Hardware demo](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator/blob/main/media/pong-demo.mp4) · [Measured results](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator#measured-implementation-results)

### LinkForge — Wireline Link Validation SoC *(In progress)*

A team project to measure timing and voltage margin on a 1 Mb/s wireline link and test whether different equalizer presets recover a failing channel. I lead FPGA/SoC integration, Ibex RV32 firmware, and verification, and support receiver PCB and INT8 accelerator development.

*Next step — Bring up the physical bench and verify preset recovery before evaluating INT8 ranking.*

`SystemVerilog` · `RISC-V` · `C/C++` · `FPGA` · `SPICE` · `INT8`

### FluxDMA — FPGA Data Acquisition and PCIe Accelerator *(Planned)*

A planned CoaXPress frame grabber that would buffer camera data in DDR4 and transfer it over PCIe using scatter-gather DMA and a Linux driver.

`FPGA` · `PCIe` · `DMA` · `DDR4` · `Linux`

## Technical focus

- **Digital design and architecture** — SystemVerilog RTL, accelerator datapaths, memory arbitration, clock-domain crossings, and FPGA timing closure
- **Verification and physical design** — Verilator regressions, bit-exact reference models, and SKY130 place-and-route, DRC, and LVS
- **Embedded systems** — Bare-metal C/C++, RISC-V, STM32, RP2040, SPI, and UART
