# Ahmed Ashraf Awan

**Digital design and verification · M.Sc. Electronics and Communication Engineering, University of Oulu**

I build and verify digital hardware, and I write the software that checks it.
Currently finishing an M.Sc. in Oulu, Finland, with a thesis in cooperation with
[Canatu](https://www.canatu.com/). **Graduating May 2027 — available full-time from June 2027.**

My interest sits where RTL meets measurement: constrained-random verification,
HLS, signal-processing pipelines taken from a MATLAB reference model down to a
timing-closed FPGA implementation — and, increasingly, the question of whether a
published result actually reproduces.

---

## Repositories

### Hardware and RTL

| Project | What it is |
|---|---|
| **[riscv-pipelined-core](https://github.com/Ahmed-Ashraf-Awan/riscv-pipelined-core)** | A five-stage pipelined RV32I processor in Verilog on an Altera DE board. Full EX/MEM and MEM/WB forwarding network, branch resolution for all six branch types plus `jal`/`jalr`, and a hand-steppable clock so the forwarding paths can be checked on real hardware. |
| **[led-tower-sorting-visualiser](https://github.com/Ahmed-Ashraf-Awan/led-tower-sorting-visualiser)** | 128 RGB LEDs on an Arduino Mega — 8 multiplexed common-cathode levels by 16 columns — redrawing after every swap of a bubble sort, so the algorithm is visible as it runs. Hand-routed DipTrace PCB. |

### Signal processing and optimisation

| Project | What it is |
|---|---|
| **[dc-link-voltage-estimation](https://github.com/Ahmed-Ashraf-Awan/dc-link-voltage-estimation)** | Kalman, tuned EKF, Wiener, NLMS, LS and RLS estimators recovering a converter's DC-link voltage from a noisy measurement — under a sampling interval that varies with switching frequency across 15–35 kHz, which is what breaks the usual fixed-`Ts` assumptions. |
| **[evolutionary-optimization-suite](https://github.com/Ahmed-Ashraf-Awan/evolutionary-optimization-suite)** | An adaptive GA whose mutation strength decays as the population converges, benchmarked against Standard GA, CMA-ES, DE, PSO and NSGA-II behind one interface and shared operators — so the comparison measures search strategy, not implementation differences. |

### Machine learning and systems

| Project | What it is |
|---|---|
| **[incident-desk](https://github.com/Ahmed-Ashraf-Awan/incident-desk)** | Multi-agent safety-incident triage, built on the Microsoft Agent Framework. Six agents turn a free-text report into a reviewer-ready packet — severity from a risk matrix, the governing policy clauses, a drafted action, an adversarial verification pass, then a human gate. No agent can write; the injection screen changes the *route*, not just the prompt. |
| **[drl-network-anomaly-detection](https://github.com/Ahmed-Ashraf-Awan/drl-network-anomaly-detection)** | Reproduction of a 2024 IEEE deep-RL intrusion-detection framework, plus the three models it is benchmarked against, on NSL-KDD, UNSW-NB15 and AWID. 88 logged runs, 67 numbered decisions, and an evaluation-methodology audit that found the reported gains do not survive multi-seed replication. |
| **[windows-laptop-diagnostics](https://github.com/Ahmed-Ashraf-Awan/windows-laptop-diagnostics)** | Two PowerShell scripts: a read-only system diagnostic, and a remediation script that takes a restore point and exports every registry key before it touches anything. |

> Some work isn't public: my M.Sc. thesis (in cooperation with Canatu) and a
> block floating point IQ compressor in Vitis HLS — both sit in private repos
> I'm glad to share on request. Not yet written up: a 64-tap FIR / 256-point FFT
> accelerator on Artix-7, 5G NR channel estimation carried to FPGA through
> Catapult HLS, and a matched-filter/CFAR radar detector. Happy to walk through
> any of it.

---

## What I work with

**Verification and synthesis** — SystemVerilog assertions, UVM, constrained-random
and coverage-driven verification, QuestaSim, Synopsys VCS, Design Compiler,
Cadence Genus, Design Vision

**FPGA and HLS** — Xilinx Vivado, Quartus Prime, Catapult HLS, IP core
integration, timing closure

**Mixed-signal** — Cadence Virtuoso, AMS simulation, Verilog-AMS and
real-number modelling, LTspice, OrCAD/PSpice, PVT corner simulation

**Embedded** — ARM Cortex-M, FreeRTOS, bare-metal firmware, real-time control

**Languages** — SystemVerilog, VHDL, Verilog, embedded C/C++, Python, MATLAB,
Tcl, shell

**Machine learning** — PyTorch, deep reinforcement learning, TinyML and
quantization-aware training for microcontroller targets

---

## Elsewhere

[LinkedIn](https://linkedin.com/in/ahmed-ashraf-awan) · ahmedashrafawan82@gmail.com

Oulu, Finland · English (full professional), Urdu and Punjabi (native), Finnish (beginner)
