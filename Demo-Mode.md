# Demo Mode Overview

Fynescope features a powerful built-in **Demo Mode** that allows you to explore the application's interface, test complex and digital triggers, design filters, and evaluate signal analysis pipelines entirely without physical PicoScope hardware.

---

## How to Run

Any build of Fynescope can be run in demo mode. Compiling specifically with the `demo` build tag results in a pure-Go binary that completely drops CGo and driver dependencies:

```bash
# Pure-Go demo mode (no drivers or PicoSDK required)
go run -tags=demo . -demo

# Or run from a compiled binary
./fynescope -demo
```

### Simulator vs. Pure Demo
There are two distinct simulation layers available:
- **`-demo`**: A pure-Go simulator that bypasses the CGo bindings completely. This is the fastest, most portable way to test the UI, DSP filters, triggers, and decoding logic.
- **`-sim`**: A C-level hardware simulator (must be compiled with `-tags=sim`). This mocks the exact API calls of the PicoScope `libps2000a` C driver, providing an accurate simulation of hardware state machines, memory buffers, and driver callback flows.

### Channel Count
You can specify the number of simulated analog channels (1 to 4) using the `-chcount` flag:
```bash
./fynescope -demo -chcount=4
```

---

## Key Demo Mode Features

### 1. Per-Channel Independent Signal Generators
Unlike physical hardware which typically provides a single shared function generator, demo mode provides **independent signal generators for every active channel**:
- Accessed via the **Gen** tab.
- Waveform types: Sine, Square, Triangle, RampUp, RampDown, Sinc, Gaussian, Half-Sine, DC, and PRBS.
- Noise Injection: Add controllable **Voltage Noise** (mV) and **Phase Noise** (jitter in degrees) to model real-world signal integrity challenges.
- Phase Shifting: Introduce arbitrary phase offsets between channels to test quadrature signals, Lissajous figures in `f(v)` mode, or multi-phase power simulations.
- *(See the [Generator Control (Demo Mode)](Generator-Control-(Demo)) guide for full details).*

### 2. Mixed-Signal (MSO) Digital Channel Simulation
Demo mode includes built-in simulation for 16 digital channels (`D0`–`D15`):
- **Digital Patterns**: Synthesizes synchronized digital clock and bus activity across Port 0 (`D0`–`D7`) and Port 1 (`D8`–`D15`).
- **Channel Stacking**: Test the **D0 at Bottom** stacking toggle and inspect digital raster rendering.
- **Digital Triggers**: Validate digital edge detection and multi-bit pattern triggers (`L`, `H`, `R`, `F`, `X`) combined with analog conditions.
- *(Note: In Demo Mode, physical hardware comparator threshold inputs are hidden as digital bitstreams are synthesized in software).*

### 3. High-Fidelity Trigger Simulation
The demo simulator accurately models hardware triggering behavior:
- **AC Coupling**: The simulator passes waveforms through a 1 Hz highpass filter before threshold evaluation, accurately replicating hardware AC coupling physics.
- **All Hardware Trigger Types**: Evaluates Edge, Advanced with Hysteresis, Window, Interval, Pulse Width, Window Pulse Width, Dropout, Window Dropout, Runt, and Rise/Fall Time triggers.
- **Trigger Calculation Fidelity**: Toggle between **Interpolated** (fast sample interpolation) and **Fine-grained** (continuous mathematical function evaluation at sub-sample resolution) in the generator panel.

### 4. RLC Filter Simulation & Generator Dispatch
Demo mode exclusively includes an interactive **RLC Filter** tab:
- Simulates physical Resistor-Inductor-Capacitor circuit networks on generated signals, allowing you to study lowpass, highpass, bandpass, and bandstop filter responses in real time.
- **Generator Dispatch (Routing)**: You can decouple a channel from its default signal generator and route the signal from *any* other channel's generator into it:
  - **Compare Filter Responses**: Route "Gen A" into both Channel A and Channel B. Keep Channel A unfiltered as a baseline reference, and apply an RLC lowpass filter to Channel B to visually compare real-time attenuation and phase shifts on the screen.
  - **Multicast Signals**: Dispatch a single complex waveform (such as a swept frequency or noisy PRBS) across all 4 channels simultaneously, each configured with different RLC circuit values.

### 5. Automated UI Testing & Fuzzing
Because demo mode requires no external hardware or physical probes, it serves as the foundation for Fynescope's automated UI test suite and fuzz testing engine. *(See [Testing and Debugging](Testing-and-Debugging) for details).*
