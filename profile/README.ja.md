<div align="center">

# Reflex Hardware Security

**Physical AI のためのハードウェアセキュリティ — ファームウェア、組込み機器、オンデバイス AI。**

[English](https://github.com/reflex-hs/.github/blob/main/profile/README.md) ｜ **日本語**


<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/scenes/hero-firmware-analysis@2x.png" width="720" alt="SPI フラッシュを吸い出し、ファームの中の不具合を見つける">

<a href="https://reflex-hs.jp"><img src="https://img.shields.io/badge/web-reflex--hs.jp-6d58f0?style=flat-square" alt="web"></a> <a href="https://x.com/reflex_hwsec"><img src="https://img.shields.io/badge/X-@reflex__hwsec-17172b?style=flat-square" alt="X"></a> <a href="https://pypi.org/project/hwntools/"><img src="https://img.shields.io/badge/PyPI-hwntools-8b77ff?style=flat-square" alt="PyPI"></a>

</div>

---

ロボット・IoT 機器・エッジ AI カメラなどのハードウェアと、その中のファームウェアの脆弱性を調べています。基板からのファームの取り出し、デバッグ用の入口の確認、バイナリの逆解析など、実機と低レイヤで確かめるのが私たちのやり方です。

<p align="center">
<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/router@2x.png" width="72" alt="router"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/ip-camera@2x.png" width="72" alt="IP camera"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/robot-arm@2x.png" width="72" alt="robot arm"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/drone@2x.png" width="72" alt="drone"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/car-ecu@2x.png" width="72" alt="car ECU"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/devices/smart-lock@2x.png" width="72" alt="smart lock">
</p>

その診断で使っている道具のひとつを、ここでオープンソースとして公開しています。

## 🛡️ 脆弱性を報告した企業・OSS

Google · Meta · OpenAI · LINE · Supabase · Dokploy · Dokku · Lemmy · Homarr · Komodo

## 🗺️ 製品

**[Reflex Atlas](https://reflex-hs.jp/atlas/)** — 脆弱性診断・ハードウェア診断のチームのための、案件と所見の管理ツール。案件・対象機器・所見・作業をつなげて管理し、深刻度・CVSS・CWE・再現手順を残せます。MCP で手元の AI ともつながります。先行利用の受け付け中（無料）。

## 🔧 道具

| リポジトリ | できること |
| --- | --- |
| [hwntools](https://github.com/reflex-hs/hwntools) | ハードウェア版の pwntools。UART・U-Boot・SPI フラッシュ・JTAG・ファームの解析を Python で書ける |

<p align="center">
<img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/boards/pcb@2x.png" width="64" alt="circuit board"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/uart-adapter@2x.png" width="64" alt="UART adapter"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/boards/spi-flash@2x.png" width="64" alt="SPI flash"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/jtag-debugger@2x.png" width="64" alt="JTAG debugger"> <img src="https://raw.githubusercontent.com/reflex-hs/reflex-design/main/png/tools/laptop@2x.png" width="64" alt="laptop">
</p>

## 📮 お問い合わせ

ファームウェア・組込み機器・オンデバイス AI の診断や、EU サイバーレジリエンス法（CRA）・JC-STAR への備えのご相談は [reflex-hs.jp](https://reflex-hs.jp) から。

hwntools の不具合や質問は、[Issue](https://github.com/reflex-hs/hwntools/issues) へどうぞ。

---

<p align="center"><sub>イラスト: <a href="https://github.com/reflex-hs/reflex-design">Reflex Design</a>（CC BY 4.0）</sub></p>
