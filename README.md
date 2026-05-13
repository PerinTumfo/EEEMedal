Embedded Graduation Medal PCB

A custom RP2040-based wearable PCB graduation medal designed for Electrical/Electronic Engineering students at Ho Technical University.

This project reimagines traditional academic regalia as a functional embedded system by combining PCB design, waveform generation, signal visualization, and wearable electronics into a single hardware platform.


---

Project Overview

Instead of using conventional graduation medals, this project creates a fully functional PCB-based medal integrating:

Embedded systems

Signal processing

DAC-generated waveform visualization

Compact wearable PCB design

Custom manufacturing workflows


Each medal is programmed uniquely for an individual student and generates a personalized oscilloscope waveform signature.


---

Core Features

RP2040 microcontroller platform

DAC-driven analog waveform generation

X-Y oscilloscope visualization output

Student-specific waveform encoding

Custom circular wearable PCB layout

Pogo-pin programming interface

Compact surface-mount design

Designed entirely in KiCad



---

How It Works

Each student's information is processed into a custom set of X-Y coordinate data points which are embedded directly into the RP2040 firmware.

The RP2040 streams this coordinate data digitally to the DAC subsystem, which converts it into synchronized analog X-axis and Y-axis waveforms.

The PCB exposes:

X output

Y output

Ground reference


When connected to an oscilloscope operating in X-Y mode, the medal generates a unique waveform pattern associated with the programmed student identity.

This creates a hardware-based symbolic identity system represented through electrical waveform visualization rather than traditional visible encoding methods.


---

Hardware Architecture

Main subsystems include:

RP2040 microcontroller

SPI flash memory

DAC signal generation stage

Oscillator circuitry

Surface-mount passive network

Oscilloscope output pads

Dedicated pogo-pin programming pads


The wearable medal intentionally omits a visible USB connector to preserve the physical design aesthetics. Firmware flashing is instead performed using an external pogo-pin programming interface.


---

Programming Interface

Programming is achieved through dedicated PCB test pads exposing:

USB D+

USB D-

Power

Ground


These pads interface with an external pogo-pin programming fixture connected to USB.


---

Design & Manufacturing

The PCB was designed with emphasis on:

Manufacturability

Dense component placement

Signal routing

Differential pair routing

Soldermask tolerances

Compact wearable layout

Assembly scalability


Planned production quantity:

Approximately 50 units



---

Project Goals

This project aims to:

Celebrate engineering through hardware design

Explore symbolic embedded identity systems

Combine wearable technology with PCB manufacturing

Create a memorable engineering artifact for graduating students

Demonstrate real-world embedded systems development workflows



---

Project Status

PCB design completed

Manufacturing preparation ongoing

RP2040 support provided by the Raspberry Pi Foundation

Seeking fabrication and assembly collaboration



---

Repository Structure

/kicad         -> PCB design files
/firmware      -> RP2040 firmware
/images        -> PCB renders and screenshots
/docs          -> Documentation
/gerbers       -> Manufacturing outputs


---

This project is intended for educational and research purposes.
