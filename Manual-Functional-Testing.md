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
> **Why External is Preferred**: An external, standalone function/arbitrary waveform generator (e.g., Rigol DG, Siglent SDG, Keysight, or USB SCPI generator) is electrically and temporally independent of the oscilloscope host computer. It provides an uncoupled timebase reference, prevents internal ground bounce/DAC crosstalk from masking ADC defects, and exercises the physical BNC connectors, relay switches, and analog front-end amplifiers.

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

| Item | Requirement / Description | Status |
|---|---|---|
| **Host System** | Linux (Ubuntu/Debian) or Windows (10/11) with OpenGL-compatible GPU | [ ] |
| **Oscilloscope** | PicoScope 2000A / 2000A MSO Series (or `-demo` / `-sim` simulator) | [ ] |
| **Signal Source** | **Preferred**: Standalone Function Generator (Sine, Square, Triangle, Ramp, DC)<br>**Fallback**: PicoScope Built-in AWG (or Demo Generator) | [ ] |
| **Interconnects** | 2x 50Ω BNC cables, 1x BNC T-adapter, 2x 10:1 passive probes | [ ] |
| **Software Build** | `fynescope` compiled with appropriate tags (`go build -o fynescope` or `-tags=demo`) | [ ] |

---

## 4. Test Suite: Time-Domain f(t) Mode

### Category 1: Acquisition Engine & Execution Lifecycle

---

#### TC-FT-01: Continuous Acquisition & Live Refresh (Run Mode)
*Validates continuous block acquisition, real-time waveform rendering, and graticule alignment.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Configure Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$ ($0.707\text{ V}_{\text{rms}}$), $0.0\text{ V}$ DC offset, high-Z load. Connect to Scope Ch A.
  - **Internal Generator (Fallback)**: Open **Gen** tab $\rightarrow$ Waveform: `Sine`, Frequency: `1000 Hz`, Amplitude: `2000 mVpp`, Offset: `0 mV`.
  - **Oscilloscope Configuration**:
    - Main Tab: `f(t)`
    - Channel A: Enabled (`CheckColorPick`), Scale: `500 mV/div`, Coupling: `DC`, Probe: `1X`, Invert: Off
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
    - Vertical peak-to-peak amplitude spans exactly **4.0 vertical divisions** ($2.0\text{ V} / 0.5\text{ V/div} = 4\text{ div}$), symmetrically extending 2 divisions above and 2 divisions below the center line.
    - Horizontal period of 1 cycle ($T = 1 / 1\text{ kHz} = 1\text{ ms}$) spans exactly **2.0 horizontal divisions** ($1\text{ ms} / 500\text{ µs/div} = 2\text{ div}$). Across the 10-division graticule, exactly 5 full cycles are visible.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous live sweep with $\le \pm 2\%$ vertical and horizontal visual deviation from graticule marks.

---

#### TC-FT-02: Acquisition Freeze & Buffer Inspection (Stop / Pause Mode)
*Validates acquisition halting, waveform preservation, and post-freeze buffer inspection.*

- **Preparation Phase**:
  - Maintain the active running configuration from **TC-FT-01** (1 kHz Sine wave, continuous live display).
- **Run Phase**:
  1. Left-click the **Play/Pause** button on the top toolbar to halt acquisition.
  2. Observe the icon state change.
  3. Change the generator frequency on the physical generator to $2.00\text{ kHz}$ (or disable output).
  4. Inspect the displayed waveform in `fynescope`.
  5. Left-click the **Play/Pause** button again to resume acquisition.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Clicking Pause toggles the toolbar icon to the paused state.
    - The displayed waveform freezes instantly.
    - Changing or disconnecting the input signal does **not** alter the frozen display; the buffer remains completely intact and legible without visual artifacts or clearing.
    - Re-clicking Play immediately resumes live streaming and reflects the new generator state ($2\text{ kHz}$, 1 cycle per division).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Instant capture freeze on pause; zero display degradation while frozen; immediate clean resumption on play.

---

#### TC-FT-03: Single-Shot Transient Capture (Single Sweep Mode)
*Validates single-shot trigger arming, event qualification, buffer acquisition, and automatic stop transition.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Configure for Manual Single Burst (or pulse), 1 cycle of 1 kHz Sine, 2.0 Vpp. Connect to Ch A. Alternatively, leave generator in continuous mode but keep output switched OFF initially.
  - **Internal Generator (Fallback)**: In **Gen** tab, configure a 1 kHz Sine wave at 2.0 Vpp, but set amplitude to 0 mV (or disable) before arming.
  - **Oscilloscope Configuration**:
    - Channel A: `500 mV/div`, Coupling: `DC`
    - Timebase: `500 µs/div`
    - Trigger Panel: Mode set to `Single`, Type `Simple`, Source `Ch A`, Direction `Rising`, Threshold `+500 mV`.
- **Run Phase**:
  1. Click the **Play/Run** button to arm the trigger engine.
  2. Observe the trigger state indicator in the status area.
  3. Fire one burst from the external generator (or turn generator output ON, or set demo generator amplitude to 2000 mV).
  4. Observe the oscilloscope display and toolbar state.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - While armed and waiting for the transient, the trigger indicator displays `Waiting` or `Ready`, and no new sweeps overwrite the screen.
    - As soon as the signal crosses $+500\text{ mV}$ in the rising direction, the scope captures exactly one complete buffer and freezes.
    - The toolbar button automatically transitions to the **Paused/Stopped** state.
    - The captured transient waveform remains visible on screen, centered around the trigger point.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Engine captures exactly one trigger event and automatically stops without re-triggering.

---

### Category 2: Vertical System & Channel Input Conditioning

---

#### TC-FT-04: Vertical Scale Sensitivity & Dynamic Range (V/div)
*Validates input amplifier gain stages, ADC dynamic range scaling, and graticule division scaling.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: $1.00\text{ kHz}$ Sine wave, $1.00\text{ V}_{\text{pp}}$ ($1000\text{ mV}_{\text{pp}}$), $0.0\text{ V}$ offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $1000\text{ mVpp}$, $0\text{ mV}$ offset.
  - **Oscilloscope Configuration**: Timebase `200 µs/div`, Trigger `Auto`, Ch A Coupling `DC`.
- **Run Phase**:
  1. Open the **Channels** tab in the right-hand panel.
  2. Sequentially change the **V/div** selector for Channel A through the following ranges:
     - `100 mV/div`
     - `200 mV/div`
     - `500 mV/div`
     - `1 V/div`
     - `2 V/div`
  3. At each range setting, observe the peak-to-peak height of the waveform relative to the grid divisions.
- **Evaluation Phase**:
  - **Expected Outcome**:
    | Range (V/div) | Expected Peak-to-Peak Height | Visual Confirmation Checkpoint |
    |---|---|---|
    | `100 mV/div` | 10.0 divisions (exceeds 8-div screen) | Traces reach top/bottom rails; overvoltage/clipping warning indicator active |
    | `200 mV/div` | Exactly 5.0 divisions | Crest at +2.5 div, trough at -2.5 div |
    | `500 mV/div` | Exactly 2.0 divisions | Crest at +1.0 div, trough at -1.0 div |
    | `1 V/div` | Exactly 1.0 division | Crest at +0.5 div, trough at -0.5 div |
    | `2 V/div` | Exactly 0.5 division | Signal visibly compressed around center line |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Waveform height matches expected divisions within $\pm 2\%$ at all ranges; no rendering distortion or clipping bugs outside expected ADC saturation.

---

#### TC-FT-05: Input Coupling Modes (DC Coupling vs. AC Coupling)
*Validates DC offset passthrough versus AC coupling high-pass filter DC rejection.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, $1.00\text{ kHz}$, $1.00\text{ V}_{\text{pp}}$ with a $+2.00\text{ V}$ DC offset ($V_{\text{high}} = +2.5\text{ V}$, $V_{\text{low}} = +1.5\text{ V}$). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, Amplitude: `1000 mVpp`, Offset: `+2000 mV`.
  - **Oscilloscope Configuration**:
    - Channel A: Scale `1 V/div`, Invert: Off, Offset: `0.0 V`
    - Timebase: `500 µs/div`, Trigger: Mode `Auto`, Threshold `+2000 mV`
- **Run Phase**:
  1. In the Channel A controls, ensure Coupling is set to **`DC`**.
  2. Observe the vertical position of the signal baseline on the graticule.
  3. Switch Coupling from **`DC`** to **`AC`**.
  4. Wait 2 seconds for the AC coupling high-pass filter settling time.
  5. Observe the new vertical center of the signal.
  6. Switch back to **`DC`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **DC Mode**: The waveform is centered vertically at **$+2.0\text{ divisions}$** above the horizontal centerline ($0\text{ V}$ axis), spanning from $+1.5\text{ div}$ to $+2.5\text{ div}$.
    - **AC Mode**: The $+2.0\text{ V}$ DC component is blocked by the front-end AC capacitor. The waveform settles down to be centered **exactly at $0.0\text{ divisions}$** (the center graticule line), spanning from $-0.5\text{ div}$ to $+0.5\text{ div}$.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: AC coupling suppresses the DC offset completely; waveform centers at 0V with identical $1.0\text{ V}_{\text{pp}}$ amplitude.

---

#### TC-FT-06: Vertical Position Offset & Instant Zero Reset (Right-Click)
*Validates channel baseline vertical dragging, fine scrolling, and rapid zero-reset interaction.*

- **Preparation Phase**:
  - Input: $1\text{ kHz}$ Sine, $1.0\text{ V}_{\text{pp}}$, $0\text{ V}$ offset on Channel A.
  - Oscilloscope: Ch A `500 mV/div`, Timebase `500 µs/div`, centered on screen.
- **Run Phase**:
  1. Hover the mouse cursor over the `chA` channel label on the left margin.
  2. Left-click and drag the label vertically upward by approximately 2 divisions ($+1.0\text{ V}$).
  3. Use the mouse scroll wheel while hovering over the label to make fine vertical adjustments.
  4. Observe the waveform baseline following the label.
  5. **Right-click** directly on the `chA` channel label.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Dragging the label moves the entire Channel A trace smoothly up and down across the raster.
    - Scrolling the mouse wheel smoothly steps the offset up or down in discrete increments.
    - Right-clicking directly on the channel label immediately resets the vertical offset to **$0.0\text{ V}$**, re-centering the trace on the central graticule axis.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Smooth, tear-free vertical offset dragging; instant zero-offset restoration upon right-click.

---

#### TC-FT-07: Waveform Inversion (Inv) & Polarity
*Validates mathematical sign inversion of input channel ADC samples.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Ramp Up (Sawtooth) waveform, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset. (A slow rising ramp followed by an abrupt vertical drop). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Waveform: `RampUp`, Frequency: `1000 Hz`, Amplitude: `2000 mVpp`.
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Timebase `500 µs/div`, Trigger `Auto`, Direction `Rising`.
- **Run Phase**:
  1. Observe the normal Ramp Up waveform on screen (gradual rising slope from left to right, sharp vertical falling edge).
  2. In the Channel A controls panel, check the **`Inv`** checkbox.
  3. Observe the inverted waveform.
  4. Uncheck **`Inv`** to restore standard polarity.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - When **`Inv`** is enabled, the waveform is mathematically inverted around the $0\text{ V}$ axis.
    - The slow rising ramp becomes a slow falling ramp (Ramp Down), and the sharp drop becomes a sharp rising transition.
    - Peak voltages invert ($+1.0\text{ V}$ becomes $-1.0\text{ V}$).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Exact polarity reversal across all samples without phase delay or offset drift.

---

#### TC-FT-08: Probe Attenuation Multiplier (X10)
*Validates 10:1 probe factor voltage rescaling, graticule unit update, and measurement accuracy.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$. Connect to Ch A using a standard passive probe switched to **1X** (or direct BNC).
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: Ch A Scale `500 mV/div`, Timebase `500 µs/div`.
- **Run Phase**:
  1. Note the current voltage per division (`500 mV/div`). The $2.0\text{ V}_{\text{pp}}$ signal spans 4 divisions.
  2. Toggle the **`X10`** checkbox in the Channel A panel.
  3. Inspect the voltage range indicator, vertical graticule labels, and cursor values.
  4. If using a physical 10:1 probe, switch the probe hardware slider to 10X and set generator to $20.0\text{ V}_{\text{pp}}$ to verify real high-voltage scaling.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Enabling **`X10`** multiplies all voltage calculations and label scales by 10.
    - The displayed scale transitions from `500 mV/div` to `5 V/div`.
    - With a $2\text{ V}_{\text{pp}}$ input (1X physical), the trace contracts to 0.4 divisions. With a physical 10X probe and $20\text{ V}_{\text{pp}}$ input, the trace spans exactly 4 divisions ($20\text{ V} / 5\text{ V/div} = 4\text{ div}$).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Voltage labels, cursor measurements, and raster scale adapt seamlessly by $10\times$.

---

#### TC-FT-09: Multi-Channel Simultaneous Display (Ch A & Ch B)
*Validates dual-channel concurrent acquisition, distinct trace coloring, and independent channel scaling.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Generator Out 1: $1.00\text{ kHz}$ Sine, $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset $\rightarrow$ Scope Ch A.
    - Generator Out 2: $1.00\text{ kHz}$ Square, $1.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset, $90^\circ$ phase shift $\rightarrow$ Scope Ch B.
    - *(If using single-output generator: use a BNC T-adapter to route the same 1 kHz sine wave to both Ch A and Ch B).*
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$.
    - **Gen** tab $\rightarrow$ Ch B: `Square`, $1000\text{ Hz}$, $1000\text{ mVpp}$, Phase: $90^\circ$.
  - **Oscilloscope Configuration**:
    - Channel A: Enabled, `500 mV/div`, Coupling `DC`, Color: Blue
    - Channel B: Enabled, `200 mV/div`, Coupling `DC`, Color: Red/Amber
    - Timebase: `500 µs/div`, Trigger: Source `Ch A`
- **Run Phase**:
  1. Verify both Channel A and Channel B are enabled in the Channels panel.
  2. Drag Channel A label slightly up ($+1\text{ div}$) and Channel B label slightly down ($-1\text{ div}$) to cleanly separate the two traces.
  3. Toggle the Trigger source between `Ch A` and `Ch B` in the Time Division panel.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Both waveforms render simultaneously on the `f(t)` raster in real time without flicker or channel interleaving errors.
    - Channel A displays 4 divisions peak-to-peak ($2.0\text{ V} / 0.5\text{ V/div}$).
    - Channel B displays 5 divisions peak-to-peak ($1.0\text{ V} / 0.2\text{ V/div}$).
    - The $90^\circ$ phase difference is clearly visible (Ch B square wave transitions at the zero-crossing / peak of Ch A sine wave).
    - Switching trigger source locks stabilization to the respective channel.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Dual-channel concurrent acquisition maintains independent scaling, offset, and color identity.

---

### Category 3: Horizontal System, Timebase & Sampling Modes

---

#### TC-FT-10: Horizontal Timebase Scaling (T/div) & Period Verification
*Validates horizontal sweep timing accuracy, sample clock decimation, and cycle distribution across timebases.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave, $10.00\text{ kHz}$ ($T = 100.0\text{ µs}$), $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $10000\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Coupling `DC`, Trigger `Auto` on Ch A.
- **Run Phase**:
  1. Open the **Time Division** panel on the right.
  2. Adjust the timebase through the following steps:
     - `20 µs/div`
     - `50 µs/div`
     - `100 µs/div`
     - `200 µs/div`
     - `500 µs/div`
  3. Count the number of complete cycles displayed across the 10-division horizontal raster.
- **Evaluation Phase**:
  - **Expected Outcome**:
    | Timebase Setting | Time for 1 Cycle ($100\text{ µs}$) | Expected Cycles per 10 Div ($T_{\text{screen}} = 10 \times T_{\text{div}}$) |
    |---|---|---|
    | `20 µs/div` | Exactly 5.0 horizontal divisions | 2 full cycles across screen ($200\text{ µs}$ total) |
    | `50 µs/div` | Exactly 2.0 horizontal divisions | 5 full cycles across screen ($500\text{ µs}$ total) |
    | `100 µs/div` | Exactly 1.0 horizontal division | 10 full cycles across screen ($1.0\text{ ms}$ total) |
    | `200 µs/div` | Exactly 0.5 horizontal divisions | 20 cycles across screen ($2.0\text{ ms}$ total) |
    | `500 µs/div` | Exactly 0.2 horizontal divisions | 50 cycles across screen ($5.0\text{ ms}$ total) |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Horizontal period matches graticule subdivisions within $\le \pm 1\%$ across all tested timebase ranges.

---

#### TC-FT-11: Waveform Reconstruction & Interpolation Modes (Linear vs. Sinc vs. Dot)
*Validates sample rendering algorithms: discrete point (Dot), raw vector (Linear), and Whittaker-Shannon bandlimited reconstruction ($\sin(x)/x$ Sinc).*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Fast Sine wave near Nyquist limit relative to displayed timebase (e.g., $5.00\text{ MHz}$ sine wave on a $50\text{ ns/div}$ or $20\text{ ns/div}$ timebase, capturing approximately 4–6 discrete samples per period).
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $5\text{ MHz}$ (or highest available frequency in demo mode) on fast timebase (`20 ns/div` or `50 ns/div`).
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Trigger `Simple` `Rising` on Ch A.
- **Run Phase**:
  1. Locate the **Interpolation** mode selector in the Time Division panel.
  2. Select **`Dot`** mode and inspect the waveform.
  3. Select **`Linear`** mode and inspect the waveform.
  4. Select **`Sinc`** ($\sin(x)/x$) mode and inspect the waveform.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Dot**: Only isolated, discrete sample points are rendered on the screen; no connecting lines.
    - **Linear**: Straight line segments connect consecutive samples. On sparse waveforms, visible angular/polygonal vertices are apparent on the sine wave peaks.
    - **Sinc**: Bandlimited Whittaker-Shannon $\sin(x)/x$ interpolation calculates intermediate points, transforming the faceted polygonal waveform into a smooth, mathematically continuous sinusoidal curve with true peak recovery.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Distinct visual behavior corresponding to each mode; Sinc reconstruction restores smooth curvilinear geometry without ringing artifacts.

---

#### TC-FT-12: Oversampling & Resolution Enhancement (Normal, High-Res, ED)
*Validates decimation strategies: standard decimation, high-resolution boxcar averaging, and peak envelope detection.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: $1.00\text{ kHz}$ Sine wave ($1.0\text{ V}_{\text{pp}}$) with added random broadband noise (or connect a secondary high-frequency noise source via BNC summing). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $1000\text{ mVpp}$, Noise: `200 mV`.
  - **Oscilloscope Configuration**: Ch A `200 mV/div`, Timebase `1 ms/div`, Trigger `Auto`.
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
  - **External Generator (Preferred)**: Triangle wave (or asymmetric pulse), $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Triangle, $1000\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Timebase `200 µs/div`, Trigger Mode `Repeat` (Normal), Type `Simple`, Level `0 mV`.
- **Run Phase**:
  1. In the Trigger controls, set **Direction** to **`Rising`** ($\nearrow$).
  2. Observe the waveform crossing point at the horizontal trigger marker (center graticule line).
  3. Change **Direction** to **`Falling`** ($\searrow$).
  4. Observe the crossing point.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Rising**: The waveform at the trigger time reference point ($t = 0$) crosses the $0\text{ V}$ threshold line with a positive slope ($dV/dt > 0$, ascending from negative to positive).
    - **Falling**: The waveform at $t = 0$ crosses the $0\text{ V}$ threshold line with a negative slope ($dV/dt < 0$, descending from positive to negative).
    - The waveform locks instantly and remains rock-solid without horizontal jitter in both modes.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Precise slope-polarity alignment at the trigger marker with zero phase slip.

---

#### TC-FT-14: Trigger Threshold Level Adjustment & Tracking (Level Arrow Dragging)
*Validates interactive trigger threshold manipulation, raster handle tracking, and auto-trigger fallback.*

- **Preparation Phase**:
  - Input: $1\text{ kHz}$ Sine wave, $2.00\text{ V}_{\text{pp}}$ (peaks at $+1.0\text{ V}$ and $-1.0\text{ V}$), $0\text{ V}$ offset on Ch A.
  - Oscilloscope: Ch A `500 mV/div`, Timebase `200 µs/div`, Trigger Mode `Repeat`, Type `Simple`, Direction `Rising`.
- **Run Phase**:
  1. Locate the yellow trigger level arrow handle on the right edge of the `f(t)` raster.
  2. Left-click and drag the trigger arrow upward from $0\text{ V}$ to $+500\text{ mV}$ (+1 division).
  3. Observe the waveform phase shift.
  4. Drag the trigger arrow downward to $-500\text{ mV}$ (-1 division).
  5. Drag the trigger arrow completely above the signal crest ($> +1.2\text{ V}$, $> +2.4\text{ div}$).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - When dragged to $+500\text{ mV}$, the trigger point of the sine wave locks at exactly $+1\text{ division}$ above center line.
    - When dragged to $-500\text{ mV}$, the trigger point locks at exactly $-1\text{ division}$ below center line.
    - When dragged beyond $+1.0\text{ V}$ (exceeding signal amplitude), the trigger condition is never met:
      - In `Repeat` mode: acquisition halts, retaining the last valid frame while indicating `Waiting`.
      - In `Auto` mode: the scope auto-triggers after 1000 ms timeout, and the waveform free-runs/rolls horizontally.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Smooth, responsive level handle tracking; accurate voltage threshold alignment; correct auto-trigger timeout behavior when out of bounds.

---

#### TC-FT-15: Trigger Hysteresis & Noise Rejection (Scroll Wheel Band Adjustment)
*Validates dual-threshold hysteresis noise immunity and re-arm qualification.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: $1.00\text{ kHz}$ Sine wave ($1.0\text{ V}_{\text{pp}}$) with $100\text{ mV}_{\text{pp}}$ high-frequency noise injected. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $1000\text{ mVpp}$, Noise: `100 mV`.
  - **Oscilloscope Configuration**:
    - Ch A `200 mV/div`, Timebase `200 µs/div`
    - Trigger Type: `Advanced`, Mode: `Repeat`, Source: `Ch A`, Threshold: `0 mV`
- **Run Phase**:
  1. With standard (minimal) hysteresis, observe the trigger stability. Note any false trigger jitter caused by noise riding on the zero crossing.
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
  - **External Generator (Preferred)**: Fast pulse train, $100\text{ Hz}$, $10\text{ µs}$ pulse width, $2\text{ V}_{\text{pp}}$. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Square, $100\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Timebase `100 µs/div`, Trigger `Simple` `Rising` on Ch A.
- **Run Phase**:
  1. Note the default horizontal trigger point marker (typically centered at $50\%$ screen width).
  2. Click and drag the horizontal trigger marker across the time axis:
     - Drag to $10\%$ (far left edge) $\rightarrow$ 90% Post-trigger viewing.
     - Drag to $90\%$ (far right edge) $\rightarrow$ 90% Pre-trigger viewing.
  3. Observe the displayed waveform relative to the pulse edge.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At $10\%$ position: The trigger pulse edge is pinned at the left edge; the screen displays $900\text{ µs}$ of subsequent (post-trigger) waveform activity.
    - At $90\%$ position: The trigger pulse edge is pinned at the right edge; the screen displays $900\text{ µs}$ of prior (pre-trigger) waveform history captured before the trigger occurred.
    - Panning is smooth and continuous without buffer corruption or loss of synchronization.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Full pre-trigger and post-trigger buffer navigation across $> 80\%$ of the horizontal display area.

---

#### TC-FT-17: Trigger Sweep Modes (Auto vs. Repeat / Normal)
*Validates continuous auto-refresh vs. event-qualified repeat sweep enforcement.*

- **Preparation Phase**:
  - Input: $1\text{ kHz}$ Sine, $2.0\text{ V}_{\text{pp}}$ on Ch A. Trigger locked in `Auto` mode.
- **Run Phase**:
  1. Observe the cleanly triggered waveform in **`Auto`** mode.
  2. Physically disconnect the BNC cable from Channel A (or turn off generator output).
  3. Observe screen behavior for 5 seconds in `Auto` mode.
  4. Reconnect the BNC cable and verify trace locks again.
  5. Switch Trigger Mode from **`Auto`** to **`Repeat`** (Normal mode).
  6. Disconnect the BNC cable again.
  7. Observe screen behavior in `Repeat` mode.
  8. Reconnect the BNC cable.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Auto Mode Disconnected**: The scope detects missing trigger events after 1000 ms, automatically issues periodic forced triggers, and continuously refreshes a flat $0\text{ V}$ baseline.
    - **Repeat Mode Disconnected**: The scope does **not** auto-trigger. It holds the last acquired waveform frozen on screen, the trigger status shows `Waiting`, and no screen updates occur.
    - Upon reconnecting the cable in `Repeat` mode, the scope resumes real-time triggered sweeps instantaneously.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Auto mode provides continuous live scanning during signal loss; Repeat mode strictly enforces trigger condition qualification.

---

### Category 5: Interactive Measurement Cursors & Persistent Markers

---

#### TC-FT-18: Real-Time Dynamic Measurement Cursor (Right-Click T, V, F)
*Validates single-point dynamic crosshair tracking, real-time voltage interpolation, and time coordinate readout.*

- **Preparation Phase**:
  - Input: $1.00\text{ kHz}$ Sine wave ($T = 1.000\text{ ms}$), $2.00\text{ V}_{\text{pp}}$ ($+1.00\text{ V}$ peak, $-1.00\text{ V}$ trough), $0\text{ V}$ offset on Ch A.
  - Oscilloscope: Ch A `500 mV/div`, Timebase `200 µs/div`, Trigger `Simple` `Rising` at $0\text{ mV}$.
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
      T: <timestamp>
      ChA: <averaged voltage> (Cur: <instantaneous voltage>)
      ```
    - At the positive peak: `Cur` reads $+1000\text{ mV} \pm 30\text{ mV}$ ($+1.00\text{ V}$).
    - At the negative trough: `Cur` reads $-1000\text{ mV} \pm 30\text{ mV}$ ($-1.00\text{ V}$).
    - At the center crossing: `Cur` reads $0\text{ mV} \pm 20\text{ mV}$.
    - Releasing the right mouse button immediately hides the crosshair and measurement readout box.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Real-time cursor coordinates match physical waveform voltage within $\le \pm 3\%$; crosshair tracks cursor without lag.

---

#### TC-FT-19: Persistent Reference Marker & Differential (ΔT, ΔV, ΔF) Measurements
*Validates dual-cursor differential timing, voltage difference computation, and equivalent frequency calculation.*

- **Preparation Phase**:
  - Input: $1.00\text{ kHz}$ Sine wave ($T = 1.000\text{ ms}$), $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset on Ch A.
  - Oscilloscope: Ch A `500 mV/div`, Timebase `200 µs/div`, Trigger locked.
- **Run Phase**:
  1. Hover mouse over the first positive peak (Cycle 1).
  2. Press and hold **`Shift`**, then **Right-click**.
  3. Release Shift and mouse button. Observe the anchored marker.
  4. Move the mouse to the next consecutive positive peak (Cycle 2, exactly 1 period later).
  5. **Right-click and hold** on the second peak.
  6. Read the differential values displayed in the measurement overlay.
  7. Move the cursor to the subsequent negative trough and read $\Delta V$.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - `Shift + Right-Click` anchors a **yellow crosshair** permanently at Reference Point 1 ($T_1, V_1$).
    - When right-clicking at Point 2 ($T_2, V_2$), the measurement box expands to display differential readouts:
      ```text
      T: <T2>
      ΔT: 1.00 ms (1.00 kHz)
      ChA: +1.00 V (Cur: +1.00 V)
      ΔV: 0.00 V
      ```
    - Across 1 period ($1\text{ kHz}$): $\Delta T = 1.00\text{ ms} \pm 0.01\text{ ms}$, equivalent frequency reads `(1.00 kHz)`.
    - When Point 2 is at the negative trough ($-1.00\text{ V}$): $\Delta V = -2.00\text{ V} \pm 0.05\text{ V}$ ($2.0\text{ V}_{\text{pp}}$).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Measured $\Delta T$ and $\Delta F$ match signal generator calibration within $\le \pm 1\%$; $\Delta V$ matches within $\le \pm 2\%$.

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
    - Subsequent right-click measurements revert to standard single-cursor mode (displaying absolute $T$ and $V$, with no $\Delta T$ or $\Delta V$ fields).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Immediate removal of reference marker on keystroke; clean state reversion without lingering artifacts.

---

### Category 6: Time Zoom (Dual-Window Deep Record Navigation)

---

#### TC-FT-21: Time Zoom Overview Window Activation & Viewport Box Alignment
*Validates secondary high-speed overview window spawning, deep memory overview synchronization, and viewport indicator scaling.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: $10.00\text{ kHz}$ Square wave (or burst), $2.00\text{ V}_{\text{pp}}$. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Square, $10000\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: Ch A `500 mV/div`, Main Timebase `50 µs/div` (displays 5 cycles).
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
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Time Zoom window opens reliably; viewport box dynamically scales in exact proportion to the main timebase ratio.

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
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $1000\text{ mVpp}$, Phase Noise: `30°`.
  - **Oscilloscope Configuration**: Ch A `200 mV/div`, Timebase `200 µs/div`, Trigger `Simple` `Rising`.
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
  - Input: $1\text{ kHz}$ Sine wave displayed cleanly on Ch A with persistent measurement cursor active from **TC-FT-19**.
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
  - Input: $1\text{ kHz}$ Sine wave on Ch A.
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

The **`f(v)`** display mode plots the instantaneous voltage of one or more input channels ($Y$-axis) against a designated base channel ($X$-axis). This mode eliminates the time domain to visualize phase relationships, non-linear transfer characteristics, component I-V curves, and Lissajous patterns.

```
                      Ch Y (Amplitude V_y)
                               ▲
                               │     .---.
                               │   /       \   (e.g., 90° Phase Ellipse)
                               │  |         |
                     ──────────┼──┼─────────┼──► Ch X (Argument V_x)
                               │  |         |
                               │   \       /
                               │     '---'
                               │
```

---

### Category 8: f(v) Phase Relationships & Lissajous Figures

---

#### TC-FV-01: In-Phase Signals (0° Phase Shift) & Linear Transfer Function
*Validates in-phase dual-channel voltage mapping, slope calculation, and diagonal line rendering.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Dual-channel generator (or single output split with a BNC T-adapter to both Ch A and Ch B).
    - Signal: Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$ ($1.00\text{ V}$ peak), $0\text{ V}$ offset, $0^\circ$ relative phase shift.
    - Connect Output 1 to Ch A and Output 2 (or T-split) to Ch B.
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $0^\circ$.
    - **Gen** tab $\rightarrow$ Ch B: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $0^\circ$.
  - **Oscilloscope Configuration**:
    - Select the **`f(v)`** tab on the main display.
    - In the right-hand `f(v)` panel:
      - Channel A: `Enabled` checked, `X-Axis` radio checked, Range: `500 mV/div`.
      - Channel B: `Enabled` checked, `X-Axis` unchecked ($Y$-axis), Range: `500 mV/div`.
- **Run Phase**:
  1. Switch to the `f(v)` tab.
  2. Observe the shape, angle, and thickness of the rendered trace.
  3. Ensure continuous live acquisition is running.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The display collapses into a single, sharp **straight diagonal line** passing through the origin $(0, 0)$.
    - The line extends from the bottom-left quadrant ($-1.0\text{ V}_x, -1.0\text{ V}_y$) to the top-right quadrant ($+1.0\text{ V}_x, +1.0\text{ V}_y$) at an exact $+45^\circ$ angle ($y = x$).
    - The diagonal line spans exactly $4.0\text{ divisions}$ horizontally ($2\text{ V} / 0.5\text{ V/div}$) and $4.0\text{ divisions}$ vertically ($2\text{ V} / 0.5\text{ V/div}$).
    - The trace displays zero opening or loop area (indicating $0^\circ$ phase error).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Straight line at $45^\circ \pm 1^\circ$; zero enclosed ellipse area.

---

#### TC-FV-02: Quadrature Phase (90° Phase Shift) & Circular/Elliptical Lissajous
*Validates orthogonal 90° phase response, aspect ratio scaling, and circle symmetry.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Dual-channel generator with phase coupling.
    - Ch A (X): Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, Phase $0^\circ$.
    - Ch B (Y): Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, Phase $+90.0^\circ$.
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $0^\circ$.
    - **Gen** tab $\rightarrow$ Ch B: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $90^\circ$.
  - **Oscilloscope Configuration**:
    - Mode: `f(v)` tab
    - Ch A: Enabled, `X-Axis` checked, `500 mV/div`
    - Ch B: Enabled, `500 mV/div`
- **Run Phase**:
  1. Observe the Lissajous pattern rendered in the `f(v)` central raster.
  2. Verify vertical and horizontal dimensions across the grid.
  3. Change Ch B amplitude to $1.00\text{ V}_{\text{pp}}$ (or change Ch B scale to `1 V/div`).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At equal amplitudes ($2.0\text{ V}_{\text{pp}}$ each) and equal scales ($500\text{ mV/div}$), the trace forms a **perfect circle** centered at $(0, 0)$.
    - The circle has a diameter of exactly **$4.0\text{ divisions}$** along both the horizontal ($X$) and vertical ($Y$) axes.
    - When Ch B amplitude is halved to $1.0\text{ V}_{\text{pp}}$ (or Ch B scale changed to $1\text{ V/div}$), the circle smoothly deforms into a vertically compressed **symmetric ellipse** with major axis $= 4.0\text{ div}$ (horizontal) and minor axis $= 2.0\text{ div}$ (vertical), with axes parallel to the graticule grid lines.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Perfect circle at $90^\circ$ with aspect ratio $1.00 \pm 0.03$; axes strictly orthogonal to the grid.

---

#### TC-FV-03: Anti-Phase (180° Phase Shift) & Inverted Diagonal Line
*Validates 180° inverted phase response and negative slope diagonal mapping.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A (X): Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, Phase $0^\circ$.
    - Ch B (Y): Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, Phase $180.0^\circ$.
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $0^\circ$.
    - **Gen** tab $\rightarrow$ Ch B: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $180^\circ$.
  - **Oscilloscope Configuration**: `f(v)` tab, Ch A (X) `500 mV/div`, Ch B (Y) `500 mV/div`.
- **Run Phase**:
  1. Observe the orientation of the line in the `f(v)` display.
  2. Verify line linearity and absence of phase loop opening.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - The trace displays as a sharp **straight diagonal line** with a negative slope ($y = -x$, $135^\circ$ or $-45^\circ$).
    - It extends from the top-left quadrant ($-1.0\text{ V}_x, +1.0\text{ V}_y$) to the bottom-right quadrant ($+1.0\text{ V}_x, -1.0\text{ V}_y$).
    - Zero loop area; line thickness remains razor-sharp.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Straight line at $135^\circ \pm 1^\circ$ passing through origin $(0, 0)$.

---

#### TC-FV-04: Frequency Ratio 1:2 (Figure-Eight / Parabolic Lissajous)
*Validates non-equal frequency harmonic plotting, multi-lobe Lissajous synthesis, and phase tracking.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A (X): Sine wave, $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, Phase $0^\circ$.
    - Ch B (Y): Sine wave, $2.00\text{ kHz}$ ($2\times$ frequency), $2.00\text{ V}_{\text{pp}}$, Phase $90^\circ$.
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $1000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $0^\circ$.
    - **Gen** tab $\rightarrow$ Ch B: `Sine`, $2000\text{ Hz}$, $2000\text{ mVpp}$, Phase: $90^\circ$.
  - **Oscilloscope Configuration**: `f(v)` tab, Ch A (X) `500 mV/div`, Ch B (Y) `500 mV/div`.
- **Run Phase**:
  1. Observe the complex Lissajous curve on screen.
  2. In the generator, adjust Ch B phase from $90^\circ$ to $0^\circ$, then to $45^\circ$.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At $1:2$ frequency ratio and $90^\circ$ phase, the display renders a classic **parabolic curve / open bowl**.
    - At $0^\circ$ phase, the curve crosses itself at $(0, 0)$ to form a symmetric **figure-eight ($\infty$)** pattern with two distinct lobes along the vertical axis.
    - The curve is smoothly traced without gaps, broken vertices, or phase tearing.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Stable 1:2 Lissajous curve; correct topological transition between parabola and figure-eight with phase rotation.

---

### Category 9: f(v) Channel Configuration & Interactive Controls

---

#### TC-FV-05: X-Axis Channel Selection Reassignment
*Validates dynamic X-axis argument assignment, mutual exclusion of X-axis radio checks, and axis swapping.*

- **Preparation Phase**:
  - Input: Ch A = $1\text{ kHz}$ Sine ($1.0\text{ V}_{\text{pp}}$), Ch B = $1\text{ kHz}$ Sine ($2.0\text{ V}_{\text{pp}}$), $90^\circ$ phase shift.
  - Oscilloscope: `f(v)` tab, Ch A currently set as `X-Axis`. Both channels on `500 mV/div`.
- **Run Phase**:
  1. Observe the horizontal ellipse (Ch A is horizontal with $2\text{ div}$ width; Ch B is vertical with $4\text{ div}$ height).
  2. In the `f(v)` panel, click the **`X-Axis`** checkbox on **Channel B**.
  3. Observe the `X-Axis` checkbox on Channel A and the rendered raster.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Checking `X-Axis` on Channel B automatically unchecks `X-Axis` on Channel A (strict single-selection radio behavior).
    - The display instantly inverts axes: Channel B becomes the horizontal argument ($X$), and Channel A becomes the vertical output ($Y$).
    - The ellipse orientation swaps immediately from vertical to horizontal (major axis becomes horizontal with $4\text{ div}$ width, minor axis becomes vertical with $2\text{ div}$ height).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Instantaneous axis swap without UI lockup or stale raster artifacts.

---

#### TC-FV-06: Independent Channel Voltage Scaling (V/div)
*Validates independent vertical and horizontal coordinate transformation in X-Y space.*

- **Preparation Phase**:
  - Input: $1\text{ kHz}$ Sine on Ch A ($2.0\text{ V}_{\text{pp}}$) and Ch B ($2.0\text{ V}_{\text{pp}}$), $90^\circ$ phase shift (Circular Lissajous).
  - Scope: `f(v)` tab, Ch A (X) `500 mV/div`, Ch B (Y) `500 mV/div` (displays $4\times 4\text{ div}$ circle).
- **Run Phase**:
  1. Change Ch A range dropdown from `500 mV/div` to `1 V/div`.
  2. Observe the horizontal dimension of the circle.
  3. Change Ch B range dropdown from `500 mV/div` to `200 mV/div`.
  4. Observe the vertical dimension of the circle.
  5. Restore both channels to `500 mV/div`.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Changing Ch A to `1 V/div` compresses the pattern **strictly along the horizontal axis** from $4\text{ div}$ to $2\text{ div}$ ($2\text{ V} / 1\text{ V/div}$), leaving vertical height unaffected.
    - Changing Ch B to `200 mV/div` expands the pattern **strictly along the vertical axis** from $4\text{ div}$ to $10\text{ div}$ ($2\text{ V} / 0.2\text{ V/div}$), reaching the top and bottom rails.
    - Each channel scales independently with zero orthogonal crosstalk.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Axis dimensions scale strictly inversely proportional to selected $V/\text{div}$ within $\le \pm 2\%$.

---

#### TC-FV-07: Vertical/Horizontal Position Offset & Right-Click Reset
*Validates X and Y coordinate translation dragging and right-click center restoration.*

- **Preparation Phase**:
  - Centered Lissajous circle from **TC-FV-02** displayed on `f(v)` raster.
- **Run Phase**:
  1. Click and drag the Channel B label on the left margin vertically upward by $1.5\text{ divisions}$.
  2. Observe the vertical shift of the Lissajous pattern.
  3. Click and drag the Channel A label horizontally (or scroll wheel) to shift the pattern to the right by $1.5\text{ divisions}$.
  4. **Right-click** directly on the Channel B label.
  5. **Right-click** directly on the Channel A label.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Dragging Ch B shifts the entire Lissajous figure vertically upward.
    - Dragging Ch A shifts the entire figure horizontally to the right.
    - Right-clicking Ch B label resets vertical offset back to $0.0\text{ V}$.
    - Right-clicking Ch A label resets horizontal offset back to $0.0\text{ V}$.
    - The figure centers symmetrically at $(0, 0)$.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous 2D position translation; instant zero-offset reset upon right-click.

---

#### TC-FV-08: Interactive Measurement Cursor & Differential Inspection (Vx, Vy)
*Validates 2D crosshair coordinate tracking, instantaneous X and Y voltage readouts, and delta calculations.*

- **Preparation Phase**:
  - Input: $1\text{ kHz}$ Sine, $2.00\text{ V}_{\text{pp}}$ on Ch A (X) and Ch B (Y), $0^\circ$ phase shift ($45^\circ$ diagonal line from $-1\text{V}, -1\text{V}$ to $+1\text{V}, +1\text{V}$).
  - Both channels on `500 mV/div`, centered at $(0, 0)$.
- **Run Phase**:
  1. Position mouse over the top-right end of the diagonal line.
  2. **Right-click and hold** the mouse button.
  3. Read the coordinate box overlay.
  4. While holding **`Shift`**, **Right-click** at the origin $(0\text{V}, 0\text{V})$ to anchor reference point.
  5. Move mouse to the positive tip ($+1\text{V}, +1\text{V}$) and right-click.
  6. Read differential values $\Delta V_x$ and $\Delta V_y$.
  7. Press **`Delete`** key to clear reference marker.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Single right-click displays gray crosshairs and reads:
      ```text
      ChA (X): +1.00 V (Cur: +1.00 V)
      ChB (Y): +1.00 V (Cur: +1.00 V)
      ```
    - Differential measurement anchored at $(0, 0)$ and probed at $(+1\text{V}, +1\text{V})$ reads:
      ```text
      ΔChA: +1.00 V
      ΔChB: +1.00 V
      ```
    - Tolerances: $\pm 30\text{ mV}$ on both axes.
    - Pressing `Delete` clears the yellow reference crosshair immediately.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: 2D cursor accurately maps physical coordinates on both channels simultaneously within $\le \pm 3\%$.

---

## 6. Part III: Spectrum Analyzer Mode FFT (Frequency Domain)

The **`FFT`** (Fast Fourier Transform / Discrete Fourier Transform) engine transforms raw time-domain digitized buffers into spectral magnitude distributions. This mode is utilized to measure spectral purity, harmonic distortion, intermodulation, carrier leakage, and spurious emissions.

```
       Magnitude (dBV / dBFS)
          ▲
      0 dB┤         │ (Fundamental Peak)
          │         │
    -20 dB┤         │             │ (3rd Harmonic)
          │         │             │             │ (5th Harmonic)
    -40 dB┤         │             │             │
    -60 dB┤___.._...│....._.._....│...._.._.....│..... (Noise Floor)
          └─────────┴─────────────┴─────────────┴──────► Frequency (Hz)
```

---

### Category 10: Spectral Purity & Harmonic Analysis

---

#### TC-FFT-01: Fundamental Spectral Peak Identification & Frequency Accuracy
*Validates Fourier bin calculation, peak frequency interpolation, and dynamic range noise floor.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Pure Sine wave, $10.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$ ($0.707\text{ V}_{\text{rms}} \approx -3.01\text{ dBV}$), $0\text{ V}$ offset, low THD (< 0.05%). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $10000\text{ Hz}$, $2000\text{ mVpp}$, Noise: `0 mV`.
  - **Oscilloscope Configuration**:
    - Select **`FFT`** tab on the main display.
    - Channel A: Enabled, Range `500 mV/div`, Coupling `DC`, Probe `1X`.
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
    - Exactly one prominent spectral peak appears on the raster, located precisely at **$10.0\text{ kHz}$** ($\pm 0.5\%$).
    - The peak magnitude reads approximately **$-3.0\text{ dBV}$** ($\pm 0.5\text{ dBV}$), matching $0.707\text{ V}_{\text{rms}}$ into high impedance.
    - The baseline noise floor across out-of-band frequencies sits below **$-65\text{ dBV}$** (providing $> 60\text{ dB}$ of clear spurious-free dynamic range, SFDR).
    - No spurious spectral lines appear outside the fundamental.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Peak detected at $10.0\text{ kHz} \pm 50\text{ Hz}$; amplitude $-3.0\text{ dBV} \pm 0.5\text{ dBV}$; SFDR $> 60\text{ dB}$.

---

#### TC-FFT-02: Harmonic Distortion & Square Wave Odd Harmonics
*Validates Fourier series harmonic series decomposition ($1f, 3f, 5f, 7f$) and relative decibel attenuation.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Symmetrical Square wave ($50.0\%$ duty cycle), $1.00\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset, fast rise time ($< 20\text{ ns}$). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Square, $1000\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**:
    - `FFT` tab, Ch A `500 mV/div`.
    - Windowing: `FlatTop` or `Hann`.
    - Display Unit: `dBV`.
    - Frequency Axis: Linear, Span encompassing up to $10\text{ kHz}$.
- **Run Phase**:
  1. Observe the harmonic spectrum displayed on the `FFT` raster.
  2. Identify the fundamental frequency peak and subsequent harmonic spikes.
  3. Note the frequencies and relative magnitudes of the 2nd, 3rd, 4th, and 5th harmonics.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Fundamental ($f_1 = 1\text{ kHz}$)**: Dominant primary peak at $1.0\text{ kHz}$ ($0\text{ dB}$ relative reference).
    - **3rd Harmonic ($f_3 = 3\text{ kHz}$)**: Distinct peak at $3.0\text{ kHz}$, attenuated by approximately **$-9.54\text{ dB}$** ($20 \log_{10}(1/3)$) relative to the fundamental.
    - **5th Harmonic ($f_5 = 5\text{ kHz}$)**: Peak at $5.0\text{ kHz}$, attenuated by approximately **$-13.98\text{ dB}$** ($20 \log_{10}(1/5)$) relative to fundamental.
    - **7th Harmonic ($f_7 = 7\text{ kHz}$)**: Peak at $7.0\text{ kHz}$, attenuated by approximately **$-16.90\text{ dB}$** ($20 \log_{10}(1/7)$).
    - **Even Harmonics ($2\text{ kHz}, 4\text{ kHz}, 6\text{ kHz}$)**: Deeply suppressed ($> 35\text{ dB}$ down from fundamental), verifying $50\%$ square wave symmetry.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Odd harmonics appear at $3f, 5f, 7f$ with amplitudes matching theoretical values within $\pm 1.5\text{ dB}$; even harmonics suppressed by $> 30\text{ dB}$.

---

#### TC-FFT-03: FFT Windowing Function Comparison & Sidelobe Leakage
*Validates spectral leakage suppression, main-lobe broadening, and window selection behavior.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Sine wave at an asynchronous non-integer bin frequency: $10.333\text{ kHz}$, $2.00\text{ V}_{\text{pp}}$, $0\text{ V}$ offset. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $10333\text{ Hz}$, $2000\text{ mVpp}$.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A `500 mV/div`, Unit `dBV`.
- **Run Phase**:
  1. Open the **Window** selector dropdown in the `FFT` panel.
  2. Select **`Rectangular`** and observe the spectral skirts around the peak.
  3. Select **`Hamming`**, then **`Hann`**.
  4. Select **`Blackman-Harris`**.
  5. Select **`FlatTop`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    | Window Type | Main Lobe Width | Sidelobe Leakage / Skirt Behavior | Primary Application |
    |---|---|---|---|
    | `Rectangular` | Very narrow | Severe spectral leakage; wide skirts spreading into noise floor | Transients, bursts completely contained in buffer |
    | `Hann` / `Hamming` | Moderate | High suppression; skirts drop rapidly $> 30\text{ dB}$ | General-purpose continuous tones, speech |
    | `Blackman-Harris` | Slightly wider | Exceptional sidelobe suppression ($> 70\text{ dB}$ rejection); noise floor drops to baseline immediately | Harmonic distortion, searching for weak adjacent tones |
    | `FlatTop` | Broad / flattened top | Moderate leakage; exact amplitude accuracy ($\pm 0.1\text{ dB}$) regardless of bin alignment | Calibration, precision voltage/amplitude measurement |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Visible spectral leakage suppression matching theoretical window properties; FlatTop yields maximum amplitude accuracy.

---

### Category 11: FFT Display Units, Cursors & Scale Modes

---

#### TC-FFT-04: Display Units & Amplitude Scaling (dBFS, Voltage, dBV, dBm)
*Validates logarithmic decibel conversions, reference impedance scaling, and linear voltage mode.*

- **Preparation Phase**:
  - **External Generator (Preferred)**: Calibrated Sine wave, $1.00\text{ kHz}$, $2.828\text{ V}_{\text{pp}}$ ($1.000\text{ V}_{\text{rms}}$). Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sine, $1000\text{ Hz}$, $2828\text{ mVpp}$.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A Range `1 V/div` (Full Scale $\approx 8\text{ V}_{\text{pp}}$), Window: `FlatTop`.
- **Run Phase**:
  1. In the `FFT` panel, locate the **Display Unit** dropdown.
  2. Sequentially select each unit:
     - `Voltage` (Linear RMS)
     - `dBV` ($0\text{ dBV} = 1.0\text{ V}_{\text{rms}}$)
     - `dBu` ($0\text{ dBu} = 0.7746\text{ V}_{\text{rms}}$)
     - `dBm` ($0\text{ dBm} = 1\text{ mW}$ into $50\,\Omega \rightarrow 0.2236\text{ V}_{\text{rms}}$)
     - `dBFS` (Decibels relative to ADC Full Scale)
  3. Observe the peak value and vertical axis unit markings at each setting.
- **Evaluation Phase**:
  - **Expected Outcome**:
    | Display Unit Mode | Expected Peak Reading for $1.00\text{ V}_{\text{rms}}$ Input | Reference Standard |
    |---|---|---|
    | **`Voltage`** | $1.00\text{ V}$ ($\pm 0.05\text{ V}$) | Linear Volts RMS |
    | **`dBV`** | **$0.0\text{ dBV}$** ($\pm 0.3\text{ dB}$) | $20 \log_{10}(1.0\text{ V} / 1.0\text{ V})$ |
    | **`dBu`** | **$+2.2\text{ dBu}$** ($\pm 0.3\text{ dB}$) | $20 \log_{10}(1.0\text{ V} / 0.7746\text{ V})$ |
    | **`dBm`** | **$+13.0\text{ dBm}$** ($\pm 0.3\text{ dB}$) | $10 \log_{10}((1.0^2 / 50) / 0.001\text{ W})$ |
    | **`dBFS`** | Approximately **$-9.0\text{ dBFS}$** ($\pm 1.0\text{ dB}$) | Relative to scope ADC clipping rail |
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Readout values match mathematical conversions within $\le \pm 0.5\text{ dB}$.

---

#### TC-FFT-05: Logarithmic vs. Linear Frequency Horizontal Axis Scaling
*Validates horizontal decade compression, decade tick alignment, and linear span expansion.*

- **Preparation Phase**:
  - Input: Multi-tone or square wave with harmonics spanning from $100\text{ Hz}$ to $50\text{ kHz}$.
  - Oscilloscope: `FFT` tab, Ch A `500 mV/div`, Unit `dBV`.
- **Run Phase**:
  1. Locate the **Log/Lin** frequency scale toggle in the `FFT` panel.
  2. Toggle to **`Linear`** mode.
  3. Observe horizontal grid markings: grid lines are equally spaced in frequency (e.g., $10\text{ kHz}, 20\text{ kHz}, 30\text{ kHz}...$).
  4. Toggle to **`Logarithmic`** mode.
  5. Observe the distribution of decades ($100\text{ Hz}, 1\text{ kHz}, 10\text{ kHz}, 100\text{ kHz}$).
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
  - **External Generator (Preferred)**: Frequency sweep, $1\text{ kHz}$ to $20\text{ kHz}$, Sweep time $2.0\text{ s}$, Sine wave, $1.0\text{ V}_{\text{pp}}$. Connect to Ch A.
  - **Internal Generator (Fallback)**: **Gen** tab $\rightarrow$ Sweep mode: `Up`, Low: `1000 Hz`, High: `20000 Hz`, Step: `500 Hz`, $\Delta t$: `0.05 s`.
  - **Oscilloscope Configuration**: `FFT` tab, Ch A `500 mV/div`, Unit `dBV`.
- **Run Phase**:
  1. Observe the sweeping peak in normal mode (a single spike moves horizontally across the raster, clearing each frame).
  2. In the `FFT` panel, check the **`Pers`** checkbox for Channel A.
  3. Allow the generator to complete 5 complete sweep cycles (10 seconds).
  4. Observe the cumulative trace envelope.
  5. Uncheck **`Pers`**.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - With **`Pers`** enabled, historical spectral peaks remain illuminated on screen, building up a solid flat-top spectral envelope across the entire swept band ($1\text{ kHz} - 20\text{ kHz}$).
    - Any intermittent frequency glitches or dropouts are permanently captured in the cumulative persistence buffer.
    - Unchecking `Pers` instantly purges the persistent layer, reverting to single-sweep instantaneous trace updates.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Continuous peak envelope retention across full sweep span; instant buffer clearance on toggle off.

---

#### TC-FFT-07: Interactive Spectral Cursor & Peak Frequency / Amplitude Readout
*Validates single-cursor spectral tracking, interpolated peak extraction, and dB readout.*

- **Preparation Phase**:
  - Input: $5.00\text{ kHz}$ Sine wave, $2.00\text{ V}_{\text{pp}}$ ($-3.0\text{ dBV}$), $0\text{ V}$ offset on Ch A.
  - Oscilloscope: `FFT` tab, Ch A `500 mV/div`, Unit `dBV`, Window: `FlatTop`.
- **Run Phase**:
  1. Move mouse cursor over the peak at $5.00\text{ kHz}$.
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
    - Frequency reads $5.00\text{ kHz} \pm 20\text{ Hz}$.
    - Magnitude reads $-3.0\text{ dBV} \pm 0.3\text{ dBV}$.
    - Dragging into the noise floor reflects actual floor level (e.g. $-72\text{ dBV}$).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cursor frequency matches input within $\le \pm 0.5\%$; amplitude matches within $\le \pm 0.5\text{ dB}$.

---

#### TC-FFT-08: Differential Spectral Cursors (ΔF, ΔdB)
*Validates dual-cursor delta frequency, relative harmonic attenuation, and intermodulation spacing.*

- **Preparation Phase**:
  - Input: $1.00\text{ kHz}$ Square wave ($2.0\text{ V}_{\text{pp}}$) on Ch A (Fundamental at $1\text{ kHz}$, 3rd harmonic at $3\text{ kHz}$).
  - Scope: `FFT` tab, Unit `dBV`, Window: `FlatTop`.
- **Run Phase**:
  1. Position mouse on the apex of the fundamental peak ($1.00\text{ kHz}$).
  2. Press **`Shift + Right-Click`** to anchor reference marker.
  3. Release Shift and mouse button. Observe anchored yellow crosshair.
  4. Move mouse to the apex of the 3rd harmonic peak ($3.00\text{ kHz}$) and **Right-click and hold**.
  5. Read differential values $\Delta F$ and $\Delta\text{dB}$.
  6. Press **`Delete`** key to clear reference point.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Reference point anchors permanently at $(1.00\text{ kHz}, -1.0\text{ dBV})$.
    - Probing the 3rd harmonic at $3.00\text{ kHz}$ displays:
      ```text
      F: 3.00 kHz
      ΔF: +2.00 kHz
      ChA: -10.5 dBV (Cur: -10.5 dBV)
      ΔChA: -9.5 dBV
      ```
    - Measured $\Delta F$ reads $+2.00\text{ kHz} \pm 10\text{ Hz}$.
    - Relative harmonic attenuation $\Delta\text{dB}$ reads $-9.5\text{ dB} \pm 0.5\text{ dB}$.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Precise differential frequency and harmonic suppression calculation; instant marker removal on Delete.

---

#### TC-FFT-09: Dual-Channel Spectrum Inspection (Ch A vs. Ch B)
*Validates multi-channel concurrent FFT transforms, independent spectrum rendering, and color alignment.*

- **Preparation Phase**:
  - **External Generator (Preferred)**:
    - Ch A: $2.00\text{ kHz}$ Sine, $1.00\text{ V}_{\text{pp}}$.
    - Ch B: $7.00\text{ kHz}$ Sine, $1.00\text{ V}_{\text{pp}}$.
  - **Internal Generator (Fallback)**:
    - **Gen** tab $\rightarrow$ Ch A: `Sine`, $2000\text{ Hz}$, $1000\text{ mVpp}$.
    - **Gen** tab $\rightarrow$ Ch B: `Sine`, $7000\text{ Hz}$, $1000\text{ mVpp}$.
  - **Oscilloscope Configuration**: `FFT` tab, both Ch A and Ch B enabled, `500 mV/div`, Unit `dBV`.
- **Run Phase**:
  1. Verify both Channel A (Blue) and Channel B (Red) checkboxes are enabled in the FFT panel.
  2. Observe the raster display.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Both spectral curves are computed and rendered concurrently in their respective channel colors.
    - Channel A displays a sharp peak at $2.0\text{ kHz}$.
    - Channel B displays a sharp peak at $7.0\text{ kHz}$.
    - Neither channel introduces false intermodulation spurs or crosstalk into the other channel's FFT spectrum.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Independent, concurrent dual-channel FFT execution without inter-channel artifacts.

---

#### TC-FFT-10: Input Range Sensitivity & Noise Floor Dynamic Range
*Validates ADC front-end gain influence on spectral noise floor and quantization noise.*

- **Preparation Phase**:
  - Low-amplitude signal: $10.0\text{ kHz}$ Sine, $50\text{ mV}_{\text{pp}}$ ($17.7\text{ mV}_{\text{rms}} \approx -35\text{ dBV}$). Connect to Ch A.
  - Scope: `FFT` tab, Unit `dBV`, Window: `Hann`.
- **Run Phase**:
  1. Set Ch A range dropdown to **`2 V/div`** (High full-scale range).
  2. Observe the noise floor level and the low-amplitude peak visibility.
  3. Step the Ch A range dropdown down through:
     - `1 V/div`
     - `500 mV/div`
     - `100 mV/div`
     - `50 mV/div` (Optimal full-scale sensitivity).
  4. Observe how the noise floor responds at each step.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - At `2 V/div`, the noise floor is relatively high (approx. $-55\text{ dBV}$) due to ADC quantization noise across the large input range. The $50\text{ mV}_{\text{pp}}$ peak barely emerges above the floor.
    - As the input range is stepped down to `50 mV/div`, the internal pre-amplifier gain increases.
    - The noise floor drops dramatically (down to $-80\text{ dBV}$ or lower), while the signal peak remains rock-solid at $-35\text{ dBV}$.
    - Signal-to-Noise Ratio (SNR) improves by $> 25\text{ dB}$.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Noise floor drops systematically with each downward range selection; peak amplitude remains calibrated at $-35\text{ dBV} \pm 0.5\text{ dBV}$.

---

## 7. Part IV: Frequency Response Analysis Mode f(f) (Bode Plots)

The **`f(f)`** mode executes automated, synchronized stepped frequency sweeps across a Device Under Test (DUT). By measuring the ratio of the output response ($V_{\text{out}}$) relative to the reference stimulus ($V_{\text{in}}$) at discrete frequency steps, `fynescope` constructs comprehensive **Bode Plots** displaying transfer gain/attenuation (in dB) and phase shift (in degrees) across logarithmic frequency spans.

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
    - Generator Amplitude: $2.00\text{ V}_{\text{pp}}$, Offset: $0\text{ V}$.
  - **Internal Generator (Fallback)**:
    - Connect PicoScope front-panel **Gen** output via BNC cable and T-splitter to both **Ch A** and **Ch B**.
    - In demo mode (`-demo` / `-sim`), internal loopback is routed automatically in software.
  - **Oscilloscope Configuration**:
    - Select **`f(f)`** tab on the main display.
    - Channel A: `Enabled` checked, `Ref` radio checked, Range: `500 mV/div`.
    - Channel B: `Enabled` checked, `Phase` checked, `Ref` unchecked, Range: `500 mV/div`.
    - Sweep Parameters:
      - `Start`: `100 Hz`
      - `Stop`: `100000 Hz` (100 kHz)
      - `Pts/dec`: `20`
- **Run Phase**:
  1. Click the **Play/Run** button to initiate the automated Bode sweep.
  2. Observe the current frequency readout (`Freq`) stepping across decades.
  3. Allow the sweep to progress from $100\text{ Hz}$ to $100\text{ kHz}$.
  4. Inspect the resulting magnitude curve (solid trace) and phase curve (dashed trace).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Magnitude Response ($|H(f)|$)**: Perfectly flat line across all four decades ($100\text{ Hz}$ to $100\text{ kHz}$) sitting at **$0.0\text{ dB}$** ($\pm 0.2\text{ dB}$).
    - **Phase Response ($\Phi(f)$)**: Flat line sitting at **$0.0^\circ$** ($\pm 1.5^\circ$), verifying zero phase difference between channels.
    - Zero unexpected peaks, notches, or measurement dropouts.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Magnitude $0.0\text{ dB} \pm 0.2\text{ dB}$; phase $0^\circ \pm 2^\circ$ across entire sweep span.

---

#### TC-FF-02: 1st-Order Low-Pass Filter Cutoff & Roll-off Verification
*Validates -3 dB cutoff frequency detection, -20 dB/decade roll-off slope, and -45° phase lag.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - Build a passive 1st-order RC Low-Pass Filter: $R = 1.0\text{ k}\Omega$ ($\pm 1\%$), $C = 159\text{ nF}$ (or $150\text{ nF} + 10\text{ nF}$) $\rightarrow$ Theoretical Cutoff $f_c = \frac{1}{2\pi RC} \approx 1000\text{ Hz}$ ($1.00\text{ kHz}$).
    - Connect Generator Output to Filter Input and Scope **Channel A** (Reference).
    - Connect Filter Output across capacitor to Scope **Channel B** (Response).
  - **Software / Demo Setup (Fallback)**:
    - In demo mode, enable the built-in simulated RLC Lowpass filter or digital filter on Channel B with cutoff set to $1000\text{ Hz}$.
  - **Oscilloscope Configuration**:
    - `f(f)` tab.
    - Ch A: Enabled, `Ref` checked.
    - Ch B: Enabled, `Phase` checked.
    - Sweep Range: `Start`: `10 Hz`, `Stop`: `100000 Hz` ($100\text{ kHz}$), `Pts/dec`: `30`.
- **Run Phase**:
  1. Click the **Play/Run** button to start the sweep.
  2. Observe the real-time drawing of the Bode magnitude and phase curves.
  3. After sweep completes, inspect the low-frequency passband, the cutoff transition, and the high-frequency stopband.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Passband ($10\text{ Hz} - 100\text{ Hz}$)**: Magnitude is flat at **$0.0\text{ dB}$** ($\pm 0.3\text{ dB}$); phase is approximately **$0^\circ$** ($\pm 3^\circ$).
    - **Cutoff Point ($f_c = 1.00\text{ kHz}$)**: Magnitude drops to **$-3.0\text{ dB}$** ($\pm 0.5\text{ dB}$); phase crosses **$-45.0^\circ$** ($\pm 3.0^\circ$).
    - **Stopband ($10\text{ kHz} - 100\text{ kHz}$)**: Magnitude rolls off with a constant slope of **$-20.0\text{ dB/decade}$** (at $10\text{ kHz}$, magnitude is $-20\text{ dB} \pm 1\text{ dB}$; at $100\text{ kHz}$, magnitude is $-40\text{ dB} \pm 1.5\text{ dB}$).
    - **High-Frequency Phase Limit**: Phase asymptotically approaches **$-90.0^\circ$** lag.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cutoff magnitude $-3.0\text{ dB} \pm 0.5\text{ dB}$ at $1\text{ kHz}$; cutoff phase $-45^\circ \pm 3^\circ$; roll-off slope $-20\text{ dB/decade} \pm 1\text{ dB}$.

---

#### TC-FF-03: High-Pass Filter Characterization
*Validates high-pass passband transmission, +45° phase lead at cutoff, and +20 dB/decade rejection.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - 1st-order RC High-Pass Filter: $C = 159\text{ nF}$ series, $R = 1.0\text{ k}\Omega$ shunt to ground $\rightarrow f_c \approx 1000\text{ Hz}$.
    - Ch A = Filter Input (Ref), Ch B = Filter Output (across resistor).
  - **Software / Demo Setup (Fallback)**:
    - Demo mode: configure high-pass filter ($f_c = 1000\text{ Hz}$) on Channel B.
  - **Oscilloscope Configuration**:
    - `f(f)` tab, Ch A `Ref`, Ch B `Phase`.
    - Sweep: `Start`: `10 Hz`, `Stop`: `100000 Hz` ($100\text{ kHz}$), `Pts/dec`: `30`.
- **Run Phase**:
  1. Click **Play/Run** to execute the sweep.
  2. Observe magnitude and phase curves across all 4 decades.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - **Stopband ($10\text{ Hz} - 100\text{ Hz}$)**: Magnitude displays a rising slope of **$+20.0\text{ dB/decade}$** (at $100\text{ Hz}$, magnitude is approx. $-20\text{ dB}$; at $10\text{ Hz}$, approx. $-40\text{ dB}$).
    - **Cutoff ($f_c = 1.00\text{ kHz}$)**: Magnitude reads **$-3.0\text{ dB}$** ($\pm 0.5\text{ dB}$); phase displays **$+45.0^\circ$ lead** ($\pm 3.0^\circ$).
    - **Passband ($10\text{ kHz} - 100\text{ kHz}$)**: Magnitude reaches unity gain **$0.0\text{ dB}$** ($\pm 0.3\text{ dB}$); phase settles to **$0.0^\circ$**.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: High-pass $-3\text{ dB}$ point at $1\text{ kHz} \pm 50\text{ Hz}$ with $+45^\circ$ phase lead; $+20\text{ dB/decade}$ stopband slope.

---

#### TC-FF-04: 2nd-Order Band-Pass Filter (Center Frequency, Q, Phase Inversion)
*Validates resonant peak transmission, 3 dB bandwidth calculation, and 180° total phase swing.*

- **Preparation Phase**:
  - **Hardware Setup (Preferred)**:
    - 2nd-order series RLC Band-Pass Filter ($f_0 \approx 10.0\text{ kHz}$, $Q \approx 5$).
    - Generator to Ch A (Ref) and RLC Input. Ch B to Resistor output.
  - **Software / Demo Setup (Fallback)**:
    - In demo mode, enable the built-in RLC Band-Pass filter with $f_0 = 10\text{ kHz}$, $Q = 5$.
  - **Oscilloscope Configuration**:
    - `f(f)` tab, Ch A `Ref`, Ch B `Phase`.
    - Sweep: `Start`: `1000 Hz`, `Stop`: `100000 Hz` ($100\text{ kHz}$), `Pts/dec`: `50` (high density).
- **Run Phase**:
  1. Start the Bode sweep.
  2. Observe the resonance peak and rapid phase transition around $10\text{ kHz}$.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Magnitude response peaks sharply at **$10.0\text{ kHz}$** with near $0\text{ dB}$ attenuation.
    - Symmetrical roll-off on both sides of the resonance frequency.
    - **Phase Response**:
      - Below resonance ($1\text{ kHz}$): Phase leads at approximately **$+90.0^\circ$**.
      - At resonance ($10.0\text{ kHz}$): Phase crosses **exactly $0.0^\circ$** with a steep negative slope.
      - Above resonance ($100\text{ kHz}$): Phase lags at approximately **$-90.0^\circ$** (total $180^\circ$ phase excursion).
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Center frequency $10.0\text{ kHz} \pm 2\%$; phase zero-crossing at resonance apex within $\pm 3^\circ$.

---

### Category 13: Sweep Parameters, Auto-Ranging & Bode Cursors

---

#### TC-FF-05: Sweep Resolution & Points per Decade (Pts/dec)
*Validates logarithmic frequency step resolution, frequency interpolation, and execution duration.*

- **Preparation Phase**:
  - RC Filter connected ($f_c = 1\text{ kHz}$). Scope in `f(f)` mode, span $100\text{ Hz}$ to $10\text{ kHz}$ (2 decades).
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
    - At `5 Cycles`: At $10\text{ Hz}$, each step evaluates for only $0.5\text{ s}$ ($5 \times 0.1\text{ s}$). The sweep is quick, but slight trace fuzz/noise jitter may appear at the lowest frequencies.
    - At `30 Cycles`: At $10\text{ Hz}$, each step dwells for $3.0\text{ s}$ ($30 \times 0.1\text{ s}$). The measurement averages over multiple complete periods, producing an exceptionally clean, noise-free transfer curve even in the presence of line hum.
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
  - Connect a deep filter (e.g., 2nd-order or 4th-order lowpass filter with $> 50\text{ dB}$ stopband attenuation).
  - Scope in `f(f)` mode, span $100\text{ Hz}$ to $100\text{ kHz}$.
- **Run Phase**:
  1. Start the sweep at $100\text{ Hz}$ with $2.0\text{ V}_{\text{pp}}$ input.
  2. Watch the Channel B voltage range indicator in the panel as the sweep progresses into the deep stopband ($> 10\text{ kHz}$).
- **Evaluation Phase**:
  - **Expected Outcome**:
    - In the passband ($0\text{ dB}$, $2\text{ V}_{\text{pp}}$), Ch B operates at `500 mV/div`.
    - As the filter attenuates the signal below $-20\text{ dB}$ ($200\text{ mV}_{\text{pp}}$), the scope **automatically steps down** Ch B range to `100 mV/div`.
    - When attenuation exceeds $-40\text{ dB}$ ($20\text{ mV}_{\text{pp}}$), the scope switches to `20 mV/div` or `10 mV/div`.
    - The measured transfer curve maintains clean signal fidelity without bottoming out prematurely into the ADC quantization noise floor, extending effective measurement dynamic range to $> 75\text{ dB}$.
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
  1. Position the mouse cursor directly over the $-3\text{ dB}$ cutoff region on the magnitude curve.
  2. **Right-click and hold** the mouse button.
  3. Read the measurement overlay box.
  4. Move the cursor horizontally along the frequency axis to the stopband ($10\text{ kHz}$).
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
    - At $1.00\text{ kHz}$: Magnitude reads $-3.0\text{ dB} \pm 0.3\text{ dB}$; Phase reads $-45^\circ \pm 3^\circ$.
    - At $10.0\text{ kHz}$: Magnitude reads $-20.0\text{ dB} \pm 0.8\text{ dB}$; Phase reads $-84^\circ \pm 3^\circ$.
    - Releasing right mouse button clears cursor overlay.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Cursor precisely interpolates frequency, gain in dB, and phase in degrees simultaneously.

---

#### TC-FF-10: Differential Bode Cursors & -3 dB Bandwidth Measurement
*Validates dual-cursor differential frequency (bandwidth), delta gain (attenuation), and delta phase.*

- **Preparation Phase**:
  - Completed Low-Pass Filter Bode plot displayed on `f(f)` raster.
- **Run Phase**:
  1. Position mouse on the passband at $100\text{ Hz}$ ($0\text{ dB}$ reference).
  2. Press **`Shift + Right-Click`** to anchor the yellow reference marker.
  3. Move mouse to the $-3\text{ dB}$ cutoff point ($1.00\text{ kHz}$) and **Right-click and hold**.
  4. Read the differential fields in the measurement box.
  5. Move mouse to $10.0\text{ kHz}$ and read $\Delta\text{dB}$ (1 decade attenuation).
  6. Press **`Delete`** key to clear reference marker.
- **Evaluation Phase**:
  - **Expected Outcome**:
    - Yellow reference crosshair anchors at $(100\text{ Hz}, 0.0\text{ dB}, 0.0^\circ)$.
    - Probing at the cutoff frequency ($1.00\text{ kHz}$) displays:
      ```text
      F: 1.00 kHz
      ΔF: +900 Hz
      ChB Mag: -3.0 dB
      ΔMag: -3.0 dB
      ChB Phase: -45.0°
      ΔPhase: -45.0°
      ```
    - Probing at $10.0\text{ kHz}$ displays:
      ```text
      ΔMag: -20.0 dB (Roll-off across 1 decade)
      ΔPhase: -84.0°
      ```
    - Pressing `Delete` clears the yellow reference crosshair immediately.
  - **Actual Result**: [ Pass / Fail ]
  - **Pass Criteria**: Accurate differential readouts for $\Delta F$, $\Delta\text{Mag}$ in dB, and $\Delta\text{Phase}$ in degrees; direct readout of $-3\text{ dB}$ bandwidth.

---

## 8. Master Test Execution Sign-Off Matrix

| Test ID | Test Case Name | Target Mode | Target Subsystem | Generator Used | Result (P/F) | Tested By | Date |
|---|---|---|---|---|---|---|---|
| **TC-FT-01** | Continuous Acquisition (Run) | `f(t)` Time | Engine / Raster | [ ] Ext / [ ] Int | | | |
| **TC-FT-02** | Acquisition Freeze (Stop) | `f(t)` Time | State Machine | [ ] Ext / [ ] Int | | | |
| **TC-FT-03** | Single-Shot Transient Capture | `f(t)` Time | Trigger / Memory | [ ] Ext / [ ] Int | | | |
| **TC-FT-04** | Vertical Scale Sensitivity (V/div) | `f(t)` Time | Analog Gain / ADC | [ ] Ext / [ ] Int | | | |
| **TC-FT-05** | Coupling Modes (AC vs. DC) | `f(t)` Time | Front-End Filter | [ ] Ext / [ ] Int | | | |
| **TC-FT-06** | Vertical Offset & Right-Click Reset | `f(t)` Time | Offset DAC / GUI | [ ] Ext / [ ] Int | | | |
| **TC-FT-07** | Waveform Inversion (`Inv`) | `f(t)` Time | Math Pipeline | [ ] Ext / [ ] Int | | | |
| **TC-FT-08** | Probe Attenuation (`X10`) | `f(t)` Time | Display Scaling | [ ] Ext / [ ] Int | | | |
| **TC-FT-09** | Multi-Channel Display (Ch A & Ch B) | `f(t)` Time | Interleaving / Color | [ ] Ext / [ ] Int | | | |
| **TC-FT-10** | Timebase Scaling (T/div) | `f(t)` Time | Timebase Clock | [ ] Ext / [ ] Int | | | |
| **TC-FT-11** | Interpolation (Linear/Sinc/Dot) | `f(t)` Time | Reconstruction DSP | [ ] Ext / [ ] Int | | | |
| **TC-FT-12** | Resolution (High-Res/ED/Norm) | `f(t)` Time | Decimation Engine | [ ] Ext / [ ] Int | | | |
| **TC-FT-13** | Edge Trigger Slope (Rise/Fall) | `f(t)` Time | Trigger Comparator | [ ] Ext / [ ] Int | | | |
| **TC-FT-14** | Trigger Level Dragging & Tracking | `f(t)` Time | Trigger DAC / GUI | [ ] Ext / [ ] Int | | | |
| **TC-FT-15** | Trigger Hysteresis Adjustment | `f(t)` Time | Noise Rejection | [ ] Ext / [ ] Int | | | |
| **TC-FT-16** | Trigger Delay (Pre/Post Trigger) | `f(t)` Time | Ring Buffer Timing | [ ] Ext / [ ] Int | | | |
| **TC-FT-17** | Trigger Sweep Modes (Auto/Repeat) | `f(t)` Time | Sweep Sequencer | [ ] Ext / [ ] Int | | | |
| **TC-FT-18** | Dynamic Measurement Cursor | `f(t)` Time | Cursor Engine | [ ] Ext / [ ] Int | | | |
| **TC-FT-19** | Persistent Reference & Delta Markers | `f(t)` Time | Math / Delta | [ ] Ext / [ ] Int | | | |
| **TC-FT-20** | Marker Deletion (Delete Key) | `f(t)` Time | Event Handler | [ ] Ext / [ ] Int | | | |
| **TC-FT-21** | Time Zoom Window Activation | `f(t)` Time | Multi-Window UI | [ ] Ext / [ ] Int | | | |
| **TC-FT-22** | Viewport Panning in Time Zoom | `f(t)` Time | Deep Buffer Sync | [ ] Ext / [ ] Int | | | |
| **TC-FT-23** | Phosphor Persistence (`Pers`) | `f(t)` Time | Raster Accumulator | [ ] Ext / [ ] Int | | | |
| **TC-FT-24** | Screenshot Export ("R" & "W") | `f(t)` Time | Canvas Serialization| [ ] Ext / [ ] Int | | | |
| **TC-FT-25** | Animated GIF Recording (`-gif`) | `f(t)` Time | Video Encoding | [ ] Ext / [ ] Int | | | |
| **TC-FV-01** | In-Phase Signals (0°) Straight Line | `f(v)` X-Y | 2D Transfer Ratio | [ ] Ext / [ ] Int | | | |
| **TC-FV-02** | Quadrature Phase (90°) Circle/Ellipse| `f(v)` X-Y | Orthogonal Mapping | [ ] Ext / [ ] Int | | | |
| **TC-FV-03** | Anti-Phase (180°) Inverted Diagonal | `f(v)` X-Y | Polarity Mapping | [ ] Ext / [ ] Int | | | |
| **TC-FV-04** | Frequency Ratio 1:2 Figure-Eight | `f(v)` X-Y | Harmonic Lissajous | [ ] Ext / [ ] Int | | | |
| **TC-FV-05** | X-Axis Channel Reassignment | `f(v)` X-Y | Input Multiplexing | [ ] Ext / [ ] Int | | | |
| **TC-FV-06** | Independent Voltage Scaling | `f(v)` X-Y | Dual Scale Mapping | [ ] Ext / [ ] Int | | | |
| **TC-FV-07** | Offset Dragging & Right-Click Reset | `f(v)` X-Y | 2D Center Dragging | [ ] Ext / [ ] Int | | | |
| **TC-FV-08** | 2D Cursor & Differential (Vx, Vy) | `f(v)` X-Y | Coordinate Engine | [ ] Ext / [ ] Int | | | |
| **TC-FFT-01**| Fundamental Spectral Peak Accuracy | `FFT` Spectrum | DFT Bin Calculation | [ ] Ext / [ ] Int | | | |
| **TC-FFT-02**| Harmonic Distortion (Square Wave) | `FFT` Spectrum | Harmonic Purity | [ ] Ext / [ ] Int | | | |
| **TC-FFT-03**| Windowing Functions Leakage Check | `FFT` Spectrum | Windowing DSP | [ ] Ext / [ ] Int | | | |
| **TC-FFT-04**| Display Units (dBFS, V, dBV, dBm) | `FFT` Spectrum | Unit Scaling | [ ] Ext / [ ] Int | | | |
| **TC-FFT-05**| Logarithmic vs. Linear Span | `FFT` Spectrum | Horizontal Scale | [ ] Ext / [ ] Int | | | |
| **TC-FFT-06**| Spectral Persistence (`Pers`) | `FFT` Spectrum | Peak Accumulator | [ ] Ext / [ ] Int | | | |
| **TC-FFT-07**| Interactive Peak Cursor | `FFT` Spectrum | Peak Tracking | [ ] Ext / [ ] Int | | | |
| **TC-FFT-08**| Differential Spectral Cursors | `FFT` Spectrum | Delta F / Delta dB | [ ] Ext / [ ] Int | | | |
| **TC-FFT-09**| Dual-Channel Spectrum Inspection | `FFT` Spectrum | Multi-Trace DFT | [ ] Ext / [ ] Int | | | |
| **TC-FFT-10**| Range Sensitivity & Floor Dynamic Range| `FFT` Spectrum | Pre-amp / SFDR | [ ] Ext / [ ] Int | | | |
| **TC-FF-01** | Unity Gain Loopback Baseline | `f(f)` Bode | Calibration Zero | [ ] Ext / [ ] Int | | | |
| **TC-FF-02** | 1st-Order Low-Pass Filter Cutoff | `f(f)` Bode | -3dB / Roll-off | [ ] Ext / [ ] Int | | | |
| **TC-FF-03** | High-Pass Filter Characterization | `f(f)` Bode | Phase Lead / Rejection| [ ] Ext / [ ] Int | | | |
| **TC-FF-04** | 2nd-Order RLC Band-Pass Filter | `f(f)` Bode | Resonance / Q / Phase| [ ] Ext / [ ] Int | | | |
| **TC-FF-05** | Sweep Resolution (`Pts/dec`) | `f(f)` Bode | Density / Duration | [ ] Ext / [ ] Int | | | |
| **TC-FF-06** | Cycles / Dwell Tuning | `f(f)` Bode | Low-Freq Settling | [ ] Ext / [ ] Int | | | |
| **TC-FF-07** | Auto-Ranging (`-ff-auto-range`) | `f(f)` Bode | Dynamic Range Boost| [ ] Ext / [ ] Int | | | |
| **TC-FF-08** | SCPI External Gen vs. Internal AWG | `f(f)` Bode | Generator Dispatch | [ ] Ext / [ ] Int | | | |
| **TC-FF-09** | Interactive Bode Cursor (dB & Phase) | `f(f)` Bode | Point Evaluation | [ ] Ext / [ ] Int | | | |
| **TC-FF-10** | Differential Bode Cursors (Bandwidth)| `f(f)` Bode | -3dB Bandwidth | [ ] Ext / [ ] Int | | | |

---

## 9. Related Documentation

- **[Features and Controls](Features-and-Controls)**: Comprehensive reference for all on-screen widgets, dials, and keyboard/mouse shortcuts.
- **[Trigger Modes](Trigger-Modes)**: Deep-dive into Advanced, Window, Interval, Pulse Width, Runt, Dropout, and Digital MSO triggering.
- **[Testing & Debugging](Testing-and-Debugging)**: Automated unit testing, dynamic CPU profiling, and 20+ minute automated UI fuzz testing.
- **[Generator Control (Demo)](Generator-Control-(Demo))**: Full configuration guide for the software signal generator in demo mode.
