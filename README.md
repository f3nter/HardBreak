# HardBreak - Hardware Hacking Wiki

This is a free and collaborative wiki about hardware hacking!

**🌐 Read the wiki: [hardbreak.wiki](https://www.hardbreak.wiki/)**

[<img src="https://www.hardbreak.wiki/assets/image-16.png" alt="HardBreak Wiki" width="310" height="291">](https://www.hardbreak.wiki/)

The goal of [HardBreak](https://www.hardbreak.wiki/) is to collect knowledge about Hardware Hacking / IoT hacking in one place. There are many great blogs about Hardware Hacking, but it is a rather unpleasant experience to search through multiple blogs in different formats to find the information you need. HardBreak aims to organize all information in one accessible and easy-to-use platform.

## Discord

🎉 **Join the HardBreak Discord Server!** 🎉

Join us here 👉 [https://discord.gg/AWVsKxJHvQ](https://discord.gg/AWVsKxJHvQ)

If you:

- Want to discuss hardware hacking and IoT security
- Share the project you are working on
- Have feedback or requests for new content on our wiki

Come be a part of our growing community of hardware hackers ⚡

> [!TIP]
> Hey! I'm Jonas Rosenberger, the creator of HardBreak. I'd love to hear your feedback or help out with any projects you're working on. Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/jonas-rosenberger-3276b1164/) or Discord (f_3nter)!

## Overview

- **[Introduction](https://www.hardbreak.wiki/introduction/how-to-start/)**
  In this chapter we give you guidance on how to start hardware hacking:
  - What first target device to choose
  - Essential tools to start with
  - [Methodology](https://www.hardbreak.wiki/introduction/quickstart/)
  - A hands-on [Case Study](https://www.hardbreak.wiki/introduction/case-study-led-to-a-cve-update/)
- **[Hardware Hacking](https://www.hardbreak.wiki/hardware-hacking/introduction/)**
  Top-down approach to follow and investigate your device
  - [Basics](https://www.hardbreak.wiki/hardware-hacking/basics/) (Hardware Tools, Software and Common Hardware Components)
  - [Reconnaissance](https://www.hardbreak.wiki/hardware-hacking/reconnaissance/) (OSINT, Board Analysis)
  - [Interface Interaction](https://www.hardbreak.wiki/hardware-hacking/interface-interaction/):
    - Introduction to different protocols: e.g., UART, JTAG, SWD, SPI, I2C...
    - How to identify and use those protocols
    - Extract firmware using debug protocols
  - [Bypass Security Mechanisms](https://www.hardbreak.wiki/hardware-hacking/bypassing-security/)
    - Introduction to [Voltage Glitching](https://www.hardbreak.wiki/hardware-hacking/bypassing-security/voltage-glitching/)
  - [How to analyze Firmware](https://www.hardbreak.wiki/hardware-hacking/analyze-firmware/)
- **[Network Analysis](https://www.hardbreak.wiki/network-analysis/introduction/)**
  - How to analyze protocols: [Reverse Engineering a drone](https://www.hardbreak.wiki/network-analysis/protocols/application-layer/proprietary-protocols/parrot-anafi-drone-reverse-engineering/)
- **[Radio Hacking](https://www.hardbreak.wiki/radio-hacking/introduction/)**
  - [Tools](https://www.hardbreak.wiki/radio-hacking/tools/) (RTL-SDR, Flipper Zero)
  - [Protocols](https://www.hardbreak.wiki/radio-hacking/protocols/) (RFID, NFC) and how to hack them
- **[Projects](https://www.hardbreak.wiki/projects/getting-a-persistent-root-shell-on-an-arlo-camera-with-a-pi-pico/)**
  - Getting a persistent root shell on an Arlo camera with a Pi Pico

## How You Can Contribute

We strongly encourage anyone interested to contribute their knowledge and insights. By sharing your discoveries or improving existing content, you help build a valuable resource for everyone.

To contribute:

- Submit a pull request to this repository. All wiki pages are Markdown files in the [`docs/`](docs/) folder.
- Or click the ✏️ **Edit this page** button on any page of [hardbreak.wiki](https://www.hardbreak.wiki/) to jump straight to that file on GitHub.
- Help us keep the content accurate: if you notice an error, please [open an issue](https://github.com/f3nter/HardBreak/issues) or reach out on [LinkedIn](https://www.linkedin.com/in/jonas-rosenberger-3276b1164/) or [X / Twitter](https://x.com/HardBreakWiki) so we can correct it quickly!

> [!NOTE]
> Reference the original source or blog whenever you include content from another author.

Check out our [Contribution Guide](https://www.hardbreak.wiki/contribute/how-to-contribute/) for a step-by-step tutorial to making your first pull request!

### Preview your changes locally

The wiki is built with [Zensical](https://zensical.org/). To see your changes before opening a pull request:

```bash
pip install -r requirements.txt
zensical serve
```

Then open [http://localhost:8000](http://localhost:8000) in your browser. New pages also need an entry in the `nav` section of `zensical.toml` to show up in the navigation.

## Important Disclaimers

> [!WARNING]
> While this wiki is built with the best knowledge and intentions from our contributors, it may contain errors. We encourage users to double-check any advice or strategies before applying them in practice. If you spot an issue, please help us by reporting it or making an edit!

## Educational Use Only

> [!CAUTION]
> The strategies and advice shared on this site are for educational and informational purposes only. They should not be used for any unlawful or harmful activities. We do not endorse or encourage any illegal or unethical conduct. Use the information here responsibly and at your own risk.
