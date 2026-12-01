# Joel Obinna-Eze

**Electrical & Computer Engineering @ UCalgary** · FPGA/RTL · Embedded systems · AI-assisted engineering tools

I build systems across the hardware/software boundary, from RTL running on physical hardware to tools that make simulation, debugging, and engineering data more reliable.

[LinkedIn](https://www.linkedin.com/in/joel-obinna-eze/) · [All repositories](https://github.com/JoelObinnaEze?tab=repositories)

## Selected projects

### [SiliconLM](https://github.com/JoelObinnaEze/siliconlm)

A compiler that turns trained transformer weights into fixed SystemVerilog arithmetic. The D32 model runs on a Tang Nano 20K with zero learned-parameter memory reads. All 4,770 matched FPGA benchmark requests agreed with the integer reference, and three routed SKY130 projection kernels passed DRC and LVS.

`Python` · `SystemVerilog` · `FPGA` · `Verilator` · `OpenROAD` · `SKY130`

[Board demo](https://github.com/JoelObinnaEze/siliconlm/blob/main/results/v2/respecialization.gif) · [Research report](https://github.com/JoelObinnaEze/siliconlm/blob/main/docs/research_report.md)

### [RTL Detective](https://github.com/JoelObinnaEze/rtl-detective)

An evidence-first RTL debugging agent. It compiles SystemVerilog with Verilator, detects cycle-level mismatches against executable reference models, uses NVIDIA Nemotron for bounded investigation and repair, then independently reruns the reproducer and locked regression suite.

`Python` · `FastAPI` · `SystemVerilog` · `Verilator` · `NVIDIA Nemotron`

[Live demo](https://rtl-detective.onrender.com) · [Repository](https://github.com/JoelObinnaEze/rtl-detective)

### [Rasterion — FPGA 2D Graphics Accelerator](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator)

A hardware-validated SystemVerilog graphics pipeline for a Tang Nano 20K with an RP2040 host. It renders autonomous Pong through a double-buffered SDRAM framebuffer to 640 × 480 DVI-compatible video. The final implementation closes timing at 162 MHz and is covered by 22 self-checking RTL and C tests.

`SystemVerilog` · `FPGA` · `SDRAM` · `RP2040` · `SPI` · `DVI`

[Hardware demo](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator/blob/main/media/pong-demo.mp4) · [Measured results](https://github.com/JoelObinnaEze/fpga-2d-graphics-accelerator#measured-implementation-results)

### LinkForge — Intelligent Wireline Link Validation SoC *(In progress)*

A collaborative wireline validation platform combining a pipelined Ibex RV32 processor, FPGA-based PRBS pattern generation and 9 × 9 phase-voltage margining, programmable analog equalization, and INT8 inference for preset selection. I lead FPGA/SoC development, bare-metal firmware and system integration, while supporting the receiver PCB and neural accelerator development.

`SystemVerilog` · `RISC-V` · `C/C++` · `FPGA` · `INT8` · `SPICE` · `CUDA`

### FluxDMA — High-Speed FPGA Data Acquisition & PCIe Accelerator *(Planned)*

A proposed CoaXPress frame grabber that would buffer camera data in DDR4 and stream it to a Linux host over PCIe using scatter-gather DMA and a custom Linux driver.

`FPGA` · `PCIe` · `DMA` · `DDR4` · `Linux`

## More engineering work

| Project | Engineering evidence |
|---|---|
| [RTL Impact Explorer](https://github.com/JoelObinnaEze/rtl-impact-explorer) | Traces signal drivers and loads across elaborated SystemVerilog designs using Verilator JSON and exports a self-contained interactive report. |
| [Embedded Telemetry Link](https://github.com/JoelObinnaEze/embedded-telemetry-link) | Implements heap-free C11 framing, CRC-16 validation, defensive parsing, and recovery after fragmented or corrupted input. |
| [AESO Generation Data Pipeline](https://github.com/JoelObinnaEze/aeso-generation-pipeline) | Provides replay-safe Python/DuckDB ingestion with deterministic quarantine and provenance, verified on 165,168 observations across 230 assets. |

## Technical focus

- **RTL and FPGA:** SystemVerilog, Verilator, SDRAM, CDC, synthesis, place-and-route, timing analysis
- **Embedded:** C, C++, STM32, RP2040, FreeRTOS, SPI, UART
- **Software and data:** Python, FastAPI, SQL, DuckDB, PostgreSQL, pytest, CI
