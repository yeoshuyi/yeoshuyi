<div align="center">

# Hi, I'm Shu Yi

Computer Engineering student at NTU, mostly working on FPGAs, networking and Linux systems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yeoshuyi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/yeoshuyi)
[![Email](https://img.shields.io/badge/Email-yeos0074%40e.ntu.edu.sg-555555?style=flat-square&logo=gmail&logoColor=white)](mailto:yeos0074@e.ntu.edu.sg)

</div>

### About

- Right now I'm learning low-latency Ethernet on a retired cloud FPGA NIC.
- For my undergraduate research (URECA), I design small, low-power encryption cores on FPGA for CAN XL car networks, comparing Ascon with AES-GCM.
- I also help look after my programme's shared GPU server.

### Projects

**FPGA and networking**

| Project | What it is |
|---|---|
| [AS02MC04-BSP](https://github.com/yeoshuyi/AS02MC04-BSP) | Board support package for a retired Alibaba Cloud FPGA NIC: pinout, build scripts, 10G/25G Ethernet and PCIe examples. `Kintex UltraScale+` |
| [SoupBinEngine](https://github.com/yeoshuyi/SoupBinEngine) | Tick-to-trade engine for SGX derivatives on the same card, built on a cut-through 10G MAC/PCS (in progress). `Kintex UltraScale+` |
| Image convolution over GigE Vision | Streaming 3x3 image filters on an FPGA that start returning pixels as soon as they arrive |
| EtherCAT master in hardware | An FPGA EtherCAT master that drives a servo drive without a CPU |
| [6M-baud UART bridge](https://github.com/yeoshuyi/Custom-6M-Baud-UART-with-Speculative-FIFO) | My first FPGA project, a fast UART with a speculative FIFO. Rough, but it's how I got into this. `Spartan-7` |
| [AsconCAN](https://github.com/yeoshuyi/AsconCAN) | A rolled Ascon core that works through each frame one byte at a time to stay small and low-power. Against an AES-GCM core with the same interface, it uses about half the LUTs, 25% less dynamic power and reaches 229 MHz (URECA). `Spartan-7` |
| [VeriFloat](https://github.com/yeoshuyi/VeriFloat) | Bit-accurate models of custom number formats for checking arithmetic hardware, on PyPI |

**GPU and systems**

| Project | What it is |
|---|---|
| [Flipfloppers GPU Kernel Optimizer](https://github.com/yeoshuyi/Flipfloppers-GPU-Kernel-Optimizer) | Our team's winning entry at TikTok TechJam 2026, an AI agent loop that writes and checks CUDA kernels for a transformer |
| [REP Makers Compute Server](https://github.com/yeoshuyi/REP-Makers-Compute-Server) | Setup notes and fixes for the shared GPU server I help run |

**Other**

| Project | What it is |
|---|---|
| [Binary-Braille](https://github.com/yeoshuyi/Binary-Braille) | A wearable that turns speech and warning sounds into Braille and vibration |
| [RestaurantRush](https://github.com/yeoshuyi/RestaurantRush) | A turn-based restaurant game in Java, written for a course |

### Tools I use

**FPGAs**<br>
![AMD Kintex UltraScale+](https://img.shields.io/badge/AMD_Kintex_UltraScale%2B-3C3C3C?style=flat-square&logo=amd&logoColor=white)
![AMD Spartan-7](https://img.shields.io/badge/AMD_Spartan--7-3C3C3C?style=flat-square&logo=amd&logoColor=white)
![Intel Agilex 7](https://img.shields.io/badge/Intel_Agilex_7-3C3C3C?style=flat-square&logo=intel&logoColor=white)
![Intel Arria 10](https://img.shields.io/badge/Intel_Arria_10-3C3C3C?style=flat-square&logo=intel&logoColor=white)

**Toolchains**<br>
![Vivado](https://img.shields.io/badge/Vivado-3C3C3C?style=flat-square&logo=amd&logoColor=white)
![Quartus](https://img.shields.io/badge/Quartus-3C3C3C?style=flat-square&logo=intel&logoColor=white)
![Verilator](https://img.shields.io/badge/Verilator-3C3C3C?style=flat-square)
![cocotb](https://img.shields.io/badge/cocotb-3C3C3C?style=flat-square)

**Languages and systems**<br>
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-3C3C3C?style=flat-square)
![VHDL](https://img.shields.io/badge/VHDL-3C3C3C?style=flat-square)
![C++](https://img.shields.io/badge/C%2B%2B-3C3C3C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3C3C3C?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-3C3C3C?style=flat-square&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-3C3C3C?style=flat-square&logo=linux&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-3C3C3C?style=flat-square&logo=proxmox&logoColor=white)

<sub>Always happy to chat about FPGAs or homelab setups.</sub>
