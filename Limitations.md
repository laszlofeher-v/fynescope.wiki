# Limitations

`fynescope` is a focused, early-stage project. It is tested only on Ubuntu 24.04 using a PicoScope 2407B. Compared to the official [PicoScope 7](https://www.picotech.com/oscilloscope/2000/picoscope-2000-overview) software, the following features are **not** implemented. This list is not exhaustive — other differences may exist.

## Platform & Hardware

- **Linux only**: CGo bindings to the PicoScope driver are Linux-specific. Windows and macOS are not supported.
- **PicoScope 2000a Series only**: Tied to the `libps2000a` driver. Models requiring other drivers (like `libps2000` or PS3000-6000 series) are not fully supported by the primary frontend. *Note: Older models like the 2104, 2105, 2202, 2203, 2204, 2205, 2204A, and 2205A use the older `libps2000` library and are therefore NOT supported.*
- **No MSO support**: Digital channels on Mixed-Signal Oscilloscope variants are not implemented.
- **Single device only**: Using multiple PicoScope devices simultaneously is not supported.

## Display & Navigation

- **English only UI**: The application interface is available only in English; localization to other languages is not supported.
- **Vertical Zoom limits**: While horizontal magnification is supported via the Time Zoom feature, vertical zooming or arbitrary multi-viewport zooming is not available.
- **No rulers**: On-screen measurement rulers/cursors are not available.
- **No multiple viewports**: Only a single view of each signal domain is shown at a time.

## Measurements & Analysis

- **Limited measurements**: Only a small set of built-in measurements is provided. PicoScope 7 offers dozens of automated parameters (THD, SINAD, overshoot, phase, power factor, etc.).
- **No DeepMeasure**: Cycle-by-cycle statistical analysis across millions of samples is not available.
- **No mask testing**: Pass/fail mask limit testing for waveform validation is not supported.
- **Limited virtual channels**: Virtual channels support arbitrary math expressions over physical channels. Integrals, derivatives, FFT-domain operations, and referencing other virtual channels in expressions are not yet implemented.

## FFT / Spectrum Analyzer

- **No FFT display modes**: Only instantaneous FFT is shown. PicoScope 7 also offers average and peak-hold accumulation modes.
- **No spectrum measurements**: Frequency-domain automatic measurements (THD, THD+N, SNR, SINAD, IMD) are not available.
- **No spectrum masks**: Pass/fail mask limit testing in the frequency domain is not supported.
- **No spectrum buffer**: PicoScope 7 can store and replay thousands of spectrum snapshots; `fynescope` shows only the current frame.

## Triggering

- **No dropout / runt triggers**: Edge (Simple, Advanced), Window (with directional control: Enter/Exit/Any), Interval (Pulse Width filtering), and experimental multi-channel Complex triggering are fully implemented. Other advanced hardware modes such as dropout, runt, and logic triggers are not currently implemented.
- **Complex trigger is experimental**: See the [Trigger Modes](Trigger-Modes) section for details and known limitations.

## Protocol & Digital

- **No serial bus decoding**: Protocol analysis (UART, SPI, I²C, CAN, and the 39+ decoders in PicoScope 7) is not available.

## Waveform Management

- **No waveform buffer/storage**: Capturing and navigating through a history of thousands of waveforms is not supported.
- **No reference waveforms**: Storing and overlaying a previously captured waveform for comparison is not available.
- **No waveform export/import**: Saving or loading waveforms from disk (e.g., `.psdata`, `.csv`) is not implemented.

## Signal Generator

- **No arbitrary waveform generator (AWG)**: Only standard built-in waveforms (Sine, Square, Triangle, DC, PRBS, etc.) are supported; importing custom waveforms from CSV or drawing them by hand is not available.
