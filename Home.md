Welcome to the **fynescope** wiki!

`fynescope` is a prototype graphical user interface and control Linux application for PicoScope 2000A Series PC Oscilloscopes. It is written in Go and based on the Fyne widget toolkit and the PicoScope 2000A series SDK.

## Key Features

Once the application is running, you can navigate between different visualization and control modes using the main tabs:

- **f(t)**: Standard time-domain oscilloscope view. Includes a **Time Zoom** window for a secondary wide-scale overview.
- **FFT**: Fast Fourier Transform view for frequency spectrum analysis, featuring logarithmic/linear axes and magnitude persistence.
- **f(f)**: Frequency response analysis (Bode plots). Perform automated frequency sweeps seamlessly integrating with external SCPI-compatible signal generators.
- **f(v)**: X-Y plotting mode for Lissajous figures or phase relationships.
- **Gen / ExtGen**: Built-in AWG or external SCPI signal generator controls.
- **Filters**: Built-in tabs for digital filters (FIR/IIR) with Zero Phase (FiltFilt) support, plus simple RLC filters in demo mode.
- **Virtual Channels**: Computed channels derived from physical channel data using arbitrary math expressions.
- **Decode**: Protocol decoding capabilities directly from the analog waveform data (e.g., UART, SPI).

## Navigation & Getting Around
- [Getting Started](Getting-Started)
- [Features and Controls](Features-and-Controls)
- [Trigger Modes](Trigger-Modes)
- [Protocol Decoding](Protocol-Decoding)
- [Virtual Channels](Virtual-Channels)
- [Web Server & Voice Control](Web-Server-and-Voice-Control)
- [Testing & Debugging](Testing-and-Debugging)

## Demo Mode
Don't have hardware yet? Fynescope features a **demo mode**, allowing you to explore the interface without physical hardware using the built-in software simulator.