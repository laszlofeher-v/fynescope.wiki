# Limitations

`fynescope` is a focused, open-source PC oscilloscope interface designed specifically for the PicoScope 2000B and 2000B MSO Series. It is developed and tested on **Ubuntu 24.04** and **Windows 11** using physical hardware (such as the PicoScope 2407B and 2206B MSO).

Compared to Pico Technology's official [PicoScope 7](https://www.picotech.com/oscilloscope/2000/picoscope-2000-overview) software suite, this page outlines current operational boundaries, intentional architectural trade-offs, and features that are not yet implemented.

---

## Platform & Hardware

- **PicoScope 2000B & 2000B MSO Series Only**: Hardware communication interfaces specifically with the `libps2000a` C SDK.
  - **Supported Models**: 2206B, 2206B MSO, 2207B, 2208B, 2405A, 2406B, 2407B, 2408B, and other 2000A/B/MSO variants.
  - **Unsupported Models**: Older 2000-series models (such as the 2104, 2105, 2202, 2203, 2204, 2205, 2204A, and 2205A) rely on the legacy `libps2000` driver and are **not** supported. While there are Go bindings present in the codebase for `libps3000(a)`, `libps4000(a)`, `libps5000(a)`, and `libps6000(a)`, they are not supported or tested. The build does not compile and does not link them.
- **Mixed-Signal (MSO) Capabilities**:
  - Digital channels (D0–D15) are supported on MSO variants (e.g., 2206B MSO), including configurable logic thresholds (TTL, CMOS, ECL, User custom), digital edge/pattern triggers, and channel stacking.
  - However, digital protocol decoding directly over digital channels (D0–D15) is not yet supported; current protocol decoders (UART and SPI) operate on the analog channel waveform traces.
- **No Native macOS Hardware Driver**: While the pure-Go frontend and simulator can be compiled and run on macOS using `-tags=demo`, native hardware acquisition via `libps2000a` is supported and tested only on **Linux** and **Windows**.

---

## Display & Navigation

- **English UI Only**: The graphical user interface is currently available exclusively in English; multi-language localization is not implemented.
- **Vertical Zoom Constraints**: While horizontal zoom and pan are provided through the independent **Time Zoom** window, vertical arbitrary zoom boxes or independent per-channel split viewports are not supported.
- **Single Active Plot Domain**: Only one primary domain raster (`f(t)`, `FFT`, `f(f)`, or `f(v)`) is displayed in the main viewport at a time, though the Time Zoom window can be opened simultaneously alongside `f(t)`.
- **Measurement Rulers & Reference Markers**:
  - Interactive measurement cursors (displaying absolute time, voltage, and frequency) and persistent reference points (displaying ΔT, ΔV, and ΔF) are fully supported.
  - However, draggable on-screen horizontal/vertical ruler bars and statistical measurement tracking tables are not implemented.

---

## Measurements & Automated Analysis

- **Limited Automated Waveform Measurements (No Auto-Setup)**:
  - **No automated hardware configuration**: No oscilloscope parameters (such as timebase, voltage range, or trigger level) are set or adjusted automatically — there is no automated "Auto-Setup" or "Auto-Scale" button.
  - **Basic calculated metrics only**: The application calculates only a small set of scalar waveform measurements from acquired samples: **Vmin, Vmax, Vpp, Vmean, Vrms, frequency, and period** (available via on-screen measurement cursors and the REST API at `/api/measurements`).
  - **No advanced statistical parameter suite**: PicoScope 7 offers dozens of automated measurements (such as rise time, fall time, duty cycle, pulse width, overshoot, preshoot, jitter, phase angle, and power factor), along with persistent on-screen measurement tables and statistical tracking (min, max, mean, standard deviation).
- **No DeepMeasure**: Cycle-by-cycle automated parameter extraction and statistical distribution analysis across millions of waveform cycles is not implemented.
- **No Mask Limit Testing**: Automated pass/fail mask limit testing against tolerance bands is not supported.
- **Virtual Channels**: Virtual channels support arbitrary mathematical expressions (`+`, `-`, `*`, `/`, trigonometric, logarithmic, exponential, and power functions) evaluated sample-by-sample on physical channels (`A`–`D`). Expression-based integration, differentiation, FFT-domain operations, and referencing other virtual channels are not yet supported.

---

## FFT / Spectrum Analyzer

- **Instantaneous Spectrum Only**: The FFT view displays the real-time instantaneous frequency spectrum with magnitude persistence. PicoScope 7's average, peak-hold, and minimum-hold spectrum accumulation modes are not available.
- **No Frequency-Domain Automated Measurements**: Automated frequency-domain parameter readouts (THD, THD+N, SNR, SINAD, IMD) are not calculated.
- **No Spectrum Buffer Navigation**: The FFT view displays the latest acquired frame without historical spectrum buffer storage or playback.

---

## Triggering

- **Hardware Trigger Modes**: Simple Edge, Advanced Edge, Window, Interval, Pulse Width, Window Pulse Width, Dropout, Window Dropout, Runt, Rise/Fall Time, and Digital MSO triggers are fully functional.
- **Complex Trigger is Experimental**: Multi-channel combinatorial logic triggering (AND logic evaluated across multiple analog channels with individual directions and window bounds) is experimental and subject to active hardware testing.
- **ETS Trigger Constraints**: In Equivalent Time Sampling (ETS) mode, triggering is restricted to Simple and Advanced edge triggers to maintain interleave timing integrity.

---

## Protocol Decoding

- **Supported Protocols**: Integrated serial decoding is implemented for **UART** and **SPI** directly from analog channel waveforms, with inline token rendering and framing error detection.
- **Additional Decoders**: Additional protocol decoders found in PicoScope 7 (such as I²C, CAN, CAN-FD, LIN, FlexRay, I²S, USB 1.1/2.0, 1-Wire, and Manchester) are currently not implemented.

---

## Waveform Storage & Export

- **Supported Export Formats**:
  - Full application and raster screenshot capture to **PNG** files.
  - Animated screen recordings to **GIF** files at 10 fps.
  - Waveform sample extraction in **CSV** and **JSON** formats via the HTTPS REST API (`/api/waveform`).
  - Arbitrary Waveform Generator (AWG) custom waveform buffer saving and loading in binary format.
- **Unsupported Formats**: Saving or opening proprietary PicoScope `.psdata` or `.mat` capture archives is not supported.
- **Deep History Buffer**: Navigating backward through a circular buffer of thousands of prior acquisitions is not available; the interface displays the most recently captured waveform buffer.

---

## Testing & Code Coverage

- **Low Automated Coverage in GUI & Entry Points**:
  - While core controllers, DSP math routines, settings serialization, and protocol decoders have high unit test coverage, the graphical interface layer (`gui/`, ~32% statement coverage) and top-level application orchestration (`main` / `fynescope`, ~14% statement coverage) have low automated unit test coverage.
  - Secondary entry points, including `cmd/fynescope-server` and the `web` streaming server, lack dedicated automated unit tests.
- **Hardware Driver Testing Constraints**:
  - Automated tests execute exclusively using software signal synthesis (`-tags=demo`) or C mock drivers (`-tags=sim`).
  - Direct CGo bindings (`ps2000a/`), physical USB communication quirks, and true analog front-end response cannot be exercised in CI without physical PicoScope hardware attached.
- **Reliance on Fuzzing & Manual Testing**:
  - To mitigate coverage gaps in the UI and state-machine transitions, stability validation relies heavily on the randomized UI stress fuzzer (see [Testing and Debugging](Testing-and-Debugging)) and comprehensive manual execution procedures (see [Manual Functional Testing](Manual-Functional-Testing)).
