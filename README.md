# Awesome MSPM0 + MSPM33

A list of projects and tools for **MSPM0** (Arm Cortex-M0+) and **MSPM33** (Arm Cortex-M33) microcontrollers, made by students, hobbyists and engineers. Entries link to the author's own repository or website.

> **Unofficial.** This is a community list. It is not run, sponsored or endorsed by Texas Instruments. For official support use the [TI E2E forums](https://e2e.ti.com/).

**[Add your project](CONTRIBUTING.md)**: one line with a link, done in the browser in a few minutes. First projects are welcome.

## Contents

- [Get started](#get-started)
- Applications
  - [Robotics](#robotics)
  - [Displays and instruments](#displays-and-instruments)
  - [Games, music and experiments](#games-music-and-experiments)
- [CodeShift](#codeshift)
- [Drivers and libraries](#drivers-and-libraries)
- [Boards and hardware](#boards-and-hardware)
- [Templates and tools](#templates-and-tools)
- [Courses](#courses)
- [Talk to others](#talk-to-others)

## Get started

- [mspm0-sdk](https://github.com/TexasInstruments/mspm0-sdk) - TI's software kit for MSPM0.
- [mspm33-sdk](https://github.com/TexasInstruments/mspm33-sdk) - TI's software kit for MSPM33.

## Robotics

- [2024-NUEDC-H-TI_CAR](https://github.com/abcuer/2024-NUEDC-H-TI_CAR) - Car that drives a course by gyroscope, wheel encoders and line sensors, built for a 2024 student contest task. MSPM0G3507. (Chinese)
- [2025-Electronic-Design-Competition-E](https://github.com/MadGodBob/2025-Electronic-Design-Competition-E) - Car that follows a line and keeps aiming at a target, with an OpenMV camera. MSPM0G3507. (Chinese)
- [m0-line-tracing-car](https://github.com/09-25/m0-line-tracing-car) - Line-following car with 8 sensors, encoder feedback, motion sensor and OLED menu. MSPM0G3507. (Chinese)
- [mspm0-autonomous-rover](https://github.com/JennaC24/mspm0-autonomous-rover) - Robot car that finds its way through a maze with an ultrasonic sensor, or is steered by tilting a hand-held board. MSPM0G3507.
- [nuedc-2025-e-autonomous-aiming-car](https://github.com/teresasousa585-max/nuedc-2025-e-autonomous-aiming-car) - Line-following car with a camera-guided, two-axis laser pointer, using two MSPM0 chips. MSPM0G3519. (Chinese)

## Displays and instruments

- [FT001 pocket instrument](https://github.com/EussGaler/-FT001-MSPM0G3507-) - Pocket oscilloscope and function generator with an OLED screen. MSPM0G3507. (Chinese)
- [knexus-imu](https://github.com/Kai5erzz/knexus-imu) - Temperature-controlled motion sensor with CAN and UART output and a Windows app for calibration and 3D display. MSPM0G3507.
- [lenlab](https://github.com/kalanzun/lenlab_mspm0) - Turns a LaunchPad board into a lab instrument with voltmeter, oscilloscope and Bode plotter, run from a Python app. MSPM0G3507.
- [MSPM0G3507_FLUID](https://github.com/hhttiuui/MSPM0G3507_FLUID) - Fluid simulation on a 16×16 LED matrix; tilt the board and the fluid flows. MSPM0G3507. (Chinese)
- [MSPM33_ILI9341_Cockpit](https://github.com/hneelabh/MSPM33_ILI9341_Cockpit) - Digital speedometer with an animated needle on a color display. MSPM33C321x.
- [Sourceless_Ammeter_G3507](https://github.com/Kreeli/Sourceless_Ammeter_G3507) - AC ammeter that powers itself from the current it measures and shows the value on an OLED screen. MSPM0G3507. (Chinese)

## Games, music and experiments

- [CrickHit](https://github.com/devanshjoshi08/CrickHit) - Cricket batting game with sound on a color display, plus a custom circuit board and case; a university course project. MSPM0G3507.
- [digital-synthesizer](https://github.com/tguyenn/digital-synthesizer) - Electronic piano built from scratch, with magnetic key sensors and custom circuit boards; a university lab project. MSPM0G3507.
- [GBCProjector](https://github.com/ThroatyMumbo/GBCProjector) - Shows live Game Boy Color video on a TI DLP projector board, with a Raspberry Pi Pico 2 reading the screen signal. MSPM0G3507.
- [HardGPT](https://github.com/hemeshch/HardGPT) - Tiny language model that writes Shakespeare-like text on a 16x2 display, running entirely on the chip. MSPM0G3507.
- [LED Watch](https://github.com/roccovp3/LED_Watch) - Wristwatch that shows the time with 72 LEDs and fits in a standard watch case. MSPM0G3507.
- [MinQ-II](https://github.com/SanathM12/MinQ-II) - Desktop demonstrator that shows the idea of a quantum algorithm with lasers, polarizers, waveplates and servos. MSPM0G3507.

## CodeShift
  
## Drivers and libraries

- [ElegantDebug](https://github.com/WilliTourt/ElegantDebug) - Small C/C++ library for debug logs over UART or USB. MSPM0 and other chips.
- [embassy-msp](https://github.com/embassy-rs/embassy/tree/main/embassy-msp) - Rust hardware library for MSPM0 chips, part of the Embassy async framework. MSPM0.
- [m0-crypto](https://github.com/WeGoToMars/m0-crypto-lib) - Fast encryption and signature routines in assembly for Cortex-M0+ chips, with computer-checked proofs. Benchmarked on MSPM0L2228.
- [mspm0 for Ada](https://github.com/JeremyGrosser/mspm0) - Register definitions and small drivers for writing MSPM0 firmware in Ada or SPARK. MSPM0C, G and L series.
- [mspm0_a4988_lib](https://github.com/jancumps/mspm0_a4988_lib) - C++ driver for the A4988 stepper motor chip, with a linked example project. MSPM0.
- [MSPM0_Seesaw](https://github.com/mkadie/MSPM0_Seesaw) - Makes the chip act as an Adafruit Seesaw-compatible I2C button and pin expander, for CircuitPython and Arduino. MSPM0G3507.
- [ZLC_MSPM0_Peripheral_Library](https://github.com/ZhijianLi2003/ZLC_MSPM0_Peripheral_Library) - Peripheral library written for the 2024 Chinese student electronics contest. MSPM0G3507.
- [MSPM0 WS2811 timer driver w DMA](https://github.com/muxedup/mspm0-ws2811-timer-dma) - Driver for MSPM0L2228 using timer events and DMA to generate bit patterns for WS2811 LED controllers.
  
## Boards and hardware

- [easyL1105](https://github.com/shabaz123/easyL1105) - Simple development board and a smaller version, with circuit board files and a starter project for Keil or GCC. MSPM0L1105.
- [FemtoTrak](https://github.com/justinsso/elec-327-pico-balloon-project) - Solar-powered tracker board for small balloons, designed to send its position over amateur radio; a university course project. MSPM0G series.
- [kicad9-ti-mspm0-tutorial](https://github.com/pms67/kicad9-ti-mspm0-tutorial) - Board design files for the Phil's Lab KiCad 9 video tutorial. MSPM0.
- [meter_reader](https://github.com/magmastonealex/meter_reader) - Board that reads gas and water meters through their magnetic field and reports over CAN; the Rust firmware is at an early stage. MSPM0G3107.
- [snowflake](https://github.com/electrodonkey/snowflake) - Radio-controlled, coin-cell-powered Christmas decoration in the shape of a snowflake; board files only. MSPM0L1306.
- [WeAct MSPM0G3507 core board](https://github.com/WeActStudio/WeActStudio.MSPM0G3507CoreBoard) - Small development board with schematic, 3D model and a blink example. MSPM0G3507.

## Templates and tools

- [arduino-mspm0](https://github.com/tako0910/arduino-mspm0) - Arduino support for two LaunchPad boards, installed from the Arduino IDE board manager. MSPM0C1104 and MSPM0G3507.
- [fox-red-labs](https://github.com/Fox-Red-Labs/fox-red-labs) - Example code and benchmark results for many TI boards, with scripts to build and flash them. MSPM0, MSPM33 and other chips.
- [mspm0-lua](https://github.com/yiex/mspm0-lua) - Runs Lua scripts on the chip, with a Windows editor that uploads them over a serial cable. MSPM0G3507. (Chinese)
- [mspm0-skill](https://github.com/mc3545dada/mspm0-skill) - Instructions and scripts that let AI coding assistants set up, build, flash and debug MSPM0 projects. MSPM0G3507 and other MSPM0. (Chinese)
- [mspm0c1104sdsgr_ti](https://github.com/UNIT-Electronics-MX/mspm0c1104sdsgr_ti) - Project template with CMake, the GNU Arm toolchain and pyOCD. MSPM0C1104.
- [mspm0flash](https://github.com/kontron/mspm0flash) - Linux command-line tool that programs and checks a chip over I2C or UART through its built-in bootloader. MSPM0L series.
- [platform-ti-mspm0](https://github.com/Berkays/platform-ti-mspm0) - MSPM0 support for PlatformIO.
- [TI Chip Finder](https://chipfinder.insightme.org) - Connects AI assistants such as Claude or ChatGPT to TI part data and datasheets, to help pick a chip. Independent and unofficial, not by TI. MSPM0 and other TI chips.
- [TI Toolbox](https://github.com/zuoliangyu/ti-toolbox) - Windows app that converts projects between Code Composer Studio and Keil and checks that they still build. MSPM0. (Chinese)

## Courses

- [cmpe146-2026-MSPM0G3507](https://github.com/kammce/cmpe146-2026-MSPM0G3507) - Lab exercises for the course CmpE 146, in which students write GPIO, timer, SPI, I2C and ADC drivers in C++. MSPM0G3507.
- [Introduction to Embedded Systems using the MSPM0+](https://users.ece.utexas.edu/~valvano/mspm0/ebook/preface.htm) - Online textbook by Jonathan Valvano and Ramesh Yerraballi for an introductory university course. MSPM0G3507.

## Talk to others

- [Show and tell](../../discussions/categories/show-and-tell) - Show what you are building, also without code.
- [Q&A](../../discussions/categories/q-a) - Ask for help.
- [Ideas](../../discussions/categories/ideas) - Suggest something for this list.


## About this list

Most entries were picked from public repositories on GitHub without asking their authors first. If your project is listed and you want the text changed or the entry removed, open a pull request or post in [Ideas](../../discussions/categories/ideas).

Check a project's license before you reuse its code. Some linked projects have no license; ask their author first. The text of this list is under the [MIT License](LICENSE). MSPM0 and MSPM33 are names used by Texas Instruments for its products; they are used here only to say which chips the projects and tools are for.
