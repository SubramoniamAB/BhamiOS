<p align="center">
  <a href="https://bhamios.in/">
    <img src="https://bhamios.in/assets/bhami-512.28cd445222.png" alt="Bhami, the BhamiOS mascot" width="180">
  </a>
</p><h1 align="center">BhamiOS</h1>
<p align="center"><strong>A retro DOS-style operating system for RISC-V</strong></p>
<p align="center">
  <a href="https://bhamios.in/"><img alt="Official website" src="https://img.shields.io/badge/Website-bhamios.in-0969da"></a>
  <img alt="Architecture RV32" src="https://img.shields.io/badge/Architecture-RISC--V%20RV32-orange">
  <img alt="Language Rust" src="https://img.shields.io/badge/Language-Rust-b7410e">
  <img alt="Platform QEMU" src="https://img.shields.io/badge/Platform-QEMU-555555">
  <img alt="Distribution freeware" src="https://img.shields.io/badge/Distribution-Freeware-238636">
</p>
<p align="center"><strong><a href="https://bhamios.in/">Official website · Download · Documentation · Try the demo</a></strong></p>About
BhamiOS (codename DOS-P4) is a Rust-based, preemptive OS for 32-bit RISC-V. It combines a familiar DOS-like command environment with protected execution and inspectable system decisions. It is neither an MS-DOS-compatible OS nor a Linux replacement.

The four design pillars:
Principle	Meaning
Processor-native	Direct bare-metal execution
Predictable	Reproducible scheduling through event record/replay
Programmer-centric	Explicit execution and diagnostic visibility
Portable	Common kernel and ABI with board-specific support


Features
Component	Capability
Shell	DOS-inspired commands, numbered INT services and drive letters
Kernel	Preemption, privilege separation and PMP-based isolation
EXPERT	Forward-chaining rules with explanations for conclusions
BASIC / BAS2P4X	Interactive programming and packaging BASIC applications
EDIT / DEBUG	Full-screen editing and instruction-level debugging
DOS86	Interpretation of simple 8086 .COM programs
.P4X	Relocatable native application format
explain, trace, stats	Inspect decisions, events and system-call costs
NET	QEMU networking demonstrations


Who is it for?
- Students and educators exploring OS internals and RISC-V.
- Researchers investigating deterministic and explainable systems.
- Developers experimenting with rule-based AI, BASIC and retro computing.
- Embedded engineers evaluating concepts in emulation before future board ports.
Explore and download
Download BhamiOS from the official website
The website is the authoritative source for current releases, installation instructions, checksums, documentation and licensing. The interactive terminal on the site replays recorded OS output; it is not a live emulator.

BhamiOS currently runs on QEMU's RV32 virt machine. For Ubuntu, install the emulator with:
sudo apt install qemu-system-misc
qemu-system-riscv32 --version
Download the current archive from the official website, verify its published SHA-256 checksum, extract it and follow the included quick-start guide. Use ./run.sh on Linux, then enter help at the BhamiOS prompt.

For current package names, networking options and other host platforms, consult the website.
Platform roadmap
QEMU is the available target. ESP32-P4, ESP32-C3, ESP32-C6 and Raspberry Pi Pico 2 (RP2350) are planned hardware ports, not supported targets in the current binary release.
Distribution and licensing
The current binary distribution is governed by the BhamiOS Freeware Binary License 1.0. Personal, educational, research and evaluation use is free; commercial use, redistribution and modification require permission. Refer to the complete license on the official website.

This public GitHub repository is a product information and discovery page, not a source-code repository or binary mirror. It does not grant an open-source license to BhamiOS.
Contact
- Official website: bhamios.in
- Questions and feedback: contact@bhamios.in
<p align="center"><strong>BhamiOS</strong> · <a href="https://bhamios.in/">Explore the operating system</a></p>
<p align="center">Copyright © 2026 Subramoniam AB and Aadithiyaa S. All rights reserved.</p>
