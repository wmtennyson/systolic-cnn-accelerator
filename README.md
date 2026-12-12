# INT4 Systolic CNN Accelerator

**ECE 284 · Kang's Disciples**

| Submission folder | Contents |
|---|---|
| [Part1_Vanilla](Part1_Vanilla/) | Part 1, Steps 1 to 4: VGG16 quantization-aware training, RTL core, testbench and verification |
| [Part2_Diff_Processing](Part2_Diff_Processing/) | Part 2: differential processing of four video frames |
| [Part3_Alphas](Part3_Alphas/) | Part 1, Step 6: seven alphas and the integrated build |
| [Part4_docs](Part4_docs/) | Part 1, Step 5 (FPGA report) and Part 3: report, poster and progress report |

## Folder layout

```
ECE284_Team_KangsDisciples/
├── Part1_Vanilla/
│   ├── software/            VGG16 quantization-aware training
│   ├── hardware/
│   │   ├── verilog/         design files + core_tb.v
│   │   ├── sim/             filelist, activation.txt, weight_kij0-8.txt, psum.txt
│   │   └── synth/           Quartus script and reports
│   └── verification/        extra cocotb testbench
├── Part2_Diff_Processing/
│   ├── verilog/             design files + core_tb.v
│   └── sim/                 filelist, stimulus, expected outputs, gen_diff.py
├── Part3_Alphas/            one folder per alpha, each with software/ and/or hardware/
└── Part4_docs/              report, poster, progress report, FPGA report
```

Each folder has a README.md that says what is in it.

## How to run the hardware

Every hardware folder works on its own and runs from its `sim/` folder. `filelist` lists paths relative to `sim/` (`../verilog/...`), and the testbenches open their data files relative to `sim/`. Before running the hardware simulations, execute the following commands to set up the simulation aliases:

```bash
alias iveri="iverilog -g2012 -o compiled -c"
alias irun="vvp compiled"
alias wave="gtkwave"
```

Then navigate to the desired simulation directory and run:

```bash
cd Part1_Vanilla/hardware/sim  # or Part2_Diff_Processing/sim, or Part3_Alphas/<alpha>/hardware/sim
iveri filelist
irun
```
`Part3_Alphas/alpha_output_stationary` uses a cocotb testbench instead: `cd hardware/sim` and run `make`.

An FPGA inference accelerator built around an 8×8 two-dimensional systolic array for low-precision convolution. The project connects quantization-aware VGG16 training, integer reference modeling, RTL verification, and FPGA implementation targeting the Intel Cyclone IV GX.

**Status:** Final submission. Every hardware folder compiles and matches its expected outputs when run from `sim/`.

## Overview

The accelerator targets convolution with 4-bit activations and 4-bit weights. An adapted VGG16 layer with eight input channels and eight output channels serves as the initial workload, aligning its channel dimensions with the processing array.

The project spans:

- Quantization-aware training and model evaluation.
- Integer convolution modeling and stimulus generation.
- RTL design of the processing array, memory interfaces, and datapath.
- End-to-end simulation against software-generated reference outputs.
- FPGA synthesis, placement and routing, timing analysis, and power estimation.

## Architecture

The hardware architecture includes:

| Component | Function |
|-----------|----------|
| 8×8 systolic array | Parallel multiply-accumulate computation |
| Activation and weight scratchpads | Local operand storage |
| Partial-sum scratchpad | Intermediate and accumulated result storage |
| L0 buffer | Operand staging and delivery to the array |
| Output FIFO | Buffering array results before scratchpad writes |
| Special function unit | Partial-sum accumulation and ReLU |

The RTL hierarchy separates the processing logic from the scratchpad memories:

- `core.v` integrates the corelet and scratchpad memories for simulation.
- `corelet.v` contains the processing array, buffers, and special function unit, and serves as the FPGA synthesis target.

## Quantized Model

VGG16 is adapted for quantization-aware training using 4-bit input activations and 4-bit weights.

A selected convolution layer is reduced to eight input and eight output channels, with no batch normalization immediately following it. The selected layer provides the workload for hardware verification.

The software reference reconstructs the convolution output from quantized operands, applies the required scaling and ReLU, and compares the result with the captured input to the next layer.

### Targets

- Classification accuracy above 90%.
- At least one convolution layer with eight input and eight output channels.
- Maximum absolute reconstruction error below 1e-3.

## Verification

The verification flow connects the trained model to the RTL simulation:

1. Export quantized activations, weights, and expected outputs.
2. Load activation and weight scratchpads through the testbench.
3. Transfer kernel weights into the processing elements through L0.
4. Stage activations and execute the convolution.
5. Transfer partial sums through the output FIFO into scratchpad storage.
6. Accumulate partial sums and apply ReLU in the special function unit.
7. Compare hardware outputs against the software reference.

The target is zero mismatches between RTL results and the exported expected outputs.

### Extra
For extra verification the above flow was is also implemented with cocotb (see [Part1_Vanilla/verification](Part1_Vanilla/verification/)). Among other benefits, the use of cocotb allows for easier transfer of data between the software and hardware side, namely that the captured inputs can be directly saved as python (numpy) objects and then loaded in the testbench, as opposed to reading written files in verilog or systemverilog, which can be tedious.

## FPGA Implementation

| Setting | Target |
|---------|--------|
| FPGA family | Intel Cyclone IV GX |
| Device | EP4CGX150DF31I7AD |
| Toolchain | Quartus Prime 19.1 |
| Synthesis top level | `corelet` |
| Timing characterization | Slow corner |
| Power estimation | 20% input activity factor |

## Results

Vanilla design (`Part1_Vanilla`):

| Metric | Result |
|--------|--------|
| Model accuracy | 92.36% on the CIFAR-10 test set (best during training 92.45%) |
| Maximum software reconstruction error | 3.7e-8 |
| RTL output mismatches | 0 (all 16 output pixels match) |
| Slow-corner maximum frequency | 115.09 MHz (Slow 1200mV 100C model) |
| Estimated power | 218.37 mW core dynamic, 508.65 mW total (20% input toggle rate) |
| Logic utilization | 17,134 / 149,760 logic elements (11%) |
| Register utilization | 12,098 registers |
| DSP utilization | 0 of 720 embedded multipliers |

## Reproducibility

Training, stimulus generation, simulation and FPGA build steps are in the README of each folder.

## Acknowledgments

This project builds on concepts and development resources from UC San Diego's ECE 284 course. Attribution for any reused RTL, testbench templates, and third-party software will be included alongside the relevant files.
