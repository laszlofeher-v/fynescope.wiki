# Demo Mode Overview

Fynescope features a powerful built-in **Demo Mode** that allows you to explore the application's interface, test complex triggers, and perform signal analysis entirely without physical PicoScope hardware.

## How to Run
Any build of Fynescope can be run in demo mode. However, compiling specifically with the `demo` build tag results in a binary that completely drops any software and hardware PicoScope dependencies, making it strictly a standalone demo program.

To start Fynescope in demo mode, run:
```bash
./fynescope -demo
```

### Simulator vs. Pure Demo
There are two distinct simulation layers available:
- **`-demo`**: A pure-Go simulator that bypasses the C-bindings completely. This is the fastest and easiest way to test the UI and signal processing logic.
- **`-sim`**: A C-level hardware simulator (must be compiled with `-tags=sim`). This mimics the exact API calls of the PicoScope C driver, providing a highly accurate simulation of the hardware's internal state machine, memory buffers, and callback structures.

You can also specify the number of simulated channels (1 to 4) using the `-chcount` flag (e.g., `./fynescope -demo -chcount=4`).

## Key Demo Mode Features

### 1. Per-Channel Signal Generators
Unlike physical hardware which typically has a single signal generator, demo mode provides **independent signal generators for every active channel**.
- Accessed via the **Gen** tab.
- Supports Sine, Square, Triangle, PRBS (infinitely non-repeating), and more.
- Allows injection of **Voltage Noise** and **Phase Noise** for signal integrity testing.
- Allows phase shifting between channels to test quadrature signals or Lissajous figures in f(v) mode.
- *(See the [Generator Control (Demo Mode)](Generator-Control-(Demo)) page for full details.)*

### 2. High-Fidelity Trigger Simulation
The simulator accurately mimics the hardware trigger pipelines:
- **AC Coupling**: The simulator accurately models AC coupling by processing the generated signals through a 1 Hz highpass filter before trigger evaluation.
- **Advanced & Complex Triggers**: Window triggering (Enter/Exit rules), Interval, Pulse Width, and multi-channel logic (AND) are evaluated with sample-precision or even sub-sample precision depending on the **Trigger Calc** setting in the generator panel.

### 3. RLC Filter Simulation & Generator Dispatch
Demo mode exclusively includes an **RLC Filter** tab.
This allows you to simulate simple Resistor-Inductor-Capacitor circuits on the generated signals, providing an interactive way to study analog lowpass, highpass, bandpass, and bandstop filter responses directly on the screen.

**Generator Dispatch (Routing):**
Within the RLC Filter tab, you will find a **Generator Source** dropdown for each channel. This powerful feature allows you to decouple a channel from its default generator and route the signal from *any* other channel's generator into it. 
- **Compare Filter Responses:** Route "Gen A" into both Channel A and Channel B. Keep Channel A unfiltered as a reference, and apply an RLC lowpass filter to Channel B to visually compare the phase shift and attenuation in real-time.
- **Multicast Signals:** Dispatch a single complex waveform (e.g., a frequency sweep or a noisy PRBS sequence) across all 4 channels simultaneously, each with different RLC circuit configurations.

### 4. Automated UI Testing (Fuzzing)
Because demo mode requires no hardware, it serves as the foundation for Fynescope's automated test suite. The built-in UI fuzzer (activated via `go test`) uses demo mode to rapidly simulate randomized user interactions (clicks, drags, scrolling) to ensure application stability and catch race conditions. *(See [Testing and Debugging](Testing-and-Debugging) for more info.)*