# Van Dinh Nghia

**Electronics & Telecommunications Engineering student** at Ho Chi Minh City University of Technology and Engineering. I take digital designs from RTL to a verified, signed-off implementation: synthesizable Verilog, functional verification, FPGA prototypes, and RTL-to-GDSII physical design with OpenROAD.

Open to internship opportunities in digital IC design, FPGA and physical design.

![Verilog](https://img.shields.io/badge/Verilog-RTL-1f6feb?style=flat-square)
![OpenROAD](https://img.shields.io/badge/OpenROAD-RTL--to--GDSII-2ea043?style=flat-square)
![Vivado](https://img.shields.io/badge/Xilinx-Vivado-e01f27?style=flat-square)
![Python](https://img.shields.io/badge/Python-scripting-3776ab?style=flat-square)

## Featured work

### [1D-CNN Accelerator ASIC — RTL to GDSII with OpenROAD](https://github.com/nghia226/cnn-accel-asic-flow)

Complete physical design of a 20-lane 1D-CNN inference accelerator with an AXI4-Lite interface and 4 hard SRAM macros (`fakeram45_1024x32`) on FreePDK45 / Nangate45: synthesis, macro floorplanning, placement, CTS, routing and RCX signoff. **515,343 standard cells + 4 macros (1.22M total instances), 1.085 mm² at 41.6 % utilization, 77.7 mW, fmax 158 MHz, 0 setup/hold violations, 0 DRC, 0 antenna**, post-CTS logic equivalence passed.

[Repository](https://github.com/nghia226/cnn-accel-asic-flow) · [Results](https://github.com/nghia226/cnn-accel-asic-flow/blob/main/docs/results.md) · [Flow walkthrough](https://github.com/nghia226/cnn-accel-asic-flow/blob/main/docs/flow.md)

<img src="https://raw.githubusercontent.com/nghia226/cnn-accel-asic-flow/main/images/layout_full.webp" width="480" alt="Routed 1D-CNN accelerator layout with power grid and 4 SRAM macros">

### [UART ASIC — RTL to GDSII with OpenROAD](https://github.com/nghia226/uart-asic-flow)

Complete physical design of an 8N1 UART on FreePDK45 / Nangate45: synthesis, floorplan, placement, CTS, routing and signoff. **590 standard cells, 999 µm² at 42.8 % utilization, 64 µW, fmax 411 MHz, 0 setup/hold violations, 0 DRC, 0 antenna**, logic equivalence passed.

[Repository](https://github.com/nghia226/uart-asic-flow) · [Results](https://github.com/nghia226/uart-asic-flow/blob/master/docs/results.md) · [Flow walkthrough](https://github.com/nghia226/uart-asic-flow/blob/master/docs/flow.md)

<img src="https://raw.githubusercontent.com/nghia226/uart-asic-flow/master/images/layout_full.webp" width="480" alt="Routed UART layout with power grid">

### [FPGA & AI Accelerator Portfolio](https://github.com/nghia226/fpga-portfolio)

INT8 1D-CNN inference accelerator on KV260 (98.31 % board-level accuracy, 100 MHz timing met, 0 DSP/BRAM) and a study of nine signed 16-bit multiplier architectures with multi-board UART validation (725 MHz, 114/114 tests passed).

### [Edge AI Portfolio](https://github.com/nghia226/ai-portfolio)

TinyML object detection on ESP32-CAM (97.96 % test accuracy, sub-1 s per frame) and quantized ECG classification deployed to KV260 (14,756/15,009 samples correct), covering dataset preparation, PTQ/QAT and automated evaluation.

## Toolbox

| Area | Tools and methods |
|---|---|
| RTL and verification | Verilog HDL, FSMs, pipelining, fixed-point arithmetic, self-checking testbenches, Icarus Verilog |
| Physical design | OpenROAD Flow Scripts, Cadence Encounter (coursework), KLayout, Nangate45 / GPDK045 |
| Synthesis | Yosys + ABC, Xilinx Vivado |
| FPGA | KV260, ZedBoard, Tang Nano |
| Edge AI | TensorFlow Lite, INT8 PTQ/QAT, Python |
| Scripting | Python, Tcl, Bash, Git |

## Education

**Ho Chi Minh City University of Technology and Engineering (HCMUTE)**
B.E. in Electronics and Telecommunications Engineering

## Contact

- Email: [dinhnghia22062005@gmail.com](mailto:dinhnghia22062005@gmail.com)
- Location: Ho Chi Minh City, Vietnam
