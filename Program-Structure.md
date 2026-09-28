# Program Structure

`fynescope` is architected as a modular, layered Go application designed to interface with PicoScope 2000A Series and 2000A MSO Series PC Oscilloscopes, while maintaining a clear separation between the presentation layer, business logic, hardware abstraction, and device drivers.

---

## High-Level Architecture

```mermaid
graph TD
    subgraph App ["fynescope (Application Core)"]
        Main["main.go - Entry Point & Flags"]
    end

    subgraph GUI ["Presentation Layer (gui)"]
        Panels["Control Panels, Drawers & Tabs"]
        Rasters["f(t), FFT, f(f), f(v) Rasters"]
        DigitalRaster["Digital MSO Raster (D0-D15)"]
        TimeZoom["Time Zoom Window"]
        CustomWidgets["Widgets: disp7, disp16, selectscroll, tastybutton"]
        REST["HTTPS REST API Server (gui/api.go)"]
    end

    subgraph Control ["Business Logic (control)"]
        ScpDesc["Oscilloscope Descriptor"]
        Scheduler["State Machine Scheduler (scheduler.go)"]
        Triggers["Trigger Pipeline & MSO Digital Logic"]
        Filters["FIR/IIR Digital Filters & Zero Phase"]
        Measurements["Measurement Calculations"]
        SCPI["SCPI Interface Builder & Parser"]
    end

    subgraph Interface ["Hardware Abstraction (genericps)"]
        GenericAPI["Generic PicoScope Device Interface"]
        DeviceEnum["Device Enumeration & Variant Detection"]
    end

    subgraph Drivers ["Driver Layer (ps2000a, etc.)"]
        PS2000A["ps2000a CGo Wrapper (libps2000a)"]
        OtherDrivers["ps3000a, ps4000a stubs"]
    end

    subgraph Simulator ["Software Simulation (demo)"]
        PGS["Pure-Go Waveform Simulator"]
        DSG["Independent Per-Channel AWG"]
        DigSim["Digital Port Generator (D0-D15)"]
        RLCSim["RLC Circuit Simulator"]
    end

    subgraph MockDrivers ["C-Level Simulation (sim)"]
        CS["C-Level Mock Drivers (sim_c.go)"]
    end

    ExtGen["External SCPI Generator"]
    WebClient["Web Browser / Voice Client"]
    RESTClient["REST API Clients (Python, curl)"]

    Main --> GUI
    GUI --> Control
    Control --> Interface
    Interface --> Drivers
    Interface --> Simulator
    Drivers --> MockDrivers
    SCPI -.-> ExtGen
    REST -.-> RESTClient
    GUI -.-> WebClient
```

---

## Architecture Subsystems

### 1. Presentation Layer (`gui`)
Built using the [Fyne](https://fyne.io/) toolkit, the GUI is responsible for rendering waveforms, managing interactive panels, and dispatching user actions to the control layer:
- **Rasters**: High-performance software rasters for `f(t)` (time-domain analog + digital), `FFT` (frequency spectrum), `f(f)` (Bode plots), and `f(v)` (X-Y Lissajous).
- **Time Zoom**: Independent secondary viewport allowing simultaneous inspection of a full acquisition snapshot and an expanded, magnified segment.
- **Mixed-Signal UI (`digital_port_panel.go`, `digital_raster.go`)**: Manages Port 0 (`D0`–`D7`) and Port 1 (`D8`–`D15`), logic level threshold configuration, and "D0 at Bottom" stacking order.
- **Remote HTTPS REST API (`api.go`)**: Embedded HTTPS server (`-apiport`) providing full programmatic access to oscilloscope status, configuration, waveform data (JSON/CSV), measurements, screenshots, and natural language command dispatch.

### 2. Business Logic Layer (`control`)
The `control` package encapsulates the operational state and DSP pipelines:
- **State Machine Scheduler (`scheduler.go`)**: Continuously transitions through function-pointer-based states (`idle`, `prepare`, `run`). It orchestrates acquisition transitions between Block Mode, Streaming Mode, and ETS Mode without blocking the UI thread.
- **Trigger Pipeline (`trigger.go`)**: Manages parameter validation, threshold clamping (supporting 16-bit signed integer limits), rate-limited updates, and complex/digital trigger condition monitoring (`hasActiveDigitalTrigger`).
- **Digital Signal Processing**: Implements real-time lowpass, highpass, bandpass, and bandstop FIR/IIR filters, including bidirectional Zero-Phase (`FiltFilt`) filtering to prevent phase distortion.
- **Measurements**: Calculates automated metrics (Vpp, Vmin, Vmax, Vmean, Vrms, frequency, and period) across captured waveforms.

### 3. Hardware Abstraction Layer (`genericps`)
Defines the uniform device interface contract (`GenericPicoScope`).
- Decouples the control layer from driver-specific data types and constants.
- Standardizes voltage ranges, channel identifiers, trigger threshold conversions, timebase lookups, and acquisition modes across all physical and simulated backends.
- Retrieves and exposes device variant metadata during device enumeration (e.g., detecting MSO hardware and maximum sample rates).

### 4. Driver Layer (`ps2000a`)
Contains the CGo bindings that directly interface with the proprietary `libps2000a` shared libraries provided by Pico Technology.
- Manages raw memory buffers, C struct marshalling, and callback dispatch.
- Cross-platform support for both Linux (`gcc`) and Windows (`MinGW-w64`).

### 5. Simulation Layers (`demo` & `sim`)
- **Pure-Go Simulator (`demo`)**: Generates synthetic multi-channel analog signals, noise, digital MSO patterns, and simulates physical RLC filter networks without requiring CGo or external drivers.
- **C-Level Simulator (`sim`)**: Intercepts CGo function calls at the C driver boundary, validating that the driver wrapper and memory management logic behave identically to physical hardware.

---

## Build Tags Reference

```mermaid
flowchart LR
    Start([go build]) --> CheckTags{Build Tags?}
    
    CheckTags -- "None (Default)" --> LinkDrivers["Link PicoScope C Drivers"]
    LinkDrivers --> NativeBuild["Native Hardware Binary"]
    
    CheckTags -- "-tags=demo" --> ExcludeDrivers["Exclude CGo & Drivers"]
    ExcludeDrivers --> DemoSimulator["Link Pure-Go Simulator"]
    DemoSimulator --> DemoBuild["Hardware-Free Binary"]
    
    CheckTags -- "-tags=sim" --> MockDrivers["Compile C-Level Mocks"]
    MockDrivers --> SimBuild["C-Level Simulator Binary"]
    
    CheckTags -- "-tags=scpi" --> IncludeSCPI["Include SCPI Interface"]
    IncludeSCPI --> SCPIBuild["Binary with External Generator Control"]
    
    CheckTags -- "-tags=web" --> IncludeWeb["Include Web & Voice Server"]
    IncludeWeb --> WebBuild["Binary with Web Streaming & Voice Control"]

    CheckTags -- "-tags=remote" --> RemoteGUI["Dial netcontrol.Server
(no CGo, no drivers)"]
    RemoteGUI --> RemoteBuild["Remote GUI Client Binary"]

    CheckTags -- "server" --> ServerBuild["cmd/fynescope-server
(no Fyne, no gui)"]
```

| Tag | Purpose | Dependencies Required |
|---|---|---|
| *(none)* | Standard production build with native PicoScope hardware support | Go compiler, C compiler (GCC/MinGW), `libps2000a`, `libusb` |
| `demo` | Standalone simulator build | Standard Go compiler only (pure Go, no C compiler or drivers needed) |
| `sim` | Driver integration testing via CGo mock functions | Go compiler, C compiler |
| `scpi` | External SCPI signal generator communication | Included by default in full builds; can be omitted for smaller binary size |
| `web` | Live MJPEG web server and Web Speech API voice control | Standard Go network packages |
| `remote` | Remote GUI client — full Fyne UI connecting to a `fynescope-server` over TCP; no PicoScope SDK required | Standard Go network packages, Fyne |
