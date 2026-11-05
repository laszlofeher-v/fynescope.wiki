Welcome to the **fynescope** wiki!

`fynescope` is a cross-platform (Windows and Linux) graphical user interface and control application for PicoScope PC Oscilloscopes (specifically focusing on the PicoScope 2000B and 2000B MSO Series). It is written in Go, built on the [Fyne](https://fyne.io/) widget toolkit, and interfaces with hardware using the PicoScope 2000A SDK (`libps2000a`).

Whether connected to physical hardware or running offline in simulated demo mode, `fynescope` delivers a fast, responsive, and feature-rich oscilloscope experience.

---

## Key Features

Once the application is running, you can navigate between different visualization and control modes using the main tabs and toolbars:

- **Time-Domain Oscilloscope `f(t)`**: Multi-channel waveform capture, vertical and time divisions, linear and
sin(x)/x interpolation, persistence, and an independent **Time Zoom** window for simultaneous wide-scale and detail inspection.
- **Mixed-Signal (MSO) Support**: Digital channel visualization (D0–D15) for MSO models (e.g., 2206B MSO), digital edge and pattern triggers, configurable logic thresholds (TTL, CMOS, ECL, or custom levels), and flexible channel stacking ("D0 at Bottom").
- **Comprehensive Triggering**: Hardware and simulated support for Simple Edge, Advanced Edge, Window, Interval, Pulse Width, Window Pulse Width, Runt, Dropout, Window Dropout, Rise/Fall (Slew Rate), Logic, and Complex multi-channel triggers.
- **Protocol Decoding**: Built-in serial protocol decoding for **UART** and **SPI** directly from captured analog signals, complete with inline frame token overlays and error flags.
- **Spectrum Analyzer `FFT`**: Real-time frequency-domain analysis with linear and logarithmic frequency axes and magnitude persistence.
- **Frequency Response Analysis `f(f)` / Bode Plots**: Automated frequency sweeps with magnitude and phase response plots, auto-ranging (`-ff-auto-range`), and integration with the built-in AWG or external SCPI signal generators.
- **X-Y Mode `f(v)`**: Plot one channel against another to analyze phase relationships and Lissajous figures.
- **Virtual / Math Channels**: Create real-time computed channels from physical inputs using arbitrary mathematical expressions (e.g., `A + B`, `(A - B) / 2`, rectified signals, AM envelopes) evaluated sample-by-sample.
- **Digital & Analog Filters**: Real-time low-pass, high-pass, band-pass, and band-stop digital filters (FIR/IIR) with Zero-Phase (FiltFilt) capability, plus simulated RLC filters in demo mode.
- **Signal Generator / AWG**: Full control of built-in arbitrary waveform generators (sine, square, triangle, ramp, DC, noise, sweeps, and custom point/line drawing).
- **Multiscope (Multi-Instrument Sync)**: Network multiple independent oscilloscopes over TCP (`-multi`). Synchronize timebase, common trigger, and vertical scales from a central server to client scopes, coordinate acquisition start/stop in lockstep, and stream remote waveforms to overlay directly on the central f(t) raster.
- **Remote GUI (TCP Client/Server)**: Run the full oscilloscope UI on a separate machine from the hardware. `fynescope-server` (headless, hardware-only) exposes the PicoScope over TCP; `fynescope-remote` (`-tags remote`) renders the complete Fyne GUI remotely with no SDK installation required.
- **Remote HTTPS REST API**: Comprehensive REST API (`-apiport`, `-apiauth`) to query oscilloscope status, stream waveform data in JSON or CSV, adjust channel/timebase/trigger settings, compute measurements, capture screenshots, and execute commands.
- **Live Web Stream & Voice Control**: Live MJPEG video streaming to any modern web browser with hands-free voice commands via the Web Speech API (`-webport`).
- **Hardware-Free Demo Mode**: Built-in signal simulator generating multi-channel analog waveforms, digital patterns, sweeps, and noise — explore the full UI without physical hardware.

---

## Wiki Navigation & Table of Contents

- **[Getting Started](Getting-Started)**: Setup and build guides for Windows (MSYS2/MinGW), Linux (Ubuntu), and Raspberry Pi (ARM64), driver installation, build tags, and complete CLI flag reference.
- **[Features and Controls](Features-and-Controls)**: In-depth guide to interactive plotting, Time Zoom, MSO digital channels, measurement cursors, visual indicators, and media export (PNG/GIF).
- **[Multiscope](Multiscope)**: Multi-instrument synchronization and channel aggregation — coordinate acquisition across multiple oscilloscopes over TCP, broadcast timebase/trigger/channel settings, and render remote traces on a unified display.
- **[Trigger Modes](Trigger-Modes)**: Detailed explanations and configuration guidelines for Edge, Advanced, Window, Interval, Pulse Width, Window Pulse Width, Dropout, Window Dropout, Runt, Rise/Fall, Digital MSO, and Complex triggers.
- **[Remote GUI](Remote-GUI)**: Full interactive GUI split across two machines — `fynescope-server` runs next to the hardware (tested on 64-bit platforms including Raspberry Pi Zero 2 W); the remote client (`-tags remote`) renders the complete oscilloscope UI over TCP, with no PicoScope drivers needed on the display machine.
- **[Remote API](Remote-API)**: Complete reference for the HTTPS REST API (`-apiport`), including endpoint specifications, parameter schemas, JSON/CSV formats, and automation examples in `curl` and Python.
- **[Web Server & Voice Control](Web-Server-and-Voice-Control)**: Live MJPEG streaming and hands-free voice control via Web Speech API (`-webport`, `-webport-novoice`).
- **[Protocol Decoding](Protocol-Decoding)**: Configuring and running UART and SPI bus decoders from analog waveforms.
- **[Virtual Channels](Virtual-Channels)**: Defining custom math channels using arbitrary mathematical expressions.
- **[Resolution Increase](Resolution-Increase)**: Enhancing effective bit depth and preventing aliasing using Normal, High-Res (Average), Decimate, and Envelope Detect (ED) sampling modes.
- **[Demo Mode](Demo-Mode)**: Exploring the application without hardware using pure-Go (`-demo`) or C-driver mock (`-sim`) simulation layers.
- **[Generator Control (Demo)](Generator-Control-(Demo))**: Multi-channel simulated signal generators, noise injection, slew rates, and PRBS patterns.
- **[Program Structure](Program-Structure)**: High-level architectural breakdown of the GUI presentation layer, control state machine scheduler, generic device interface, and CGo driver bindings.
- **[Testing & Debugging](Testing-and-Debugging)**: Unit testing, CPU profiling, automated UI fuzz testing with dynamic calibration, and test coverage breakdown.
- **[Manual Functional Testing](Manual-Functional-Testing)**: Systematic manual verification procedures with preparation, run, and evaluation phases for time-domain f(t), X-Y mode f(v), FFT spectrum analysis, and Bode plots f(f).
- **[Limitations](Limitations)**: Honest comparison of current capabilities and limitations versus official PicoScope 7 software.
