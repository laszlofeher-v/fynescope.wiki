# Manual Functional Testing Specification

> Comprehensive manual functional verification procedures for `fynescope`, covering **Time-Domain Oscilloscope `f(t)`**, **X-Y Plotting `f(v)`**, **Spectrum Analyzer `FFT`**, and **Frequency Response Analysis `f(f)` (Bode Plots)**.

This document specifies the standard manual functional test procedures for validating the **Time-Domain Oscilloscope `f(t)`** subsystems of `fynescope`. It is designed for software qualification, hardware integration verification, and quality assurance regressions across both physical PicoScope hardware and simulated environments.

---

## 1. Test Methodology & Philosophy

Manual functional testing validates real-world operator interactions, graphical rendering fidelity, hardware acquisition control, measurement accuracy, and user experience under representative operating conditions.

### Test Step Structure

To ensure reproducibility and unambiguous validation, every test case strictly adheres to a three-phase structure:

1. **Preparation Phase**:

   - Setting up signal generation parameters (waveform, frequency, amplitude, offset, termination).
   - Physical cabling and routing to oscilloscope channel inputs.
   - Initial oscilloscope configuration (timebase, vertical range, coupling, probe attenuation, trigger settings).

   > [!NOTE]
   > Where a `Simple` trigger is configured in the preparation phase, if the noisy signal is not synchronized, set an `Advanced` trigger with the hysteresis needed for synchronisation.
   >
2. **Run Phase**:

   - Explicit step-by-step operator actions in the user interface (clicking controls, dragging interactive markers, scrolling numeric wheels, adjusting scales, triggering acquisitions).
3. **Evaluation Phase**:

   - Direct comparison between the **Expected Outcome** and the **Actual Result**.
   - Clear Pass/Fail criteria with explicit visual cues and quantitative tolerance bounds (e.g., division counts, graticule alignment, numerical cursor readouts).

---

## 2. Signal Generation Setup: External vs. Internal

Accurate functional testing requires an input stimulus. `fynescope` supports two signal sourcing methods:

```
[ External Generator (Preferred) ]  ──BNC Cable (50Ω)──► [ Scope Ch A / Ch B ]
                      OR
[ PicoScope Hardware AWG / Gen ]   ──BNC Loopback─────► [ Scope Ch A / Ch B ]
                      OR
[ Built-in Demo Generator (-demo) ] ──Software Buffer───► [ Virtual Ch A / Ch B ]
```

### Preferred Source: External (Non-Internal) Function Generator

> [!IMPORTANT]
> **Why External is Preferred**: An external, standalone function/arbitrary waveform generator (e.g., Rigol DG, Siglent SDG, Keysight etc.) is electrically and temporally independent of the oscilloscope host computer.

- **Cabling**: Connect the generator's 50Ω output via a shielded 50Ω BNC coaxial cable directly to the PicoScope **Channel A** (and **Channel B** using a 50Ω BNC T-splitter or dual-channel generator outputs for multi-channel tests).
- **Termination**: Use a 50Ω feed-through terminator at the oscilloscope input if operating above 10 MHz to avoid transmission line reflections. For low-frequency tests (< 1 MHz), high-impedance 1 MΩ termination is standard.

### Fallback Source: Internal Function Generator

If an external generator is not available, use the internal generator:

1. **Physical Hardware PicoScope AWG**:
   - Connect a short BNC cable from the oscilloscope's front-panel **Gen** / **AWG** output BNC directly to **Channel A** (and **Channel B** via a BNC T-adapter).
   - Open the **Gen** tab in `fynescope` to configure frequency, amplitude, offset, and waveform types.
2. **Software Simulation / Demo Mode (`-demo` or `-sim`)**:
   - Launch `fynescope` with `./fynescope -demo` or `./fynescope -sim`.
   - The application automatically synthesizes multi-channel analog signals directly into the processing pipeline.
   - Open the **Gen** tab to adjust parameters independently for each channel (`Ch A`, `Ch B`).

---

## 3. Test Equipment & Environment Checklist

Before beginning the test suite, ensure the following prerequisites are met:


| Item               | Requirement / Description                                                                                                                   | Status |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| **Host System**    | Linux (Ubuntu/Debian) or Windows (10/11) with OpenGL-compatible GPU                                                                         | [ ]    |
| **Oscilloscope**   | PicoScope 2000B / 2000B MSO Series (or`-demo` / `-sim` simulator)                                                                           | [ ]    |
| **Signal Source**  | **Preferred**: Standalone Function Generator (Sine, Square, Triangle, Ramp, DC)<br>**Fallback**: PicoScope Built-in AWG (or Demo Generator) | [ ]    |
| **Interconnects**  | 2x 50Ω BNC cables, 1x BNC T-adapter, 2x 10:1 passive probes                                                                                | [ ]    |
| **Software Build** | `fynescope` compiled with appropriate tags (`go build -o fynescope` or `-tags=demo`)                                                        | [ ]    |

---

## 4. Test Suite: Time-Domain f(t) Mode

### Category 1: Acquisition Engine & Execution Lifecycle

---

#### TC-FT-01: Continuous Acquisition & Live Refresh (Run Mode)

*Validates continuous block acquisition, real-time waveform rendering, and graticule alignment.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Configure Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V / 0.707 Vrms), 0.0 V DC offset, high-Z load. Connect to Scope Ch A.
  - **Internal Generator (Fallback)**: Open **Gen** tab -> Waveform: `Sine`, Frequency: `1000 Hz`, Amplitude: `2000 mVpp`, Offset: `0 mV`.
  - **Oscilloscope Configuration**:
    - Main Tab: `f(t)`
    - Channel A: Enabled (`CheckColorPick`), Scale: `±2 V`, Coupling: `DC`, Probe: `1X`, Invert: Off
    - Channel B: Disabled
    - Timebase: `500 µs/div`
    - Trigger: Mode `Auto`, Type `Simple`, Source `Ch A`, Direction `Rising`, Threshold `0 mV`
- **Run Phase**:
  1. Inspect the top toolbar **Play/Pause** button. Ensure it displays the active media play/running state.
  2. Observe the waveform on the central `f(t)` raster over a 10-second period.
  3. Verify that the trace is continuously updated without freezing or frame drops.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Waveform displays as a stable, smooth sinusoidal wave rendered in Channel A's assigned color (default: Blue).
    - Vertical peak-to-peak amplitude spans exactly ** 2x2.5 vertical divisions** (2.0 Vpp on `±2 V` range =2x2.5 div across the 10-division / ±5 div vertical graticule, where 1 div = 400 mV).
      > **Note**: Overflow error may occur depending on the exact amplitude value and possible noise.
      >
    - Horizontal period of 1 cycle (T = 1 / 1 kHz = 1 ms) spans exactly **2.0 horizontal divisions** (1 ms / 500 µs/div = 2 div). Across the 10-division horizontal graticule, exactly 5 full cycles are visible.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous live sweep with <= ± 2% vertical and horizontal visual deviation from graticule marks.

---

#### TC-FT-02: Acquisition Freeze & Buffer Inspection (Stop / Pause Mode)

*Validates acquisition halting, waveform preservation, and post-freeze buffer inspection.*

- **Preparation Phase**:
  - Maintain the active running configuration from **TC-FT-01** (1 kHz Sine wave, continuous live display).
- **Run Phase**:
  1. Left-click the **Play/Pause** button on the top toolbar to halt acquisition.
  2. Observe the icon state change.
  3. Change the generator frequency on the physical generator to 2.00 kHz.
  4. Inspect the displayed waveform in `fynescope`.
  5. Left-click the **Play/Pause** button again to resume acquisition.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Clicking Pause toggles the toolbar icon to the paused state.
    - The displayed waveform freezes instantly.
    - Changing or disconnecting the input signal does **not** alter the frozen display; the buffer remains completely intact and legible without visual artifacts or clearing.
    - Re-clicking Play immediately resumes live streaming and reflects the new generator state (2 kHz, 1 cycle per division).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Instant capture freeze on pause; zero display degradation while frozen; immediate clean resumption on play.

---

#### TC-FT-03: Single-Shot Transient Capture (Single Sweep Mode)

*Validates single-shot trigger arming, event qualification, buffer acquisition, and automatic stop transition.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Configure for Manual Single Burst (or pulse), 1 cycle of 1 kHz Sine, 2.0 Vpp (amplitude 1.0 V). Connect to Ch A. Alternatively, leave generator in continuous mode but keep output switched OFF initially.
  - **Internal Generator (Fallback)**: In **Gen** tab, configure a 1 kHz Sine wave at 2.0 Vpp (amplitude 1.0 V), but set amplitude to 0 mV (or disable) before arming.
  - **Oscilloscope Configuration**:
    - Channel A: `±2 V`, Coupling: `DC`
    - Timebase: `500 µs/div`
    - Trigger Panel: Mode set to `Single`, Type `Simple`, Source `Ch A`, Direction `Rising`, Threshold `+500 mV`.
- **Run Phase**:
  1. Click the **Play/Run** button to arm the trigger engine.
  2. Observe the trigger state indicator in the status area.
  3. Fire one burst from the external generator (or turn generator output ON, or set demo generator amplitude to 2000 mV).
  4. Observe the oscilloscope display and toolbar state.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - While armed and waiting for the transient no new sweeps overwrite the screen.
    - As soon as the signal crosses +500 mV in the rising direction, the scope captures exactly one complete buffer and freezes.
    - The toolbar button automatically transitions to the **Paused/Stopped** state.
    - The captured transient waveform remains visible on screen, centered around the trigger point.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Engine captures exactly one trigger event and automatically stops without re-triggering.

---

### Category 2: Vertical System & Channel Input Conditioning

---

#### TC-FT-04: Vertical Scale Sensitivity & Dynamic Range (Voltage Range)

*Validates input amplifier gain stages, ADC dynamic range scaling, and overvoltage warning threshold detection.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: 1.00 kHz Sine wave, 1.00 Vpp (amplitude 500 mV / 1000 mVpp), 0.0 V offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 1000 mVpp, 0 mV offset.
  - **Oscilloscope Configuration**: Timebase `200 µs/div`, Trigger `Auto`, Ch A Coupling `DC`.
- **Run Phase**:
  1. Open the **Channels** tab in the right-hand panel.
  2. Sequentially change the **Voltage Range** selector for Channel A through the following ranges:
     - `±5 V`
     - `±2 V`
     - `±1 V`
     - `±500 mV`
  3. At each range setting, observe the peak-to-peak height of the waveform relative to the grid divisions.
  4. With Channel A set to the **`±500 mV`** range and generator at 1000 mVpp (which is on the boundary of overvoltage):
     - Increase the generator amplitude in `+10 mV` steps (e.g. 1010 mVpp, 1020 mVpp). Observe the overvoltage warning indicator.
     - Decrease the generator amplitude back down in `-10 mV` steps (e.g. 990 mVpp, 980 mVpp). Observe the warning indicator.
- **Evaluation Phase**:
  - **Expected Outcome**:


    | Range (Voltage Range) | Expected Peak-to-Peak Height | Visual Confirmation Checkpoint                                       |
    | --------------------- | ---------------------------- | -------------------------------------------------------------------- |
    | `±5 V`               | Exactly 1.0 division         | Signal visibly compressed around center line (±0.5 div)             |
    | `±2 V`               | Exactly 2.5 divisions        | Crest at +1.25 div, trough at -1.25 div                              |
    | `±1 V`               | Exactly 5.0 divisions        | Crest at +2.5 div, trough at -2.5 div                                |
    | `±500 mV`            | Exactly 10.0 divisions       | Crest at +5.0 div, trough at -5.0 div (full 10-div graticule height) |


    - **Overvoltage Warning Behavior**:
      - On the `±500 mV` range, increasing the generator amplitude above 1000 mVpp triggers the overvoltage warning display.
      - Decreasing amplitude below 1000 mVpp clears the warning indicator.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Waveform height matches expected divisions within ± 2% across ranges; on the `±500 mV` range, stepping generator amplitude up and down in 10 mV steps causes the overvoltage warning to reliably appear and disappear.

---

#### TC-FT-05: Input Coupling Modes (DC Coupling vs. AC Coupling)

*Validates DC offset passthrough versus AC coupling high-pass filter DC rejection while maintaining waveform synchronization.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, 1.00 kHz, 1.00 Vpp (amplitude 500 mV / 1000 mVpp) with a +200 mV DC offset (Vhigh = +700 mV, Vlow = -300 mV). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, Amplitude: `1000 mVpp`, Offset: `+200 mV`.
  - **Oscilloscope Configuration**:
    - Channel A: Scale `±1 V`, Invert: Off, Offset: `0.0 V`
    - Timebase: `500 µs/div`, Trigger: Mode `Auto` (or `Repeat`), Type `Simple`, Direction `Rising`, Threshold `+200 mV`
- **Run Phase**:
  1. In the Channel A controls, ensure Coupling is set to **`DC`**.
  2. Observe that the waveform is stably triggered and note the vertical position of the signal baseline on the graticule.
  3. Switch Coupling from **`DC`** to **`AC`**.
  4. Wait 2 seconds for the AC coupling high-pass filter settling time.
  5. Observe the new vertical center of the signal and verify the waveform remains synchronized (the +200 mV threshold remains within the AC-coupled ±500 mV peak amplitude).
  6. Switch back to **`DC`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **DC Mode**: The waveform is centered vertically at **+1.0 division** (+200 mV on `±1 V` scale, where 1 div = 200 mV across ±5 div), spanning from -1.5 div (-300 mV) to +3.5 div (+700 mV). The waveform is cleanly locked at the +200 mV trigger point (+1.0 div).
    - **AC Mode**: The +200 mV DC component is blocked by the front-end AC capacitor. The waveform settles down to be centered **exactly at 0.0 divisions** (the center graticule line), spanning symmetrically from -2.5 div (-500 mV) to +2.5 div (+500 mV). Because +200 mV (+1.0 div) is within the AC signal's amplitude range, the trigger condition continues to be satisfied and the trace remains synchronized.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: AC coupling suppresses the DC offset completely without loss of trigger synchronization; waveform centers at 0 V with identical 1.0 Vpp amplitude.

---

#### TC-FT-06: Vertical Position Offset & Instant Zero Reset (Right-Click)

*Validates channel baseline vertical dragging, and rapid zero-reset interaction.*

- **Preparation Phase**:
  - Input: 1 kHz Sine, 1.0 Vpp (amplitude 500 mV), 0 V offset on Channel A.
  - Oscilloscope: Ch A `±2 V`, Timebase `500 µs/div`, centered on screen.
- **Run Phase**:
  1. Hover the mouse cursor over the `chA` channel label on the left margin.
  2. Left-click and drag the label vertically upward by approximately 2 divisions (+1.0 V).
  3. Observe the waveform baseline following the label.
  4. **Right-click** directly on the `chA` channel label.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Dragging the label moves the entire Channel A trace smoothly up and down across the raster.
    - Right-clicking directly on the channel label immediately resets the vertical label 0.0 to the vertical center.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Smooth, tear-free vertical offset dragging; instant zero-offset restoration upon right-click.

---

#### TC-FT-07: Waveform Inversion (Inv) & Polarity

*Validates mathematical sign inversion of input channel ADC samples.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Ramp Up (Sawtooth) waveform, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), 0 V offset. (A slow rising ramp followed by an abrupt vertical drop). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Waveform: `RampUp`, Frequency: `1000 Hz`, Amplitude: `2000 mVpp`.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Timebase `500 µs/div`, Trigger `Auto`, Direction `Rising`.
- **Run Phase**:
  1. Observe the normal Ramp Up waveform on screen (gradual rising slope from left to right, sharp vertical falling edge).
  2. In the Channel A controls panel, check the **`Inv`** checkbox.
  3. Observe the inverted waveform.
  4. Uncheck **`Inv`** to restore standard polarity.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - When **`Inv`** is enabled, the waveform is mathematically inverted around the 0 V axis.
    - The slow rising ramp becomes a slow falling ramp (Ramp Down), and the sharp drop becomes a sharp rising transition.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Exact polarity reversal across all samples without phase delay or offset drift.

---

#### TC-FT-08: Probe Attenuation Multiplier (X10)

*Validates 10:1 probe factor voltage rescaling, graticule unit update, and measurement accuracy.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V). Connect to Ch A using a standard passive probe switched to **1X**.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: Ch A Scale `±2 V`, Timebase `500 µs/div`, trigger Auto, Simple, threshold = 0V.
- **Run Phase**:
  1. Note the current waveform height (`±2 V` scale). The 2.0 Vpp signal spans 5.0 divisions (where 1 div = 400 mV across ±5 divisions).
  2. Toggle the **`X10`** switch on the probe.
  3. Toggle the **`X10`** checkbox in the Channel A panel.
  4. Inspect the voltage range indicator, vertical graticule labels, and cursor values.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The set of X10 switch scales down the signal.
    - Enabling **`X10`** checkbox in the Channel A panel restores the original signal.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Voltage labels, cursor measurements, and raster scale adapt seamlessly by 10x.

---

#### TC-FT-09: Multi-Channel Simultaneous Display (Ch A & Ch B)

*Validates dual-channel concurrent acquisition, distinct trace coloring, and independent channel scaling.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Generator Out 1: 1.00 kHz Sine, 2.00 Vpp (amplitude 1.00 V), 0 V offset -> Scope Ch A.
    - Generator Out 2: 1.00 kHz Square, 1.00 Vpp (amplitude 500 mV), 0 V offset, 90° phase shift -> Scope Ch B.
    - *(If using single-output generator: use a BNC T-adapter to route the same 1 kHz sine wave to both Ch A and Ch B).*
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 1000 Hz, 2000 mVpp.
    - **Gen** tab -> Ch B: `Square`, 1000 Hz, 1000 mVpp, Phase: 90°.
  - **Oscilloscope Configuration**:
    - Channel A: Enabled, `±2 V`, Coupling `DC`, Color: Blue
    - Channel B: Enabled, `±1 V`, Coupling `DC`, Color: Red
    - Timebase: `500 µs/div`
    - Trigger: Source Ch A, Ch A and Ch B settings: Auto, Simple, threshold: 0V
- **Run Phase**:
  1. Verify both Channel A and Channel B are enabled in the Channels panel.
  2. Drag or scroll Channel A label slightly up (+1 div) and Channel B label slightly down (-1 div) to cleanly separate the two traces.
  3. Toggle the Trigger source between `Ch A` and `Ch B` in the Time Division panel.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Both waveforms render simultaneously on the `f(t)` raster in real time without flicker or channel interleaving errors.
    - Channel A displays 5.0 divisions peak-to-peak (2.0 Vpp / ±2 V range, where 1 div = 400 mV across ±5 div).
    - Channel B displays 5.0 divisions peak-to-peak (1.0 Vpp / ±1 V range, where 1 div = 200 mV across ±5 div).
    - The 90° phase difference is clearly visible (Ch B square wave transitions at the zero-crossing / peak of Ch A sine wave).
    - Switching trigger source locks stabilization to the respective channel.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Dual-channel concurrent acquisition maintains independent scaling, offset, and color identity.

---

### Category 3: Horizontal System, Timebase & Sampling Modes

---

#### TC-FT-10: Horizontal Timebase Scaling (T/div) & Period Verification

*Validates horizontal sweep timing accuracy, sample clock decimation, and cycle distribution across timebases.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, 10.00 kHz (T = 100.0 µs), 2.00 Vpp (amplitude 1.00 V), 0 V offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 10000 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Coupling `DC`, Trigger `Auto` on Ch A.
- **Run Phase**:
  1. Adjust the timebase through the following steps:
  2. - `20 µs/div`
     - `50 µs/div`
     - `100 µs/div`
     - `200 µs/div`
     - `500 µs/div`
  3. Count the number of complete cycles displayed across the 10-division horizontal raster.
- **Evaluation Phase**:
  - **Expected Outcome**:


    | Timebase Setting | Time for 1 Cycle (100 µs)       | Expected Cycles per 10 Div (Tscreen = 10 x Tdiv) |
    | ---------------- | -------------------------------- | ------------------------------------------------ |
    | `20 µs/div`     | Exactly 5.0 horizontal divisions | 2 full cycles across screen (200 µs total)      |
    | `50 µs/div`     | Exactly 2.0 horizontal divisions | 5 full cycles across screen (500 µs total)      |
    | `100 µs/div`    | Exactly 1.0 horizontal division  | 10 full cycles across screen (1.0 ms total)      |
    | `200 µs/div`    | Exactly 0.5 horizontal divisions | 20 cycles across screen (2.0 ms total)           |
    | `500 µs/div`    | Exactly 0.2 horizontal divisions | 50 cycles across screen (5.0 ms total)           |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Horizontal period matches graticule subdivisions within <= ± 1% across all tested timebase ranges.

---

#### TC-FT-11: Waveform Reconstruction & Interpolation Modes (Linear vs. Sinc vs. Dot)

*Validates sample rendering algorithms: discrete point (Dot), raw vector (Linear), and Whittaker-Shannon bandlimited reconstruction (sin(x)/x Sinc).*

- **Preparation Phase**:
  - **External Generator (Preferred)**: 10MHz  Sine wave 2.00 Vpp (amplitude 1.00 V), 0 V offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1 MHz (or highest available frequency in demo mode) on fast timebase (`20 ns/div` or `50 ns/div`).
  - **Oscilloscope Configuration**: Ch A `±2 V`, Trigger `Simple` `Rising` on Ch A, 20 ns/div timebase
- **Run Phase**:
  1. Locate the **Interpolation** mode selector in the Time Division panel.
  2. Select **`Dot`** mode and inspect the waveform.
  3. Select **`Linear`** mode and inspect the waveform.
  4. Select **`Sinc`** (sin(x)/x) mode and inspect the waveform.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Dot**: Only isolated, discrete sample points are rendered on the screen; no connecting lines.
    - **Raw**: veryical and horizontal lines connect consecutive samples.
    - **Linear**: Straight line segments connect consecutive samples.
    - **Sinc**: Bandlimited Whittaker-Shannon sin(x)/x interpolation calculates intermediate points, transforming the faceted polygonal waveform into a smooth, mathematically continuous sinusoidal curve with true peak recovery.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Distinct visual behavior corresponding to each mode; Sinc reconstruction restores smooth curvilinear geometry without ringing artifacts.

---

#### TC-FT-12: Oversampling & Resolution Enhancement (Normal, High-Res, ED)

*Validates decimation strategies: standard decimation, high-resolution boxcar averaging, and peak envelope detection.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: 1.00 kHz Sine wave, 1.0 Vpp (amplitude 500 mV), with added random broadband noise (or connect a secondary high-frequency noise source via BNC summing). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 1000 mVpp, Noise: `200 mV`.
  - **Oscilloscope Configuration**: Ch A `±1 V`, Timebase `1 ms/div`, Trigger `Auto`.
- **Run Phase**:
  1. In the Time Division panel, locate the **Resolution Mode** selector.
  2. Select **`Normal`** and observe the noisy waveform trace thickness.
  3. Switch to **`High-Res`** (Averaging mode).
  4. Switch to **`ED`** (Envelope Detect).
  5. Switch to **`Decimate`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Normal**: Standard decimation displaying nominal sample points with visible broadband noise fuzz.
    - **High-Res**: Samples within decimation intervals are numerically averaged. High-frequency noise is suppressed; trace thickness sharpens dramatically, enhancing effective vertical resolution (ENOB).
    - **ED (Envelope Detect)**: Retains minimum and maximum sample extremes within each interval, rendering a solid filled envelope bounding the complete peak-to-peak noise excursion without aliasing.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: High-Res mode visibly attenuates random noise; Envelope Detect preserves peak envelope boundaries without loss of transient excursions.

---

### Category 4: Trigger Engine & Synchronization

---

#### TC-FT-13: Edge Trigger Slope Polarity (Rising Edge vs. Falling Edge)

*Validates trigger direction qualification and horizontal synchronization alignment.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Triangle wave (or asymmetric pulse), 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), 0 V offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Triangle, 1000 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Timebase `200 µs/div`, Trigger Mode `Repeat` (Normal), Type `Simple`, Level `0 mV`.
- **Run Phase**:
  1. In the Trigger controls, set **Direction** to **`Rising`** (↗).
  2. Observe the waveform crossing point at the horizontal trigger marker (center graticule line).
  3. Change **Direction** to **`Falling`** (↘).
  4. Observe the crossing point.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Rising**: The waveform at the trigger time reference point (t = 0) crosses the 0 V threshold line with a positive slope (dV/dt > 0, ascending from negative to positive).
    - **Falling**: The waveform at t = 0 crosses the 0 V threshold line with a negative slope (dV/dt < 0, descending from positive to negative).
    - The waveform locks instantly and remains rock-solid without horizontal jitter in both modes.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Precise slope-polarity alignment at the trigger marker with zero phase slip.

---

#### TC-FT-14: Trigger Threshold Level Adjustment & Tracking (Level Arrow Dragging)

*Validates interactive trigger threshold manipulation, raster handle tracking, and auto-trigger fallback.*

- **Preparation Phase**:
  - Input: 1 kHz Sine wave, 2.00 Vpp (amplitude 1.00 V, peaks at +1.0 V and -1.0 V), 0 V offset on Ch A.
  - Oscilloscope: Ch A `±2 V`, Timebase `200 µs/div`, Trigger Mode `Repeat`, Type `Simple`, Direction `Rising`.
- **Run Phase**:
  1. Locate the white trigger level circle on the f(t) raster.
  2. Left-click and drag the trigger circle upward from 0 V to +400 mV (+1 division on `±2 V` scale, where 1 div = 400 mV).
  3. Observe the waveform phase shift.
  4. Drag the trigger circle downward to -400 mV (-1 division).
  5. Drag the trigger circlearro completely above the signal crest (> +1.2 V, > +3.0 div).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - When dragged to +400 mV, the trigger point of the sine wave locks at exactly +1.0 division above center line.
    - When dragged to -400 mV, the trigger point locks at exactly -1.0 division below center line.
    - When dragged beyond +1.0 V (exceeding signal amplitude), the trigger condition is never met:
      - In `Repeat` mode: acquisition halts, retaining the last valid frame.
      - In `Auto` mode: the scope auto-triggers after 1000 ms timeout, and the waveform free-runs/rolls horizontally.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Smooth, responsive level handle tracking; accurate voltage threshold alignment; correct auto-trigger timeout behavior when out of bounds.

---

#### TC-FT-15: Trigger Hysteresis & Noise Rejection (Scroll Wheel Band Adjustment)

*Validates dual-threshold hysteresis noise immunity and re-arm qualification.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: 1.00 kHz Sine wave, 1.0 Vpp (amplitude 500 mV), with 100 mVpp high-frequency noise injected. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 1000 mVpp, Noise: `100 mV`.
  - **Oscilloscope Configuration**:
    - Ch A `±1 V`, Timebase `200 µs/div`
    - Trigger Type: `Advanced`, Mode: `Repeat`, Source: `Ch A`, Threshold: `0 mV`
- **Run Phase**:
  1. With 0V hysteresis, observe the trigger stability. Note any false trigger jitter caused by noise riding on the zero crossing.
  2. Hover the mouse cursor over the trigger point marker on the raster.
  3. Scroll the mouse wheel upward to expand the hysteresis band.
  4. Observe the hysteresis indicator band widening on the trigger display.
  5. Continue increasing hysteresis until false triggering completely vanishes.
  6. Scroll downward to decrease hysteresis.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Expanding the hysteresis band requires the noisy signal to traverse completely through both upper and lower hysteresis boundaries before the trigger engine re-arms.
    - As hysteresis increases, trigger jitter caused by noise zero-crossings is completely eliminated, producing a rock-steady display.
    - Scrolling down narrows the hysteresis band, restoring maximum sensitivity for low-amplitude signals.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Interactive scroll wheel dynamically alters hysteresis width; noisy edge jitter is eliminated without altering base trigger voltage.

---

#### TC-FT-16: Horizontal Trigger Delay (Pre-Trigger & Post-Trigger Panning)

*Validates circular acquisition pre-buffer depth, post-trigger holdoff delay, and horizontal marker dragging.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Fast pulse train, 100 Hz, 10 µs pulse width, 2 Vpp (amplitude 1 V). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Square, 100 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Timebase `100 µs/div`, Trigger `Simple` `Rising` on Ch A.
- **Run Phase**:
  1. Note the default horizontal trigger point marker (typically centered at 50% screen width).
  2. Click and drag the horizontal trigger marker across the time axis:
     - Drag to 10% (far left edge) -> 90% Post-trigger viewing.
     - Drag to 90% (far right edge) -> 90% Pre-trigger viewing.
  3. Observe the displayed waveform relative to the pulse edge.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At 10% position: The trigger pulse edge is pinned at the left edge; the screen displays 900 µs of subsequent (post-trigger) waveform activity.
    - At 90% position: The trigger pulse edge is pinned at the right edge; the screen displays 900 µs of prior (pre-trigger) waveform history captured before the trigger occurred.
    - Panning is smooth and continuous without buffer corruption or loss of synchronization.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Full pre-trigger and post-trigger buffer navigation across > 80% of the horizontal display area.

---

#### TC-FT-17: Trigger Sweep Modes (Auto vs. Repeat / Normal)

*Validates continuous auto-refresh vs. event-qualified repeat sweep enforcement.*

- **Preparation Phase**:

  - Input: 1 kHz Sine, 2.0 Vpp (amplitude 1.0 V) on Ch A. Trigger locked in `Auto` mode.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Timebase `100 µs/div`, Trigger `Simple` `Rising` on Ch A.
- **Run Phase**:

  1. Observe the cleanly triggered waveform in **`Auto`** mode.
  2. Physically disconnect the BNC cable from Channel A (or turn off generator output).
  3. Observe screen behavior for 5 seconds in `Auto` mode.
  4. Reconnect the BNC cable and verify trace locks again.
  5. Switch Trigger Mode from **`Auto`** to **`Repeat`**.
  6. Disconnect the BNC cable again.
  7. Observe screen behavior in `Repeat` mode.
  8. Reconnect the BNC cable.
- **Evaluation Phase**:

  - **Expected Outcome**:
    - **Trigger Status Indicator**:
      - While locked and receiving a valid signal: Status indicator displays **`Trig'd`** (Green / Success).
      - In **Auto Mode Disconnected**: The scope detects missing trigger events after the auto-trigger timeout, issues periodic forced triggers, updates the status indicator to **`Auto`** (Orange / Warning), and continuously refreshes a flat 0 V baseline.
      - In **Repeat Mode Disconnected**: The scope does **not** auto-trigger. The status indicator displays **`Wait`** (Orange / Warning), the scope holds the last acquired waveform frozen on screen, and no display refreshes occur until a valid trigger event is received.
      - When stopped via the Run/Stop button: Status indicator displays **`Stop`** (Red / Danger).
    - Upon reconnecting the cable in `Repeat` mode, the scope resumes real-time triggered sweeps instantaneously and transitions the status indicator back to **`Trig'd`**.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Auto mode provides continuous live scanning during signal loss; Repeat mode strictly enforces trigger condition qualification.

---

#### TC-FT-17a: Equivalent Time Sampling (ETS) Trigger Threshold Sweep

*Validates that ETS interleaving acquires a stable repetitive waveform and that the edge trigger fires across the full range of threshold levels.*

- **Preparation Phase**:

  - **External Generator (Preferred)**: Repetitive Sine or Square wave, 1.00 MHz–10 MHz, 1.0 Vpp (amplitude 500 mV), 0 V offset, connected to Ch A. **Use this source for ETS tests.**
  - **Internal Generator (Fallback, see caveat below)**: **Gen** tab -> Square or Sine, 1 MHz, 1000 mVpp, looped back via short BNC to Ch A.
  - **Oscilloscope Configuration**: Ch A `±500 mV` (or `±1 V`), Timebase set so ETS is available (fast timebase, e.g. `20 ns/div`), Trigger Mode `Repeat`, Type `Simple`, Source `Ch A`, Direction `Rising`, Sampling mode **`ETS`**.
- **Run Phase**:

  1. Select **ETS** in the Time Division panel and set the trigger threshold to `0 mV`. Confirm the interleaved waveform builds up and stabilizes.
  2. Increase the threshold in steps: `+2 mV`, `+4 mV`, `+5 mV`, `+10 mV`, `+100 mV`, `+400 mV`.
  3. At each step wait at least 3 s and observe the trigger state indicator and whether the ETS buffer keeps refreshing.
  4. Decrease the threshold back to `0 mV` and confirm the trigger recovers.
  5. Repeat steps 1–4 with the opposite source type (external vs. internal) and compare.
- **Evaluation Phase**:

  - **Expected Outcome**:
    - The trigger fires at every threshold that lies inside the signal's amplitude range (here up to approx. +500 mV), and the ETS waveform is displayed with the crossing point pinned at the trigger marker.
    - Above the signal's peak amplitude the trigger legitimately does not fire (see TC-FT-14).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: ETS trigger fires and the interleaved waveform refreshes for all thresholds below the signal's peak amplitude.

  [!WARNING]
  The signal must be perfectly repetitive.

---

### Category 5: Interactive Measurement Cursors & Persistent Markers

---

#### TC-FT-18: Real-Time Dynamic Measurement Cursor (Right-Click T, V, F)

*Validates single-point dynamic crosshair tracking, real-time voltage interpolation, and time coordinate readout.*

- **Preparation Phase**:
  - Input: 1.00 kHz Sine wave (T = 1.000 ms), 2.00 Vpp (amplitude 1.00 V), 0 V offset on Ch A.
  - Oscilloscope: Ch A `±2 V`, Timebase `200 µs/div`, Trigger `Simple` `Rising` at 0 mV.
- **Run Phase**:
  1. Position the mouse pointer over the active `f(t)` raster.
  2. **Right-click and hold** the mouse button.
  3. While holding, move the cursor to the positive peak of the sine wave.
  4. Read the on-screen measurement overlay box.
  5. Move the cursor to the zero-crossing point.
  6. Move the cursor to the negative trough.
  7. Release the right mouse button.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Right-clicking displays a gray crosshair intersecting at the mouse position.
    - The top-left measurement box displays:
      ```text
      T: time relative to trigger 0

      ChA: voltage of Ch A at T (Cur: cursor at voltage value)
      ```
    - At the positive peak: `Cur` reads +1000 mV ± 30 mV (+1.00 V).
    - At the negative trough: `Cur` reads -1000 mV ± 30 mV (-1.00 V).
    - At the center crossing: `Cur` reads 0 mV ± 20 mV.
    - Releasing the right mouse button immediately hides the crosshair and measurement readout box.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Real-time cursor coordinates match physical waveform voltage within <= ± 3%; crosshair tracks cursor without lag.

---

#### TC-FT-19: Persistent Reference Marker & Differential (ΔT, ΔV, ΔF) Measurements

*Validates dual-cursor differential timing, voltage difference computation, and equivalent frequency calculation.*

- **Preparation Phase**:
  - Input: 1.00 kHz Sine wave (T = 1.000 ms), 2.00 Vpp (amplitude 1.00 V), 0 V offset on Ch A.
  - Oscilloscope: Ch A `±2 V`, Timebase `200 µs/div`, Trigger locked.
- **Run Phase**:
  1. Hover mouse over the first positive peak (Cycle 1).
  2. Press and hold **`Shift`**, then **Right-click**.
  3. Release Shift and mouse button. Observe the anchored marker.
  4. Move the mouse to the next consecutive positive peak (Cycle 2, exactly 1 period later).
  5. **Right-click and hold** on the second peak.
  6. Read the differential values displayed in the measurement overlay.
  7. Move the cursor to the subsequent negative trough and read Δ V.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - `Shift + Right-Click` anchors a **yellow crosshair** permanently at Reference Point 1 (T1, V1).
    - When right-clicking at Point 2 (T2, V2), the measurement box expands to display differential readouts:
      ```text
      T: <T2>
      ΔT: 1.00 ms (1.00 kHz)
      ChA: +1.00 V (Cur: +1.00 V)
      ΔV: 0.00 V
      ```
    - Across 1 period (1 kHz): Δ T = 1.00 ms ± 0.01 ms, equivalent frequency reads `(1.00 kHz)`.
    - When Point 2 is at the negative trough (-1.00 V): Δ V = -2.00 V ± 0.05 V (2.0 Vpp).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Measured Δ T and Δ F match signal generator calibration within <= ± 1%; Δ V matches within <= ± 2%.

---

#### TC-FT-20: Marker Deletion & Reset (Hover + Delete / Backspace)

*Validates persistent marker lifecycle management, deletion key bindings, and display cleanup.*

- **Preparation Phase**:
  - Maintain the active yellow reference marker anchored from **TC-FT-19**.
- **Run Phase**:
  1. Move the mouse cursor anywhere over the active `f(t)` raster canvas.
  2. Press the **`Delete`** key (or **`Backspace`**) on the keyboard.
  3. Observe the yellow reference crosshair.
  4. Right-click and hold to inspect the dynamic cursor readout.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Pressing `Delete` immediately clears the anchored yellow reference crosshair from the raster.
    - Subsequent right-click measurements revert to standard single-cursor mode (displaying absolute T and V, with no Δ T or Δ V fields).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Immediate removal of reference marker on keystroke; clean state reversion without lingering artifacts.

---

### Category 6: Time Zoom (Dual-Window Deep Record Navigation)

---

#### TC-FT-21: Time Zoom Overview Window Activation & Viewport Box Alignment

*Validates secondary high-speed overview window spawning, deep memory overview synchronization, and viewport indicator scaling.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: 10.00 kHz Square wave (or burst), 2.00 Vpp (amplitude 1.00 V). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Square, 10000 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: Ch A `±2 V`, Main Timebase `50 µs/div` (displays 5 cycles).
- **Run Phase**:
  1. Locate the **Magnifier Icon** button next to the timebase selector on the top toolbar.
  2. Left-click the Magnifier button.
  3. Observe the opening of the secondary **Time Zoom** window.
  4. Inspect the overview waveform in the Time Zoom window.
  5. Adjust the main window timebase to `20 µs/div`, then to `100 µs/div`.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - A dedicated "Time Zoom" window opens cleanly alongside the main window.
    - The Time Zoom window displays a broad macroscopic overview of the complete acquired record.
    - A highlighted rectangular viewport bounding box appears in the Time Zoom window, demarcating the exact time interval displayed in the main window.
    - Decreasing the main timebase (zooming in) narrows the rectangular box proportionally; increasing the timebase widens the box.
    - When 100 µs/div selected the top line shows a warning message and the time base remains 20 µs/div
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Time Zoom window opens reliably; viewport box dynamically scales in exact proportion to the main timebase ratio and warning message displayed when trying to zoom beyond original value.

---

#### TC-FT-22: Viewport Panning & Record Navigation via Time Zoom

*Validates rapid macroscopic seeking, interactive viewport box dragging, and synchronized main raster panning.*

- **Preparation Phase**:
  - Both Main window and Time Zoom window open and active from **TC-FT-21**.
  - Main timebase set to `20 µs/div` (magnified viewport).
- **Run Phase**:
  1. In the Time Zoom window, left-click inside the rectangular viewport box and drag it horizontally from left to right.
  2. Observe the waveform rendered in the main window during dragging.
  3. Single-click at the far right edge of the Time Zoom overview raster (outside the current box).
  4. Observe the main window viewport repositioning.
  5. Drag the time labels in the Time Zoom window to pan horizontally.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Dragging the viewport box in the Time Zoom window smoothly and synchronously pans the main window's magnified waveform view in real time.
    - Clicking anywhere in the overview raster instantly centers the main viewport box at that specific time coordinate.
    - Zero screen tearing, memory leaks, or thread deadlocks occur during continuous high-rate panning.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Smooth bidirectional synchronization between macroscopic overview and microscopic viewport.

---

### Category 7: Visual FX, Signal Persistence & Media Export

---

#### TC-FT-23: Analog Phosphor Waveform Persistence (Pers)

*Validates historical waveform overlay, multi-sweep persistence decay, and jitter envelope accumulation.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Frequency-modulated (FM) sine wave, or sine wave with periodic amplitude modulation (AM), or clock signal with intentional timing jitter. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 1000 mVpp, Phase Noise: `30°`.
  - **Oscilloscope Configuration**: Ch A `±1 V`, Timebase `200 µs/div`, Trigger `Simple` `Rising`.
- **Run Phase**:
  1. Observe the default non-persistent display for 5 seconds (each sweep clears the previous sweep immediately).
  2. In the Channel A controls, check the **`Pers`** (Persistence) checkbox.
  3. Allow acquisition to run continuously for 10 seconds.
  4. Uncheck the **`Pers`** checkbox.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - When **`Pers`** is enabled, successive waveform sweeps accumulate on the raster with analog phosphor-style persistence.
    - The jitter envelope, modulated peaks, or phase variations build up into a luminous cumulative band, revealing minimum and maximum signal excursions over time.
    - Unchecking **`Pers`** immediately flushes the persistent buffer, returning to standard single-sweep rendering.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Correct multi-frame phosphor accumulation without canvas memory leaks; instant buffer clearing on disable.

---

#### TC-FT-24: High-Resolution Screenshot Export (Raster "R" vs. Window "W")

*Validates instantaneous image capture pipeline, raster cropping, and timestamped file writing.*

- **Preparation Phase**:
  - Input: 1 kHz Sine wave displayed cleanly on Ch A with persistent measurement cursor active from **TC-FT-19**.
- **Run Phase**:
  1. Locate the screenshot export buttons on the top toolbar:
     - **`R`**: Save Raster icon
     - **`W`**: Save Window icon
  2. Click the **`R`** button.
  3. Click the **`W`** button.
  4. Open a terminal or file manager in the `fynescope` directory and inspect the generated image files.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Clicking `R` generates a high-resolution PNG file containing **only the central waveform raster** (grid graticule, traces, cursors, axis markings, and legend).
    - Clicking `W` generates a PNG file capturing the **complete application window** (toolbars, side drawers, tabs, and status bar).
    - Files are saved with automated date-time stamp filenames (e.g., `screenshot_YYYYMMDD_HHMMSS.png`).
    - Images are crisp, uncompressed, and fully legible without black screen artifacts.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Both PNG files generated within 500 ms of button press; correct cropping boundary for raster vs. window.

---

#### TC-FT-25: Animated GIF Session Recording (-gif Flag)

*Validates background framebuffer capture, 10 fps animated encoding, and disk serialization.*

- **Preparation Phase**:
  - Launch `fynescope` from terminal with the `-gif` flag enabled:
    ```bash
    ./fynescope -gif
    ```
  - Input: 1 kHz Sine wave on Ch A.
- **Run Phase**:
  1. Verify the **`GIF`** button (record icon) is visible on the top toolbar.
  2. Click the **`GIF`** button to begin recording.
  3. Perform a sequence of actions over 5–10 seconds:
     - Adjust timebase.
     - Drag vertical offset up and down.
     - Right-click to display dynamic measurement cursor.
  4. Click the **`GIF`** button again (or stop icon) to terminate recording.
  5. Inspect the generated `.gif` file in an image viewer or browser.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The recording button indicates active recording state during capture.
    - Stopping recording encodes and saves an animated `.gif` file with a timestamped filename in the local directory.
    - Playback displays all UI manipulations, cursor movements, and live waveform updates smoothly at approximately 10 frames per second without frame corruption.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Valid GIF container generated; smooth temporal reproduction of test session interactions.

---

---

## 5. Part II: X-Y Plotting Mode f(v) (Lissajous & Phase Analysis)

The **`f(v)`** display mode plots the instantaneous voltage of one or more input channels (Y-axis) against a designated base channel (X-axis). This mode eliminates the time domain to visualize phase relationships, non-linear transfer characteristics, component I-V curves, and Lissajous patterns.

```mermaid
flowchart TB
    subgraph Plot["X-Y Plane f(v)"]
        direction TB
        Y_POS["+V_y (Ch Y Amplitude)"]
        subgraph Trace["90° Phase Shift"]
            ELLIPSE(["90° Phase Ellipse / Circle<br/>V_x = V_0 sin(ωt)<br/>V_y = V_0 cos(ωt)"])
        end
        Y_NEG["-V_y"]
        X_NEG["-V_x"] --- ELLIPSE --- X_POS["+V_x (Ch X Argument)"]
        Y_POS --- ELLIPSE --- Y_NEG
    end
```

---

### Category 8: f(v) Phase Relationships & Lissajous Figures

---

#### TC-FV-01: In-Phase Signals (0° Phase Shift) & Linear Transfer Function

*Validates in-phase dual-channel voltage mapping, slope calculation, and diagonal line rendering.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Dual-channel generator (or single output split with a BNC T-adapter to both Ch A and Ch B).
    - Signal: Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V / 1.00 V peak), 0 V offset, 0° relative phase shift.
    - Connect Output 1 to Ch A and Output 2 (or T-split) to Ch B.
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 1000 Hz, 2000 mVpp, Phase: 0°.
    - **Gen** tab -> Ch B: `Sine`, 1000 Hz, 2000 mVpp, Phase: 0°.
  - **Oscilloscope Configuration**:
    - Select the **`f(v)`** tab on the main display.
    - In the right-hand `f(v)` panel:
      - Channel A: `Enabled` checked, `X-Axis` radio checked, Range: `±2 V`.
      - Channel B: `Enabled` checked, `X-Axis` unchecked (Y-axis), Range: `±2 V`.
- **Run Phase**:
  1. Switch to the `f(v)` tab.
  2. Observe the shape, angle, and thickness of the rendered trace.
  3. Ensure continuous live acquisition is running.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The display collapses into a single, sharp **straight diagonal line** passing through the origin (0, 0).
    - The line extends from the bottom-left quadrant (-1.0 Vx, -1.0 Vy) to the top-right quadrant (+1.0 Vx, +1.0 Vy) at an exact +45° angle (y = x).
    - The diagonal line spans exactly 5.0 divisions horizontally (2 Vpp on ±2 V range) and 5.0 divisions vertically (2 Vpp on ±2 V range, where 1 div = 400 mV across ±5 div).
    - The trace displays zero opening or loop area (indicating 0° phase error).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Straight line at 45° ± 1°; zero enclosed ellipse area.

---

#### TC-FV-02: Quadrature Phase (90° Phase Shift) & Circular/Elliptical Lissajous

*Validates orthogonal 90° phase response, aspect ratio scaling, and circle symmetry.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Dual-channel generator with phase coupling.
    - Ch A (X): Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), Phase 0°.
    - Ch B (Y): Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), Phase +90.0°.
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 1000 Hz, 2000 mVpp, Phase: 0°.
    - **Gen** tab -> Ch B: `Sine`, 1000 Hz, 2000 mVpp, Phase: 90°.
  - **Oscilloscope Configuration**:
    - Mode: `f(v)` tab
    - Ch A: Enabled, `X-Axis` checked, `±2 V`
    - Ch B: Enabled, `±2 V`
- **Run Phase**:
  1. Observe the Lissajous pattern rendered in the `f(v)` central raster.
  2. Verify vertical and horizontal dimensions across the grid.
  3. Change Ch B amplitude to 1.00 Vpp (or change Ch B scale to `±5 V`).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At equal amplitudes (2.0 Vpp each) and equal scales (±2 V), the trace forms a **perfect circle** centered at (0, 0).
    - The circle has a diameter of exactly **5.0 divisions** along both the horizontal (X) and vertical (Y) axes (2.0 Vpp on ±2 V range across ±5 divisions).
    - When Ch B amplitude is halved to 1.0 Vpp (or Ch B scale changed to ±5 V), the circle smoothly deforms into a vertically compressed **symmetric ellipse** with major axis = 5.0 div (horizontal) and minor axis = 2.5 div (vertical, 1.0 Vpp on ±2 V range), with axes parallel to the graticule grid lines.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Perfect circle at 90° with aspect ratio 1.00 ± 0.03; axes strictly orthogonal to the grid.

---

#### TC-FV-03: Anti-Phase (180° Phase Shift) & Inverted Diagonal Line

*Validates 180° inverted phase response and negative slope diagonal mapping.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A (X): Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), Phase 0°.
    - Ch B (Y): Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), Phase 180.0°.
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 1000 Hz, 2000 mVpp, Phase: 0°.
    - **Gen** tab -> Ch B: `Sine`, 1000 Hz, 2000 mVpp, Phase: 180°.
  - **Oscilloscope Configuration**: `f(v)` tab, Ch A (X) `±2 V`, Ch B (Y) `±2 V`.
- **Run Phase**:
  1. Observe the orientation of the line in the `f(v)` display.
  2. Verify line linearity and absence of phase loop opening.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The trace displays as a sharp **straight diagonal line** with a negative slope (y = -x, 135° or -45°).
    - It extends from the top-left quadrant (-1.0 Vx, +1.0 Vy) to the bottom-right quadrant (+1.0 Vx, -1.0 Vy).
    - Zero loop area; line thickness remains razor-sharp.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Straight line at 135° ± 1° passing through origin (0, 0).

---

#### TC-FV-04: Frequency Ratio 1:2 (Figure-Eight / Parabolic Lissajous)

*Validates non-equal frequency harmonic plotting, multi-lobe Lissajous synthesis, and phase tracking.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A (X): Sine wave, 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), Phase 0°.
    - Ch B (Y): Sine wave, 2.00 kHz (2x frequency), 2.00 Vpp (amplitude 1.00 V), Phase 90°.
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 1000 Hz, 2000 mVpp, Phase: 0°.
    - **Gen** tab -> Ch B: `Sine`, 2000 Hz, 2000 mVpp, Phase: 90°.
  - **Oscilloscope Configuration**: `f(v)` tab, Ch A (X) `±2 V`, Ch B (Y) `±2 V`.
- **Run Phase**:
  1. Observe the complex Lissajous curve on screen.
  2. In the generator, adjust Ch B phase from 90° to 0°, then to 45°.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At 1:2 frequency ratio and 90° phase, the display renders a classic **parabolic curve / open bowl**.
    - At 0° phase, the curve crosses itself at (0, 0) to form a symmetric **figure-eight (∞)** pattern with two distinct lobes along the vertical axis.
    - The curve is smoothly traced without gaps, broken vertices, or phase tearing.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Stable 1:2 Lissajous curve; correct topological transition between parabola and figure-eight with phase rotation.

---

### Category 9: f(v) Channel Configuration & Interactive Controls

---

#### TC-FV-05: X-Axis Channel Selection Reassignment

*Validates dynamic X-axis argument assignment, mutual exclusion of X-axis radio checks, and axis swapping.*

- **Preparation Phase**:
  - Input: Ch A = 1 kHz Sine, 1.0 Vpp (amplitude 500 mV), Ch B = 1 kHz Sine, 2.0 Vpp (amplitude 1.0 V), 90° phase shift.
  - Oscilloscope: `f(v)` tab, Ch A currently set as `X-Axis`. Both channels on `±2 V`.
- **Run Phase**:
  1. Observe the horizontal ellipse (Ch A is horizontal with 2 div width; Ch B is vertical with 4 div height).
  2. In the `f(v)` panel, click the **`X-Axis`** checkbox on **Channel B**.
  3. Observe the `X-Axis` checkbox on Channel A and the rendered raster.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Checking `X-Axis` on Channel B automatically unchecks `X-Axis` on Channel A (strict single-selection radio behavior).
    - The display instantly inverts axes: Channel B becomes the horizontal argument (X), and Channel A becomes the vertical output (Y).
    - The ellipse orientation swaps immediately from vertical to horizontal (major axis becomes horizontal with 4 div width, minor axis becomes vertical with 2 div height).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Instantaneous axis swap without UI lockup or stale raster artifacts.

---

#### TC-FV-06: Independent Channel Voltage Scaling (Voltage Range)

*Validates independent vertical and horizontal coordinate transformation in X-Y space.*

- **Preparation Phase**:
  - Input: 1 kHz Sine on Ch A (2.0 Vpp, amplitude 1.0 V) and Ch B (2.0 Vpp, amplitude 1.0 V), 90° phase shift (Circular Lissajous).
  - Scope: `f(v)` tab, Ch A (X) `±2 V`, Ch B (Y) `±2 V` (displays 4x 4 div circle).
- **Run Phase**:
  1. Change Ch A range dropdown from `±2 V` to `±5 V`.
  2. Observe the horizontal dimension of the circle.
  3. Change Ch B range dropdown from `±2 V` to `±1 V`.
  4. Observe the vertical dimension of the circle.
  5. Restore both channels to `±2 V`.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Changing Ch A to `±5 V` compresses the pattern **strictly along the horizontal axis** from 4 div to 2 div (2 Vpp on ±5 V range), leaving vertical height unaffected.
    - Changing Ch B to `±1 V` expands the pattern **strictly along the vertical axis** from 4 div to 10 div (2 Vpp on ±1 V range), reaching the top and bottom rails.
    - Each channel scales independently with zero orthogonal crosstalk.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Axis dimensions scale strictly inversely proportional to selected Voltage Range within <= ± 2%.

---

#### TC-FV-07: Vertical/Horizontal Position Offset & Right-Click Reset

*Validates X and Y coordinate translation dragging and right-click center restoration.*

- **Preparation Phase**:
  - Centered Lissajous circle from **TC-FV-02** displayed on `f(v)` raster.
- **Run Phase**:
  1. Click and drag the Channel B label on the left margin vertically upward by 1.5 divisions.
  2. Observe the vertical shift of the Lissajous pattern.
  3. Click and drag the Channel A label horizontally (or scroll wheel) to shift the pattern to the right by 1.5 divisions.
  4. **Right-click** directly on the Channel B label.
  5. **Right-click** directly on the Channel A label.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Dragging Ch B shifts the entire Lissajous figure vertically upward.
    - Dragging Ch A shifts the entire figure horizontally to the right.
    - Right-clicking Ch B label resets vertical offset back to 0.0 V.
    - Right-clicking Ch A label resets horizontal offset back to 0.0 V.
    - The figure centers symmetrically at (0, 0).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous 2D position translation; instant zero-offset reset upon right-click.

---

#### TC-FV-08: Interactive Measurement Cursor & Differential Inspection (Vx, Vy)

*Validates 2D crosshair coordinate tracking, instantaneous X and Y voltage readouts, and delta calculations.*

- **Preparation Phase**:
  - Input: 1 kHz Sine, 2.00 Vpp (amplitude 1.00 V) on Ch A (X) and Ch B (Y), 0° phase shift (45° diagonal line from -1V, -1V to +1V, +1V).
  - Both channels on `±2 V`, centered at (0, 0).
- **Run Phase**:
  1. Position mouse over the top-right end of the diagonal line.
  2. **Right-click and hold** the mouse button.
  3. Read the coordinate box overlay.
  4. While holding **`Shift`**, **Right-click** at the origin (0V, 0V) to anchor reference point.
  5. Move mouse to the positive tip (+1V, +1V) and right-click.
  6. Read differential values Δ Vx and Δ Vy.
  7. Press **`Delete`** key to clear reference marker.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Single right-click displays gray crosshairs and reads:
      ```text
      ChA (X): +1.00 V (Cur: +1.00 V)
      ChB (Y): +1.00 V (Cur: +1.00 V)
      ```
    - Differential measurement anchored at (0, 0) and probed at (+1V, +1V) reads:
      ```text
      ΔChA: +1.00 V
      ΔChB: +1.00 V
      ```
    - Tolerances: ± 30 mV on both axes.
    - Pressing `Delete` clears the yellow reference crosshair immediately.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: 2D cursor accurately maps physical coordinates on both channels simultaneously within <= ± 3%.

---

## 6. Part III: Spectrum Analyzer Mode FFT (Frequency Domain)

The **`FFT`** (Fast Fourier Transform / Discrete Fourier Transform) engine transforms raw time-domain digitized buffers into spectral magnitude distributions. This mode is utilized to measure spectral purity, harmonic distortion, intermodulation, carrier leakage, and spurious emissions.

```mermaid
flowchart TB
    subgraph Spectrum["Frequency Domain Spectrum (FFT)"]
        direction TB
        subgraph Peaks["Spectral Peaks & Harmonics"]
            direction LR
            H1["Fundamental (f0)<br/>0 dBV (Carrier)"]
            H3["3rd Harmonic (3f0)<br/>-20 dBV (-20 dBc)"]
            H5["5th Harmonic (5f0)<br/>-40 dBV (-40 dBc)"]
        end
        NF["Broadband Noise Floor (-60 to -80 dBV)"]
        Peaks --> NF
    end
```

---

### Category 10: Spectral Purity & Harmonic Analysis

---

#### TC-FFT-01: Fundamental Spectral Peak Identification & Frequency Accuracy

*Validates Fourier bin calculation, peak frequency interpolation, and dynamic range noise floor.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Pure Sine wave, 10.00 kHz, 2.00 Vpp (amplitude 1.00 V / 0.707 Vrms ≈ -3.01 dBV), 0 V offset, low THD (< 0.05%). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 10000 Hz, 2000 mVpp, Noise: `0 mV`.
  - **Oscilloscope Configuration**:
    - Select **`FFT`** tab on the main display.
    - Channel A: Enabled, Range `±2 V`, Coupling `DC`, Probe `1X`.
    - Windowing: `Hann` (or `Blackman-Harris`).
    - Display Unit: `dBV`.
    - Frequency Scale: Linear or Log.
- **Run Phase**:
  1. Switch to the `FFT` tab.
  2. Observe the spectral plot across the frequency span.
  3. Verify the location and prominence of the primary spectral peak.
  4. Measure the baseline noise floor level away from the peak.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Exactly one prominent spectral peak appears on the raster, located precisely at **10.0 kHz** (± 0.5%).
    - The peak magnitude reads approximately **-3.0 dBV** (± 0.5 dBV), matching 0.707 Vrms into high impedance.
    - The baseline noise floor across out-of-band frequencies sits below **-65 dBV** (providing > 60 dB of clear spurious-free dynamic range, SFDR).
    - No spurious spectral lines appear outside the fundamental.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Peak detected at 10.0 kHz ± 50 Hz; amplitude -3.0 dBV ± 0.5 dBV; SFDR > 60 dB.

---

#### TC-FFT-02: Harmonic Distortion & Square Wave Odd Harmonics

*Validates Fourier series harmonic series decomposition (1f, 3f, 5f, 7f) and relative decibel attenuation.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Symmetrical Square wave (50.0% duty cycle), 1.00 kHz, 2.00 Vpp (amplitude 1.00 V), 0 V offset, fast rise time (< 20 ns). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Square, 1000 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**:
    - `FFT` tab, Ch A `±2 V`.
    - Windowing: `FlatTop` or `Hann`.
    - Display Unit: `dBV`.
    - Frequency Axis: Linear, Span encompassing up to 10 kHz.
- **Run Phase**:
  1. Observe the harmonic spectrum displayed on the `FFT` raster.
  2. Identify the fundamental frequency peak and subsequent harmonic spikes.
  3. Note the frequencies and relative magnitudes of the 2nd, 3rd, 4th, and 5th harmonics.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Fundamental (f1 = 1 kHz)**: Dominant primary peak at 1.0 kHz (0 dB relative reference).
    - **3rd Harmonic (f3 = 3 kHz)**: Distinct peak at 3.0 kHz, attenuated by approximately **-9.54 dB** (20 log10(1/3)) relative to the fundamental.
    - **5th Harmonic (f5 = 5 kHz)**: Peak at 5.0 kHz, attenuated by approximately **-13.98 dB** (20 log10(1/5)) relative to fundamental.
    - **7th Harmonic (f7 = 7 kHz)**: Peak at 7.0 kHz, attenuated by approximately **-16.90 dB** (20 log10(1/7)).
    - **Even Harmonics (2 kHz, 4 kHz, 6 kHz)**: Deeply suppressed (> 35 dB down from fundamental), verifying 50% square wave symmetry.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Odd harmonics appear at 3f, 5f, 7f with amplitudes matching theoretical values within ± 1.5 dB; even harmonics suppressed by > 30 dB.

---

#### TC-FFT-03: FFT Windowing Function Comparison & Sidelobe Leakage

*Validates spectral leakage suppression, main-lobe broadening, and window selection behavior.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave at an asynchronous non-integer bin frequency: 10.333 kHz, 2.00 Vpp (amplitude 1.00 V), 0 V offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 10333 Hz, 2000 mVpp.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A `±2 V`, Unit `dBV`.
- **Run Phase**:
  1. Open the **Window** selector dropdown in the `FFT` panel.
  2. Select **`Rectangular`** and observe the spectral skirts around the peak.
  3. Select **`Hamming`**, then **`Hann`**.
  4. Select **`Blackman-Harris`**.
  5. Select **`FlatTop`**.
- **Evaluation Phase**:
  - **Expected Outcome**:


    | Window Type        | Main Lobe Width       | Sidelobe Leakage / Skirt Behavior                                                               | Primary Application                                    |
    | ------------------ | --------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
    | `Rectangular`      | Very narrow           | Severe spectral leakage; wide skirts spreading into noise floor                                 | Transients, bursts completely contained in buffer      |
    | `Hann` / `Hamming` | Moderate              | High suppression; skirts drop rapidly > 30 dB                                                   | General-purpose continuous tones, speech               |
    | `Blackman-Harris`  | Slightly wider        | Exceptional sidelobe suppression (> 70 dB rejection); noise floor drops to baseline immediately | Harmonic distortion, searching for weak adjacent tones |
    | `FlatTop`          | Broad / flattened top | Moderate leakage; exact amplitude accuracy (± 0.1 dB) regardless of bin alignment              | Calibration, precision voltage/amplitude measurement   |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Visible spectral leakage suppression matching theoretical window properties; FlatTop yields maximum amplitude accuracy.

---

### Category 11: FFT Display Units, Cursors & Scale Modes

---

#### TC-FFT-04: Display Units & Amplitude Scaling (dBFS, Voltage, dBV, dBm)

*Validates logarithmic decibel conversions, reference impedance scaling, and linear voltage mode.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Calibrated Sine wave, 1.00 kHz, 2.828 Vpp (amplitude 1.414 V / 1.000 Vrms). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sine, 1000 Hz, 2828 mVpp.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A Range `±5 V` (Full Scale ≈ 8 Vpp), Window: `FlatTop`.
- **Run Phase**:
  1. In the `FFT` panel, locate the **Display Unit** dropdown.
  2. Sequentially select each unit:
     - `Voltage` (Linear RMS)
     - `dBV` (0 dBV = 1.0 Vrms)
     - `dBu` (0 dBu = 0.7746 Vrms)
     - `dBm` (0 dBm = 1 mW into 50 Ω -> 0.2236 Vrms)
     - `dBFS` (Decibels relative to ADC Full Scale)
  3. Observe the peak value and vertical axis unit markings at each setting.
- **Evaluation Phase**:
  - **Expected Outcome**:


    | Display Unit Mode | Expected Peak Reading for 1.00 Vrms Input | Reference Standard                  |
    | ----------------- | ----------------------------------------- | ----------------------------------- |
    | **`Voltage`**     | 1.00 V (± 0.05 V)                        | Linear Volts RMS                    |
    | **`dBV`**         | **0.0 dBV** (± 0.3 dB)                   | 20 log10(1.0 V / 1.0 V)             |
    | **`dBu`**         | **+2.2 dBu** (± 0.3 dB)                  | 20 log10(1.0 V / 0.7746 V)          |
    | **`dBm`**         | **+13.0 dBm** (± 0.3 dB)                 | 10 log10((1.0^2 / 50) / 0.001 W)    |
    | **`dBFS`**        | Approximately**-9.0 dBFS** (± 1.0 dB)    | Relative to scope ADC clipping rail |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Readout values match mathematical conversions within <= ± 0.5 dB.

---

#### TC-FFT-05: Logarithmic vs. Linear Frequency Horizontal Axis Scaling

*Validates horizontal decade compression, decade tick alignment, and linear span expansion.*

- **Preparation Phase**:
  - Input: Multi-tone or square wave with harmonics spanning from 100 Hz to 50 kHz.
  - Oscilloscope: `FFT` tab, Ch A `±2 V`, Unit `dBV`.
- **Run Phase**:
  1. Locate the **Log/Lin** frequency scale toggle in the `FFT` panel.
  2. Toggle to **`Linear`** mode.
  3. Observe horizontal grid markings: grid lines are equally spaced in frequency (e.g., 10 kHz, 20 kHz, 30 kHz...).
  4. Toggle to **`Logarithmic`** mode.
  5. Observe the distribution of decades (100 Hz, 1 kHz, 10 kHz, 100 kHz).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Linear Scale**: Frequency spacing between grid lines is constant. Low-frequency details (< 1 kHz) are tightly bunched against the left margin.
    - **Logarithmic Scale**: Each decade spans an equal horizontal distance. Low-frequency peaks (e.g. 100 Hz, 500 Hz, 1 kHz) expand across the left side, while high frequencies compress cleanly, enabling simultaneous inspection of audio fundamentals and ultrasonic harmonics.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Correct logarithmic graticule geometry; smooth transition without visual glitching.

---

#### TC-FFT-06: Spectrum Persistence (Pers) & Peak Envelope Hold

*Validates spectral peak accumulation, transient capture, and frequency-sweep tracking.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Frequency sweep, 1 kHz to 20 kHz, Sweep time 2.0 s, Sine wave, 1.0 Vpp (amplitude 500 mV). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab -> Sweep mode: `Up`, Low: `1000 Hz`, High: `20000 Hz`, Step: `500 Hz`, Δ t: `0.05 s`.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A `±2 V`, Unit `dBV`.
- **Run Phase**:
  1. Observe the sweeping peak in normal mode (a single spike moves horizontally across the raster, clearing each frame).
  2. In the `FFT` panel, check the **`Pers`** checkbox for Channel A.
  3. Allow the generator to complete 5 complete sweep cycles (10 seconds).
  4. Observe the cumulative trace envelope.
  5. Uncheck **`Pers`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - With **`Pers`** enabled, historical spectral peaks remain illuminated on screen, building up a solid flat-top spectral envelope across the entire swept band (1 kHz - 20 kHz).
    - Any intermittent frequency glitches or dropouts are permanently captured in the cumulative persistence buffer.
    - Unchecking `Pers` instantly purges the persistent layer, reverting to single-sweep instantaneous trace updates.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous peak envelope retention across full sweep span; instant buffer clearance on toggle off.

---

#### TC-FFT-07: Interactive Spectral Cursor & Peak Frequency / Amplitude Readout

*Validates single-cursor spectral tracking, interpolated peak extraction, and dB readout.*

- **Preparation Phase**:
  - Input: 5.00 kHz Sine wave, 2.00 Vpp (amplitude 1.00 V / -3.0 dBV), 0 V offset on Ch A.
  - Oscilloscope: `FFT` tab, Ch A `±2 V`, Unit `dBV`, Window: `FlatTop`.
- **Run Phase**:
  1. Move mouse cursor over the peak at 5.00 kHz.
  2. **Right-click and hold** the mouse button.
  3. Inspect the measurement overlay box.
  4. Drag the cursor down into the noise floor.
  5. Release right mouse button.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Right-clicking renders gray crosshairs.
    - Measurement overlay displays:
      ```text
      F: 5.00 kHz
      ChA: -3.0 dBV (Cur: -3.0 dBV)
      ```
    - Frequency reads 5.00 kHz ± 20 Hz.
    - Magnitude reads -3.0 dBV ± 0.3 dBV.
    - Dragging into the noise floor reflects actual floor level (e.g. -72 dBV).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cursor frequency matches input within <= ± 0.5%; amplitude matches within <= ± 0.5 dB.

---

#### TC-FFT-08: Differential Spectral Cursors (ΔF, ΔdB)

*Validates dual-cursor delta frequency, relative harmonic attenuation, and intermodulation spacing.*

- **Preparation Phase**:
  - Input: 1.00 kHz Square wave, 2.0 Vpp (amplitude 1.0 V) on Ch A (Fundamental at 1 kHz, 3rd harmonic at 3 kHz).
  - Scope: `FFT` tab, Unit `dBV`, Window: `FlatTop`.
- **Run Phase**:
  1. Position mouse on the apex of the fundamental peak (1.00 kHz).
  2. Press **`Shift + Right-Click`** to anchor reference marker.
  3. Release Shift and mouse button. Observe anchored yellow crosshair.
  4. Move mouse to the apex of the 3rd harmonic peak (3.00 kHz) and **Right-click and hold**.
  5. Read differential values Δ F and ΔdB.
  6. Press **`Delete`** key to clear reference point.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Reference point anchors permanently at (1.00 kHz, -1.0 dBV).
    - Probing the 3rd harmonic at 3.00 kHz displays:
      ```text
      F: 3.00 kHz
      ΔF: +2.00 kHz
      ChA: -10.5 dBV (Cur: -10.5 dBV)
      ΔChA: -9.5 dBV
      ```
    - Measured Δ F reads +2.00 kHz ± 10 Hz.
    - Relative harmonic attenuation ΔdB reads -9.5 dB ± 0.5 dB.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Precise differential frequency and harmonic suppression calculation; instant marker removal on Delete.

---

#### TC-FFT-09: Dual-Channel Spectrum Inspection (Ch A vs. Ch B)

*Validates multi-channel concurrent FFT transforms, independent spectrum rendering, and color alignment.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A: 2.00 kHz Sine, 1.00 Vpp (amplitude 500 mV).
    - Ch B: 7.00 kHz Sine, 1.00 Vpp (amplitude 500 mV).
  - **Internal Generator (Fallback)**:
    - **Gen** tab -> Ch A: `Sine`, 2000 Hz, 1000 mVpp.
    - **Gen** tab -> Ch B: `Sine`, 7000 Hz, 1000 mVpp.
  - **Oscilloscope Configuration**: `FFT` tab, both Ch A and Ch B enabled, `±2 V`, Unit `dBV`.
- **Run Phase**:
  1. Verify both Channel A (Blue) and Channel B (Red) checkboxes are enabled in the FFT panel.
  2. Observe the raster display.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Both spectral curves are computed and rendered concurrently in their respective channel colors.
    - Channel A displays a sharp peak at 2.0 kHz.
    - Channel B displays a sharp peak at 7.0 kHz.
    - Neither channel introduces false intermodulation spurs or crosstalk into the other channel's FFT spectrum.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Independent, concurrent dual-channel FFT execution without inter-channel artifacts.

---

#### TC-FFT-10: Input Range Sensitivity & Noise Floor Dynamic Range

*Validates ADC front-end gain influence on spectral noise floor and quantization noise.*

- **Preparation Phase**:
  - Low-amplitude signal: 10.0 kHz Sine, 50 mVpp (amplitude 25 mV / 17.7 mVrms ≈ -35 dBV). Connect to Ch A.
  - Scope: `FFT` tab, Unit `dBV`, Window: `Hann`.
- **Run Phase**:
  1. Set Ch A range dropdown to **`±10 V`** (High full-scale range).
  2. Observe the noise floor level and the low-amplitude peak visibility.
  3. Step the Ch A range dropdown down through:
     - `±5 V`
     - `±2 V`
     - `±500 mV`
     - `±200 mV` (Optimal full-scale sensitivity).
  4. Observe how the noise floor responds at each step.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At `±10 V`, the noise floor is relatively high (approx. -55 dBV) due to ADC quantization noise across the large input range. The 50 mVpp peak barely emerges above the floor.
    - As the input range is stepped down to `±200 mV`, the internal pre-amplifier gain increases.
    - The noise floor drops dramatically (down to -80 dBV or lower), while the signal peak remains rock-solid at -35 dBV.
    - Signal-to-Noise Ratio (SNR) improves by > 25 dB.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Noise floor drops systematically with each downward range selection; peak amplitude remains calibrated at -35 dBV ± 0.5 dBV.

---

## 7. Part IV: Frequency Response Analysis Mode f(f) (Bode Plots)

The **`f(f)`** mode executes automated, synchronized stepped frequency sweeps across a Device Under Test (DUT). By measuring the ratio of the output response (Vout) relative to the reference stimulus (Vin) at discrete frequency steps, `fynescope` constructs comprehensive **Bode Plots** displaying transfer gain/attenuation (in dB) and phase shift (in degrees) across logarithmic frequency spans.

```
       Gain (dB)                                                Phase (deg)
          ▲                                                          ▲
      0 dB┼──────────────.                                     +90°  ┼ 
          │               \ (-3 dB Cutoff)                           │
    -10 dB┤                \                                     0°  ┼─────────── (0° Phase)
          │                 \                                        │
    -20 dB┤                  \ (-20 dB/dec Roll-off)           -45°  ┼     .     (-45° at fc)
          │                   \                                      │      \
    -40 dB┤                    \                               -90°  ┼───────'── (-90° Lag)
          └──────────────┬───────────────────► Frequency (Hz)        └───────────► Frequency (Hz)
                        f_c
```

---

### Category 12: Frequency Response & Filter Characterization

---

#### TC-FF-01: Unity Gain Flat Loopback Baseline (BNC Thru Cable Verification)

*Validates measurement channel balance, baseline magnitude flatness, and zero phase offset.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Connect generator output to a 50Ω BNC T-adapter.
    - Route one leg directly to **Channel A** (Reference Input).
    - Route the second leg via an equal-length BNC cable directly to **Channel B** (DUT Response).
    - Generator Amplitude: 2.00 Vpp (amplitude 1.00 V), Offset: 0 V.
  - **Internal Generator (Fallback)**:
    - Connect PicoScope front-panel **Gen** output via BNC cable and T-splitter to both **Ch A** and **Ch B**.
    - In demo mode (`-demo` / `-sim`), internal loopback is routed automatically in software.
  - **Oscilloscope Configuration**:
    - Select **`f(f)`** tab on the main display.
    - Channel A: `Enabled` checked, `Ref` radio checked, Range: `±2 V`.
    - Channel B: `Enabled` checked, `Phase` checked, `Ref` unchecked, Range: `±2 V`.
    - Sweep Parameters:
      - `Start`: `100 Hz`
      - `Stop`: `100000 Hz` (100 kHz)
      - `Pts/dec`: `20`
- **Run Phase**:
  1. Click the **Play/Run** button to initiate the automated Bode sweep.
  2. Observe the current frequency readout (`Freq`) stepping across decades.
  3. Allow the sweep to progress from 100 Hz to 100 kHz.
  4. Inspect the resulting magnitude curve (solid trace) and phase curve (dashed trace).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Magnitude Response (|H(f)|)**: Perfectly flat line across all four decades (100 Hz to 100 kHz) sitting at **0.0 dB** (± 0.2 dB).
    - **Phase Response (Φ(f))**: Flat line sitting at **0.0°** (± 1.5°), verifying zero phase difference between channels.
    - Zero unexpected peaks, notches, or measurement dropouts.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Magnitude 0.0 dB ± 0.2 dB; phase 0° ± 2° across entire sweep span.

---

#### TC-FF-02: 1st-Order Low-Pass Filter Cutoff & Roll-off Verification

*Validates -3 dB cutoff frequency detection, -20 dB/decade roll-off slope, and -45° phase lag.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - Build a passive 1st-order RC Low-Pass Filter: R = 1.0 kΩ (± 1%), C = 159 nF (or 150 nF + 10 nF) -> Theoretical Cutoff fc = 1 / 2π RC ≈ 1000 Hz (1.00 kHz).
    - Connect Generator Output to Filter Input and Scope **Channel A** (Reference).
    - Connect Filter Output across capacitor to Scope **Channel B** (Response).
  - **Software / Demo Setup (Fallback)**:
    - In demo mode, enable the built-in simulated RLC Lowpass filter or digital filter on Channel B with cutoff set to 1000 Hz.
  - **Oscilloscope Configuration**:
    - `f(f)` tab.
    - Ch A: Enabled, `Ref` checked.
    - Ch B: Enabled, `Phase` checked.
    - Sweep Range: `Start`: `10 Hz`, `Stop`: `100000 Hz` (100 kHz), `Pts/dec`: `30`.
- **Run Phase**:
  1. Click the **Play/Run** button to start the sweep.
  2. Observe the real-time drawing of the Bode magnitude and phase curves.
  3. After sweep completes, inspect the low-frequency passband, the cutoff transition, and the high-frequency stopband.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Passband (10 Hz - 100 Hz)**: Magnitude is flat at **0.0 dB** (± 0.3 dB); phase is approximately **0°** (± 3°).
    - **Cutoff Point (fc = 1.00 kHz)**: Magnitude drops to **-3.0 dB** (± 0.5 dB); phase crosses **-45.0°** (± 3.0°).
    - **Stopband (10 kHz - 100 kHz)**: Magnitude rolls off with a constant slope of **-20.0 dB/decade** (at 10 kHz, magnitude is -20 dB ± 1 dB; at 100 kHz, magnitude is -40 dB ± 1.5 dB).
    - **High-Frequency Phase Limit**: Phase asymptotically approaches **-90.0°** lag.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cutoff magnitude -3.0 dB ± 0.5 dB at 1 kHz; cutoff phase -45° ± 3°; roll-off slope -20 dB/decade ± 1 dB.

---

#### TC-FF-03: High-Pass Filter Characterization

*Validates high-pass passband transmission, +45° phase lead at cutoff, and +20 dB/decade rejection.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - 1st-order RC High-Pass Filter: C = 159 nF series, R = 1.0 kΩ shunt to ground -> fc ≈ 1000 Hz.
    - Ch A = Filter Input (Ref), Ch B = Filter Output (across resistor).
  - **Software / Demo Setup (Fallback)**:
    - Demo mode: configure high-pass filter (fc = 1000 Hz) on Channel B.
  - **Oscilloscope Configuration**:
    - `f(f)` tab, Ch A `Ref`, Ch B `Phase`.
    - Sweep: `Start`: `10 Hz`, `Stop`: `100000 Hz` (100 kHz), `Pts/dec`: `30`.
- **Run Phase**:
  1. Click **Play/Run** to execute the sweep.
  2. Observe magnitude and phase curves across all 4 decades.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Stopband (10 Hz - 100 Hz)**: Magnitude displays a rising slope of **+20.0 dB/decade** (at 100 Hz, magnitude is approx. -20 dB; at 10 Hz, approx. -40 dB).
    - **Cutoff (fc = 1.00 kHz)**: Magnitude reads **-3.0 dB** (± 0.5 dB); phase displays **+45.0° lead** (± 3.0°).
    - **Passband (10 kHz - 100 kHz)**: Magnitude reaches unity gain **0.0 dB** (± 0.3 dB); phase settles to **0.0°**.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: High-pass -3 dB point at 1 kHz ± 50 Hz with +45° phase lead; +20 dB/decade stopband slope.

---

#### TC-FF-04: 2nd-Order Band-Pass Filter (Center Frequency, Q, Phase Inversion)

*Validates resonant peak transmission, 3 dB bandwidth calculation, and 180° total phase swing.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - 2nd-order series RLC Band-Pass Filter (f0 ≈ 10.0 kHz, Q ≈ 5).
    - Generator to Ch A (Ref) and RLC Input. Ch B to Resistor output.
  - **Software / Demo Setup (Fallback)**:
    - In demo mode, enable the built-in RLC Band-Pass filter with f0 = 10 kHz, Q = 5.
  - **Oscilloscope Configuration**:
    - `f(f)` tab, Ch A `Ref`, Ch B `Phase`.
    - Sweep: `Start`: `1000 Hz`, `Stop`: `100000 Hz` (100 kHz), `Pts/dec`: `50` (high density).
- **Run Phase**:
  1. Start the Bode sweep.
  2. Observe the resonance peak and rapid phase transition around 10 kHz.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Magnitude response peaks sharply at **10.0 kHz** with near 0 dB attenuation.
    - Symmetrical roll-off on both sides of the resonance frequency.
    - **Phase Response**:
      - Below resonance (1 kHz): Phase leads at approximately **+90.0°**.
      - At resonance (10.0 kHz): Phase crosses **exactly 0.0°** with a steep negative slope.
      - Above resonance (100 kHz): Phase lags at approximately **-90.0°** (total 180° phase excursion).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Center frequency 10.0 kHz ± 2%; phase zero-crossing at resonance apex within ± 3°.

---

### Category 13: Sweep Parameters, Auto-Ranging & Bode Cursors

---

#### TC-FF-05: Sweep Resolution & Points per Decade (Pts/dec)

*Validates logarithmic frequency step resolution, frequency interpolation, and execution duration.*

- **Preparation Phase**:
  - RC Filter connected (fc = 1 kHz). Scope in `f(f)` mode, span 100 Hz to 10 kHz (2 decades).
- **Run Phase**:
  1. Set `Pts/dec` display to **`10`**. Execute sweep and note duration (approx. 20 total points).
  2. Set `Pts/dec` display to **`50`**. Execute sweep and observe curve density (100 total points).
  3. Compare the visual smoothness of the two plotted curves.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At `10 Pts/dec`: Sweep finishes very rapidly, but the curve displays visible straight-line segments between discrete frequency points.
    - At `50 Pts/dec`: Sweep takes proportionally longer, but the magnitude and phase curves are completely smooth and resolve fine curvature near the cutoff point.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Correct proportional scaling of step count and duration; high density eliminates polygonal facets.

---

#### TC-FF-06: Cycles / Dwell Time Parameter Tuning

*Validates measurement settling time, low-frequency cycle evaluation, and noise rejection.*

- **Preparation Phase**:
  - Filter setup connected. Sweep start set to low audio frequency: `Start`: `10 Hz`.
- **Run Phase**:
  1. Locate the **Cycles** (or dwell time) control in the `f(f)` panel.
  2. Set Cycles to **`5`** (fast mode). Run sweep.
  3. Set Cycles to **`30`** (high precision mode). Run sweep.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At `5 Cycles`: At 10 Hz, each step evaluates for only 0.5 s (5 x 0.1 s). The sweep is quick, but slight trace fuzz/noise jitter may appear at the lowest frequencies.
    - At `30 Cycles`: At 10 Hz, each step dwells for 3.0 s (30 x 0.1 s). The measurement averages over multiple complete periods, producing an exceptionally clean, noise-free transfer curve even in the presence of line hum.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Increased cycle count visibly improves low-frequency SNR and measurement repeatability.

---

#### TC-FF-07: Auto-Ranging (-ff-auto-range) Dynamic Gain Tracking

*Validates dynamic hardware amplifier ranging during sweep to maximize ADC dynamic range.*

- **Preparation Phase**:
  - Launch `fynescope` with the auto-ranging flag enabled:
    ```bash
    ./fynescope -ff-auto-range
    ```
  - Connect a deep filter (e.g., 2nd-order or 4th-order lowpass filter with > 50 dB stopband attenuation).
  - Scope in `f(f)` mode, span 100 Hz to 100 kHz.
- **Run Phase**:
  1. Start the sweep at 100 Hz with 2.0 Vpp input.
  2. Watch the Channel B voltage range indicator in the panel as the sweep progresses into the deep stopband (> 10 kHz).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - In the passband (0 dB, 2 Vpp), Ch B operates at `±2 V`.
    - As the filter attenuates the signal below -20 dB (200 mVpp), the scope **automatically steps down** Ch B range to `±500 mV`.
    - When attenuation exceeds -40 dB (20 mVpp), the scope switches to `±100 mV` or `±50 mV`.
    - The measured transfer curve maintains clean signal fidelity without bottoming out prematurely into the ADC quantization noise floor, extending effective measurement dynamic range to > 75 dB.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Channel range steps down dynamically during signal attenuation without introducing discontinuity spikes on the Bode plot.

---

#### TC-FF-08: Signal Source Selection (External SCPI Generator vs. Internal AWG)

*Validates SCPI USB command dispatch, frequency register synchronization, and fallback internal AWG routing.*

- **Preparation Phase**:
  - **External Generator**: Compatible USB SCPI generator (e.g. Rigol DG / Siglent SDG) connected via USB cable.
  - In `fynescope`, open the **ExtGen** tab, enter USB VID/PID (or use autodetect), and click **Connect**. Verify status reads `Connected`.
  - In the `f(f)` panel, check the **`Use External Gen`** option.
- **Run Phase**:
  1. Click **Play/Run** in `f(f)` tab.
  2. Observe the front-panel display of the physical external generator during the sweep.
  3. Verify frequency updates on the external generator LCD at each step.
  4. After sweep completes, uncheck `Use External Gen` to revert to internal generator.
  5. Run a second sweep using the internal PicoScope AWG.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - With `Use External Gen` checked, SCPI frequency commands (`:FREQ <val>`) are dispatched across USB in real time. The external generator LCD frequency steps in unison with the on-screen sweep.
    - No USB timeouts or communication hangs occur.
    - When unchecked, the scope immediately commands the internal PicoScope AWG (or demo simulator) without errors.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Flawless USB SCPI command synchronization; seamless toggle between external and internal signal engines.

---

#### TC-FF-09: Interactive Bode Measurement Cursor (F, Gain in dB, Phase in Deg)

*Validates single-cursor Bode plot tracking, dual-axis coordinate extraction, and readout display.*

- **Preparation Phase**:
  - Completed Bode plot from **TC-FF-02** displayed on the `f(f)` raster.
- **Run Phase**:
  1. Position the mouse cursor directly over the -3 dB cutoff region on the magnitude curve.
  2. **Right-click and hold** the mouse button.
  3. Read the measurement overlay box.
  4. Move the cursor horizontally along the frequency axis to the stopband (10 kHz).
  5. Release the right mouse button.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Right-clicking renders gray crosshairs.
    - The measurement overlay displays:
      ```text
      F: 1.00 kHz
      ChB Mag: -3.0 dB (Cur: -3.0 dB)
      ChB Phase: -45.0° (Cur: -45.0°)
      ```
    - At 1.00 kHz: Magnitude reads -3.0 dB ± 0.3 dB; Phase reads -45° ± 3°.
    - At 10.0 kHz: Magnitude reads -20.0 dB ± 0.8 dB; Phase reads -84° ± 3°.
    - Releasing right mouse button clears cursor overlay.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cursor precisely interpolates frequency, gain in dB, and phase in degrees simultaneously.

---

#### TC-FF-10: Differential Bode Cursors & -3 dB Bandwidth Measurement

*Validates dual-cursor differential frequency (bandwidth), delta gain (attenuation), and delta phase.*

- **Preparation Phase**:
  - Completed Low-Pass Filter Bode plot displayed on `f(f)` raster.
- **Run Phase**:
  1. Position mouse on the passband at 100 Hz (0 dB reference).
  2. Press **`Shift + Right-Click`** to anchor the yellow reference marker.
  3. Move mouse to the -3 dB cutoff point (1.00 kHz) and **Right-click and hold**.
  4. Read the differential fields in the measurement box.
  5. Move mouse to 10.0 kHz and read ΔdB (1 decade attenuation).
  6. Press **`Delete`** key to clear reference marker.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Yellow reference crosshair anchors at (100 Hz, 0.0 dB, 0.0°).
    - Probing at the cutoff frequency (1.00 kHz) displays:
      ```text
      F: 1.00 kHz
      ΔF: +900 Hz
      ChB Mag: -3.0 dB
      ΔMag: -3.0 dB
      ChB Phase: -45.0°
      ΔPhase: -45.0°
      ```
    - Probing at 10.0 kHz displays:
      ```text
      ΔMag: -20.0 dB (Roll-off across 1 decade)
      ΔPhase: -84.0°
      ```
    - Pressing `Delete` clears the yellow reference crosshair immediately.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Accurate differential readouts for Δ F, ΔMag in dB, and ΔPhase in degrees; direct readout of -3 dB bandwidth.

---

## 8. Master Test Execution Sign-Off Matrix


| Test ID       | Test Case Name                                        | Target Mode    | Target Subsystem         | Generator Used    | Result (P/F) | Tested By | Date |
| ------------- | ----------------------------------------------------- | -------------- | ------------------------ | ----------------- | ------------ | --------- | ---- |
| **TC-FT-01**  | Continuous Acquisition (Run)                          | `f(t)` Time    | Engine / Raster          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-02**  | Acquisition Freeze (Stop)                             | `f(t)` Time    | State Machine            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-03**  | Single-Shot Transient Capture                         | `f(t)` Time    | Trigger / Memory         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-04**  | Vertical Scale Sensitivity (Voltage Range)            | `f(t)` Time    | Analog Gain / ADC        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-05**  | Coupling Modes (AC vs. DC)                            | `f(t)` Time    | Front-End Filter         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-06**  | Vertical Offset & Right-Click Reset                   | `f(t)` Time    | Offset DAC / GUI         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-07**  | Waveform Inversion (`Inv`)                            | `f(t)` Time    | Math Pipeline            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-08**  | Probe Attenuation (`X10`)                             | `f(t)` Time    | Display Scaling          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-09**  | Multi-Channel Display (Ch A & Ch B)                   | `f(t)` Time    | Interleaving / Color     | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-10**  | Timebase Scaling (T/div)                              | `f(t)` Time    | Timebase Clock           | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-11**  | Interpolation (Linear/Sinc/Dot)                       | `f(t)` Time    | Reconstruction DSP       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-12**  | Resolution (High-Res/ED/Norm)                         | `f(t)` Time    | Decimation Engine        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-13**  | Edge Trigger Slope (Rise/Fall)                        | `f(t)` Time    | Trigger Comparator       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-14**  | Trigger Level Dragging & Tracking                     | `f(t)` Time    | Trigger DAC / GUI        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-15**  | Trigger Hysteresis Adjustment                         | `f(t)` Time    | Noise Rejection          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-16**  | Trigger Delay (Pre/Post Trigger)                      | `f(t)` Time    | Ring Buffer Timing       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-17**  | Trigger Sweep Modes (Auto/Repeat)                     | `f(t)` Time    | Sweep Sequencer          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-17a** | ETS Trigger Threshold Sweep (Int AWG may fail > 4 mV) | `f(t)` Time    | ETS Interleave / Trigger | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-18**  | Dynamic Measurement Cursor                            | `f(t)` Time    | Cursor Engine            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-19**  | Persistent Reference & Delta Markers                  | `f(t)` Time    | Math / Delta             | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-20**  | Marker Deletion (Delete Key)                          | `f(t)` Time    | Event Handler            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-21**  | Time Zoom Window Activation                           | `f(t)` Time    | Multi-Window UI          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-22**  | Viewport Panning in Time Zoom                         | `f(t)` Time    | Deep Buffer Sync         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-23**  | Phosphor Persistence (`Pers`)                         | `f(t)` Time    | Raster Accumulator       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-24**  | Screenshot Export ("R" & "W")                         | `f(t)` Time    | Canvas Serialization     | [ ] Ext / [ ] Int |              |           |      |
| **TC-FT-25**  | Animated GIF Recording (`-gif`)                       | `f(t)` Time    | Video Encoding           | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-01**  | In-Phase Signals (0°) Straight Line                  | `f(v)` X-Y     | 2D Transfer Ratio        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-02**  | Quadrature Phase (90°) Circle/Ellipse                | `f(v)` X-Y     | Orthogonal Mapping       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-03**  | Anti-Phase (180°) Inverted Diagonal                  | `f(v)` X-Y     | Polarity Mapping         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-04**  | Frequency Ratio 1:2 Figure-Eight                      | `f(v)` X-Y     | Harmonic Lissajous       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-05**  | X-Axis Channel Reassignment                           | `f(v)` X-Y     | Input Multiplexing       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-06**  | Independent Voltage Scaling                           | `f(v)` X-Y     | Dual Scale Mapping       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-07**  | Offset Dragging & Right-Click Reset                   | `f(v)` X-Y     | 2D Center Dragging       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FV-08**  | 2D Cursor & Differential (Vx, Vy)                     | `f(v)` X-Y     | Coordinate Engine        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-01** | Fundamental Spectral Peak Accuracy                    | `FFT` Spectrum | DFT Bin Calculation      | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-02** | Harmonic Distortion (Square Wave)                     | `FFT` Spectrum | Harmonic Purity          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-03** | Windowing Functions Leakage Check                     | `FFT` Spectrum | Windowing DSP            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-04** | Display Units (dBFS, V, dBV, dBm)                     | `FFT` Spectrum | Unit Scaling             | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-05** | Logarithmic vs. Linear Span                           | `FFT` Spectrum | Horizontal Scale         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-06** | Spectral Persistence (`Pers`)                         | `FFT` Spectrum | Peak Accumulator         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-07** | Interactive Peak Cursor                               | `FFT` Spectrum | Peak Tracking            | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-08** | Differential Spectral Cursors                         | `FFT` Spectrum | Delta F / Delta dB       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-09** | Dual-Channel Spectrum Inspection                      | `FFT` Spectrum | Multi-Trace DFT          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FFT-10** | Range Sensitivity & Floor Dynamic Range               | `FFT` Spectrum | Pre-amp / SFDR           | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-01**  | Unity Gain Loopback Baseline                          | `f(f)` Bode    | Calibration Zero         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-02**  | 1st-Order Low-Pass Filter Cutoff                      | `f(f)` Bode    | -3dB / Roll-off          | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-03**  | High-Pass Filter Characterization                     | `f(f)` Bode    | Phase Lead / Rejection   | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-04**  | 2nd-Order RLC Band-Pass Filter                        | `f(f)` Bode    | Resonance / Q / Phase    | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-05**  | Sweep Resolution (`Pts/dec`)                          | `f(f)` Bode    | Density / Duration       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-06**  | Cycles / Dwell Tuning                                 | `f(f)` Bode    | Low-Freq Settling        | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-07**  | Auto-Ranging (`-ff-auto-range`)                       | `f(f)` Bode    | Dynamic Range Boost      | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-08**  | SCPI External Gen vs. Internal AWG                    | `f(f)` Bode    | Generator Dispatch       | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-09**  | Interactive Bode Cursor (dB & Phase)                  | `f(f)` Bode    | Point Evaluation         | [ ] Ext / [ ] Int |              |           |      |
| **TC-FF-10**  | Differential Bode Cursors (Bandwidth)                 | `f(f)` Bode    | -3dB Bandwidth           | [ ] Ext / [ ] Int |              |           |      |

---

## 9. Related Documentation

- **[Features and Controls](Features-and-Controls)**: Comprehensive reference for all on-screen widgets, dials, and keyboard/mouse shortcuts.
- **[Trigger Modes](Trigger-Modes)**: Deep-dive into Advanced, Window, Interval, Pulse Width, Runt, Dropout, and Digital MSO triggering.
- **[Testing & Debugging](Testing-and-Debugging)**: Automated unit testing, dynamic CPU profiling, and 20+ minute automated UI fuzz testing.
- **[Generator Control (Demo)](Generator-Control-(Demo))**: Full configuration guide for the software signal generator in demo mode.
