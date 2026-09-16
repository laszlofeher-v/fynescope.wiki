# Generator Control (Demo Mode)

When `fynescope` is run in **demo mode** (using the `-demo` or `-sim` flags), it replaces the physical PicoScope's Arbitrary Waveform Generator (AWG) with a powerful, software-simulated multi-channel signal generator.

## Per-Channel Generators
Unlike physical hardware which typically only provides a single output generator, the demo mode features **independent signal generators for each active channel**. You can configure a sine wave on Channel A, a square wave on Channel B, and a PRBS sequence on Channel C, all running concurrently.

To access the generator controls, open the **Gen** tab. You will see sub-tabs for each channel (e.g., `Ch A`, `Ch B`) mapped to their respective trace colors.

## Basic Controls
The generator can be operated in two UI modes: **Analog** (simplified sliders) and **Digital** (precise 7-segment numerical inputs).
Check the **Digital** checkbox to unlock advanced features.

- **Wave Types**: Sine, Square, Triangle, RampUp, RampDown, SinC, Gaussian, HalfSine, and DcVoltage.
- **Amplitude & Offset**: Define the signal's peak amplitude and DC offset voltage.
- **Phase**: Set a static phase offset (in degrees) to easily simulate phase relationships between different channels (e.g., set Channel B to 90° for quadrature signals).

## Advanced Features

### Noise & Signal Integrity
You can simulate real-world signal degradation directly from the generator:
- **Noise**: Injects random voltage noise into the signal (specified in mV).
- **Phase Noise**: Simulates clock jitter and phase instability by continuously varying the phase angle (specified in degrees).
- **Rise/Fall Time**: For Square, RampUp, and RampDown waveforms, you can adjust the slew rate. This is specified as a percentage of the total wave period, allowing you to create trapezoidal waves instead of mathematically perfect infinite-bandwidth steps.

### Frequency Sweeps
Enable automated frequency sweeping by selecting a Sweep mode:
- **Sweep Modes**: `Up`, `Down`, `Up down`, or `Down up`.
- **Low / High**: Set the frequency boundaries for the sweep.
- **Step**: The frequency increment added at each interval.
- **Δt (Dwell Time)**: The amount of time the generator stays at a specific frequency before stepping to the next one.

### PRBS Operation
The generator supports a **PRBS** (Pseudo-Random Binary Sequence) operation mode. This replaces the standard waveform with a digital bitstream generated using a high-speed SplitMix64 hash algorithm.

### Trigger Calculation Mode
In the demo generator panel, you can adjust the simulator's internal **Trigger Calc** mode:
- **Interpolated**: Uses fast linear interpolation between discrete samples to find trigger crossings.
- **Fine-grained**: Evaluates the mathematical waveform function continuously at a sub-sample resolution. This is much more accurate for high-frequency signals relative to the sampling rate, but consumes more CPU power.

### Digital Port Pattern Generation (MSO Simulation)
When running in demo mode with digital channels enabled on Port 0 (`D0`–`D7`) or Port 1 (`D8`–`D15`), the simulator synthesizes synchronized multi-bit digital test patterns. These digital bitstreams transition concurrently with the analog generators, allowing you to test mixed-signal time alignment, MSO digital triggers, and "D0 at Bottom" channel stacking without hardware probes.
