# Program Structure

`fynescope` is architected as a modular Go application designed to interface with PicoScope 2000A Series PC Oscilloscopes, while providing a hardware-agnostic presentation layer built with Fyne.

## High-Level Architecture

At a high level, the application separates the graphical user interface (GUI) from the underlying oscilloscope control logic and hardware drivers.

```mermaid
graph TD
    subgraph App ["fynescope (Main Application)"]
        Main["main.go - Entry Point"]
    end

    subgraph GUI ["Presentation Layer (gui)"]
        ControlPanel["Control Panels & Tabs"]
        Rasters["f(t), f(f), f(v) Rasters"]
        Widgets["Custom Widgets: disp7, selectscroll, etc."]
    end

    subgraph Control ["Business Logic (control)"]
        ScpDesc["Oscilloscope Descriptor"]
        Scheduler["State Machine Scheduler"]
        SCPI["SCPI Interface"]
    end

    subgraph Interface ["Hardware Abstraction (genericps)"]
        GenericAPI["Generic PicoScope Interface"]
    end

    subgraph Drivers ["Driver Layer (ps2000a, etc.)"]
        PS2000A["ps2000a CGo Wrapper"]
        OtherDrivers["ps3000a, ps4000a, etc."]
    end

    subgraph LIBPS ["Libps (libps2000a, etc.)"]
        USB["USB drivers"]
    end

    subgraph Simulator ["Simulation (demo)"]
        PGS["Pure Go Simulator"]
        DSG["Demo Signal Generator"]
    end

    subgraph SimulatorC ["Simulation (C)"]
        CS["C simulator"]
    end


    ExtGen["External Function Generator (Optional)"]

    Main --> GUI
    GUI --> Control
    Control --> Interface
    Interface --> Drivers
    Interface --> Simulator
    Drivers --> LIBPS
    Drivers --> SimulatorC
    SimulatorC -. "CGO" .-> Simulator
    SCPI -. "SCPI Commands" .-> ExtGen
```

### 1. Presentation Layer (`gui`, `disp7`, `selectscroll`, etc.)
The GUI is built using the Fyne toolkit. It defines the layout, panels, tabs (like Time Domain, FFT, Bode Plot), and custom interactive widgets. This layer translates user input into control commands and renders the active signal rasters.

### 2. Business Logic (`control`)
The `control` package manages the state of the oscilloscope. It utilizes a **State Machine Scheduler** (`scheduler.go`) that continuously loops through function-pointer-based states (such as `idle` or `prepare`). This scheduler safely orchestrates the transitions between different data acquisition modes (like Block Mode and Stream Mode) and handles the application of digital filters and measurements without blocking the main GUI thread.

### 3. Hardware Abstraction (`genericps`)
The `genericps` package acts as a universal interface layer. It abstracts away the differences between specific PicoScope models, providing a single, unified Go API for the `control` layer to interact with.

### 4. Driver Layer (`ps2000a`, etc.)
These packages contain the CGo bindings that directly interface with the proprietary `libps2000a` (and similar) C libraries provided by Pico Technology. 

## Build Tags: `demo` and `sim`

The application utilizes Go build tags to control how it interacts with hardware at compile time. This is particularly useful for development, testing, and CI/CD environments where physical oscilloscope hardware is not present.

```mermaid
flowchart LR
    Start([go build]) --> CheckTags{Build Tags?}
    
    CheckTags -- "None (Default)" --> LinkDrivers["Link PicoScope C Drivers"]
    LinkDrivers --> NativeBuild["Native Hardware Executable"]
    
    CheckTags -- "-tags=demo" --> ExcludeDrivers["Exclude C Drivers"]
    ExcludeDrivers --> DemoSimulator["Link Pure Go Demo Simulator"]
    DemoSimulator --> DemoBuild["Hardware-Free Executable"]
    
    CheckTags -- "-tags=sim" --> MockDrivers["Compile C-Level Mock Drivers"]
    MockDrivers --> SimBuild["C-Level Simulator Executable"]
    
    CheckTags -- "-tags=scpi" --> IncludeSCPI["Include SCPI Interface"]
    IncludeSCPI --> SCPIBuild["Executable with External Generator Control"]
    
    CheckTags -- "-tags=web" --> IncludeWeb["Include Web Server Engine"]
    IncludeWeb --> WebBuild["Executable with Web UI & Voice Control"]
```

### The `demo` Build Tag
When compiled with `-tags=demo`, the application **omits all CGo hardware drivers**. 
- It does not attempt to link against the proprietary `libps2000a` C libraries.
- Instead, it routes all data acquisition calls to the pure-Go software simulator located in the `demo` package.
- This allows the application to be built and run on systems that do not have the PicoScope SDK installed.

### The `sim` Build Tag
When compiled with `-tags=sim`, the application uses a **C-level mock of the PicoScope drivers**.
- Instead of excluding the driver packages entirely (like `demo`), the `sim` tag replaces the C function calls with Go-exported C functions (`sim_c.go`, `sim_wrappers.go`).
- This means the application still goes through the CGo boundary, but the API calls are intercepted and handled by a software simulator.
- The software simulator is the same as in demo mode except the function generator.
- This is useful for testing the exact driver integration layer and CGo boundaries without needing physical hardware, and is distinct from the pure-Go `demo` tag.

### The `emu` Build Tag (Experimental)
> [!WARNING]
> The `emu` build tag is **highly experimental** and not officially supported. Use it at your own risk.

When compiled with `-tags=emu`, the application attempts to map and translate API calls for various oscilloscope drivers (such as `ps2000`, `ps4000`, `ps5000`) down to the `ps2000a` SDK driver.
- It intercepts CGo calls intended for other scope models and forwards them to `libps2000a`, effectively "emulating" the other SDKs via the `ps2000a` driver backend.
- This allows developers to test the integration of other oscilloscope series by using a single driver (`ps2000a`), but may result in unpredictable behavior due to differences in driver constants, memory structures, and hardware capabilities.

### The `scpi` Build Tag
When compiled with `-tags=scpi`, the application includes the **SCPI Interface**.
- This tag enables the `-extgen` flag, allowing the application to interface with and control external signal generators using Standard Commands for Programmable Instruments (SCPI).
- If this tag is omitted, the SCPI parser and related logic are excluded from the binary, resulting in a slightly smaller executable size if external generator control is not needed.

### The `web` Build Tag
When compiled with `-tags=web`, the application includes an embedded **HTTPS Web Server Engine**.
- This enables the `-webport` and `-webport-novoice` flags, which spin up a local web server providing an MJPEG video stream of the active graphical user interface.
- It also optionally enables remote control of the oscilloscope via the **Web Speech API** (Voice Control).
- If this tag is omitted, the web server dependencies and endpoints are mocked with simple stubs, ensuring the application can still compile smoothly without importing the HTTP-related packages.
