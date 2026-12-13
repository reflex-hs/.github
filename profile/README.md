<div align="center">

# Reflex Hardware Security

**Hardware security for Physical AI — firmware, embedded devices and on-device AI.**

**English** ｜ [日本語](https://github.com/reflex-hs/.github/blob/main/profile/README.ja.md)


<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/scenes/hero-firmware-analysis@2x.png" width="720" alt="Dumping a SPI flash and finding a bug in the firmware">

<a href="https://reflex-hs.jp"><img src="https://img.shields.io/badge/web-reflex--hs.jp-6d58f0?style=flat-square" alt="web"></a> <a href="https://x.com/reflex_hwsec"><img src="https://img.shields.io/badge/X-@reflex__hwsec-17172b?style=flat-square" alt="X"></a> <a href="https://pypi.org/project/hwntools/"><img src="https://img.shields.io/badge/PyPI-hwntools-8b77ff?style=flat-square" alt="PyPI"></a>

</div>

---

We look for vulnerabilities in hardware: robots, IoT devices, edge AI cameras and the firmware inside them. We work on real devices and at a low level — pulling firmware off the board, checking debug ports, reverse engineering binaries.

<p align="center">
<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/router@2x.png" width="72" alt="router"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/ip-camera@2x.png" width="72" alt="IP camera"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/robot-arm@2x.png" width="72" alt="robot arm"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/drone@2x.png" width="72" alt="drone"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/car-ecu@2x.png" width="72" alt="car ECU"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/smart-lock@2x.png" width="72" alt="smart lock">
</p>

One of the tools we use in that work is open source here.

## 🛡️ Vulnerabilities reported to

Google · Meta · OpenAI · LINE · Supabase · Dokploy · Dokku · Lemmy · Homarr · Komodo

## 🗺️ Product

**[Reflex Atlas](https://reflex-hs.jp/en/atlas/)** — engagement and findings management for pentest and hardware security teams. Link engagements, devices, findings and tasks; track severity, CVSS, CWE and reproduction steps; connect your AI over MCP. Early access is open and free.

## 🔧 Tool

| Repository | What it does |
| --- | --- |
| [hwntools](https://github.com/reflex-hs/hwntools) | pwntools for hardware — script UART, U-Boot, SPI flash, JTAG and firmware analysis in Python |

<p align="center">
<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/boards/pcb@2x.png" width="64" alt="circuit board"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/uart-adapter@2x.png" width="64" alt="UART adapter"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/boards/spi-flash@2x.png" width="64" alt="SPI flash"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/jtag-debugger@2x.png" width="64" alt="JTAG debugger"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/laptop@2x.png" width="64" alt="laptop">
</p>

## 📮 Contact

Security assessments of firmware, embedded devices and on-device AI, including preparation for the EU Cyber Resilience Act (CRA) and JC-STAR: [reflex-hs.jp](https://reflex-hs.jp).

For bugs and questions about hwntools, please open an [Issue](https://github.com/reflex-hs/hwntools/issues).

---

<p align="center"><sub>Illustrations: <a href="https://github.com/reflex-hs/reflex-design">Reflex Design</a> (CC BY 4.0)</sub></p>
