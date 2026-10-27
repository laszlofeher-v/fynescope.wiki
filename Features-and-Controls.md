# Features and Controls

Fynescope provides a comprehensive suite of visualization panels, interactive controls, and configuration options. This page details all primary display modes, input interactions, mixed-signal controls, and media export utilities.

---

## Interactive Plotting & Control Panels

The main application window organizes display modes into dedicated tabs, accompanied by a context-sensitive control drawer on the right side:

- **f(t) Time Domain**: The primary oscilloscope view showing analog waveforms and digital channels over time.
  - Controls on the right configure timebase, interpolation (Linear or sin(x)/x), trigger type and parameters, and per-channel vertical scales.
  - Check the **Pers** checkbox to enable phosphor-style persistence, overlaying successive waveform sweeps.
- **FFT Spectrum Analyzer**: Real-time Fast Fourier Transform converting captured time-domain signals into the frequency domain.
  - Supports both logarithmic and linear frequency X-axis scales.
  - Magnitude persistence displays peak envelopes and spectral trends over time.
- **f(f) Bode Plot (Frequency Response Analysis)**: Performs automated frequency sweeps to characterize circuits and filters.
  - Plots amplitude response (gain/attenuation in dB) across frequency for all channels.
  - Optional phase response plotting.
  - **Pts/screen Control**: Configures horizontal sweep resolution as the total number of measurement points plotted across the screen/sweep span (adjustable from 5 to 2000 points, default 100). Points are distributed across the sweep (logarithmically or linearly) to define the exact curve resolution independent of span width.
  - **Log / Linear Sweeping & Grids**: Supports both logarithmic and linear frequency sweeps and grid displays. In logarithmic mode, narrow frequency spans automatically render adaptive logarithmic subdivisions and labels. In linear mode, clean adaptive labels with step-matched decimal resolution are rendered.
  - **Cycles Control**: Adjusts the number of cycles evaluated per frequency step (default: 20 cycles) to balance sweep speed against measurement precision.
  - **Dwell Time (Δt)**: Configures minimum settling time per frequency step.
  - **Auto-Ranging (`-ff-auto-range`)**: When enabled via the command-line flag, the scope automatically scales channel voltage ranges dynamically at each frequency step to maximize ADC dynamic range.
  - **Signal Source**: Use either the internal AWG or an external SCPI signal generator (`Use External Gen`).
- **f(v) X-Y Plotting**: Plots one channel against another on orthogonal axes, ideal for analyzing phase shifts, transfer characteristics, and Lissajous figures.
- **Filters**:
  - **Digital Filters**: Applies real-time digital Low-Pass, High-Pass, Band-Pass, or Band-Stop filters (FIR or IIR) to any channel. Includes **Zero-Phase (FiltFilt)** filtering to eliminate phase distortion.
  - **RLC Filters (Demo Mode)**: Simulates physical Resistor-Inductor-Capacitor circuit topologies on simulated signals for interactive filter design and analysis.
- **Decode**: Real-time protocol decoding for **UART** and **SPI** buses directly from analog signals. See [Protocol Decoding](Protocol-Decoding) for detailed setup.
- **Gen / AWG**: Arbitrary Waveform Generator configuration. Allows selecting standard waveforms (Sine, Square, Triangle, Ramp, DC, Noise), loading on-screen channel buffers, or drawing custom shapes.
- **Multiscope (`-multi`)**: Multi-instrument synchronization tab. Coordinate acquisition across multiple networked oscilloscopes, broadcast timebase/trigger/vertical parameters from a server to clients, and overlay remote waveforms onto the main f(t) raster with interactive on-screen positioning. See [Multiscope](Multiscope) for complete setup instructions.

---

## Mixed-Signal (MSO) Digital Channels

For Mixed-Signal Oscilloscope models (such as the PicoScope 2206B MSO) or when running in demo mode, Fynescope provides 16 digital input channels organized into two 8-bit ports:
- **Port 0**: Digital channels `D0` through `D7`
- **Port 1**: Digital channels `D8` through `D15`

### Digital Channel Configuration
Access the **Digital** tab in the right-hand panel:
- **Port Enable**: Toggle "Enable Port 0 (D0-D7)" and "Enable Port 1 (D8-D15)" independently. Disabling an unused port conserves processing overhead and display area.
- **Per-Channel Enable & Color**: Each digital channel has an individual `CheckColorPick` widget. Left-click to enable or disable the trace; right-click to customize its on-screen color.
- **Channel Stacking ("D0 at Bottom")**:
  - By default, digital channels are stacked with `D0` at the top of the digital raster.
  - Checking **D0 at Bottom** inverts the stacking order, placing `D0` at the bottom and `D15` at the top, matching standard logic analyzer conventions.
- **Dual-Level Combinational Digital Triggering**:
  - **Channels Logic (`AND` / `OR`)**: Configures whether all active digital channel conditions must match simultaneously (`AND`) or any single channel match suffices (`OR`).
  - **Analog/Digital Combine Logic (`OR` / `AND`)**: Configures whether the analog trigger condition and the digital trigger conditions are OR-ed (trigger on either event) or AND-ed (trigger only when both co-occur).
- **Digital Raster View**: Digital signals are rendered in a dedicated digital sub-raster on the `f(t)` plot, clearly displaying high, low, and transition states.

### Configurable Logic Level Thresholds
Each digital port features an independent hardware voltage threshold comparator:
- Thresholds are configured using a 7-segment digital display ranging from **–5.0 V to +5.0 V** (mapped internally from –32767 to +32767 ADC counts).
- Standard logic family voltage thresholds:
  - **TTL**: +1.4 V
  - **CMOS**: +2.5 V
  - **ECL**: –1.3 V
  - **User**: Any arbitrary custom voltage level between –5.0 V and +5.0 V.
- *(Note: In Demo Mode, physical hardware comparator thresholds are hidden as digital signals are generated programmatically).*

---


## Mouse & Keyboard Interactions

### Run / Stop Control
- **Play/Pause Icon**: Left-click the large toolbar icon to start or stop continuous waveform acquisition.

### Timebase & Time Zoom
- **Adjusting Timebase**: Left-click and drag horizontally, or scroll with the mouse wheel on the timebase label in the control panel to change horizontal time/div.
- **Time Zoom Overview**:
  - Click the **magnifier icon** next to the timebase control to open the secondary **Time Zoom** window.
  - The Time Zoom window captures a broad overview of the acquired record.
  - The main window acts as a magnified viewport into the snapshot.
  - Adjust the main window timebase to zoom in/out (the viewport indicator box in the Time Zoom window scales accordingly).
  - **Click or drag** within the Time Zoom window to instantly pan the main viewport to that exact time location.
  - Click and drag time labels in the Time Zoom window to pan the signal horizontally.

### Vertical Channel Positioning & Scaling
- **Vertical Offset**: Click and drag or scroll with the mouse wheel on a channel label (e.g., `chA`, `chB`) to adjust its vertical position on the screen.
- **Reset Offset**: **Right-click** directly on any channel label to instantly reset its vertical offset back to zero (center screen).
- **Voltage Range**: Scroll on the voltage range dropdown or click to select vertical scales from ±20 mV up to ±20 V.

### Measurement Cursors & Persistent Markers
- **Dynamic Measurement Cursor**: **Right-click** anywhere on the active waveform raster. A measurement cursor appears at that exact mouse position, displaying real-time coordinate readouts:
  - **Time-Domain `f(t)` / FFT / Bode `f(f)`**: Displays both the signal value at the cursor domain coordinate and the vertical cursor position `(Cur: ...)`.
  - **X-Y Mode `f(v)`**: Displays the cursor position voltages directly (`ChA(X): ...`, `ChB(Y): ...`) and omits signal sample values, eliminating ambiguity since complex Lissajous curves can contain multiple intersecting or overlapping trace points at any given coordinate.
- **Persistent Reference Point**: Hold **Shift + Right Click** to anchor a persistent reference marker.
- **Differential Measurements (Δ)**: Placing subsequent reference points automatically calculates and displays the delta values:
  - **`f(t)`**: **ΔT** (time difference), **ΔV** (voltage difference), and **ΔF** (equivalent frequency 1/ΔT).
  - **`f(v)`**: Inline **ΔV** on X and Y channel readouts (`ΔV: ...`).
  - **`FFT`**: **ΔF** (frequency difference) and **ΔV** (magnitude difference).
  - **`f(f)`**: **F** and **ΔF** (frequency and frequency difference with dynamic high-resolution decimal precision for Hz, kHz, and MHz), **Δ** (magnitude gain and phase differences).
- **Deleting Markers**: Hover the mouse over an existing reference marker and press the **Delete** or **Backspace** key on your keyboard to remove it.

### Trigger Controls
- **Trigger Level Dragging**: Click and drag the trigger level arrow on the right side of the raster to interactively move the voltage threshold up or down.
- **Hysteresis Adjustment**: Use the **mouse scroll wheel** while hovering over the trigger point to widen or narrow the hysteresis band.
- **Pre/Post-Trigger Delay**: Drag the trigger time marker horizontally along the time axis to adjust horizontal trigger delay.

### Numeric 7-Segment Displays (`disp7` / `disp16`)
- **Scroll Wheel Editing**: Hover the cursor over any individual digit and scroll the mouse wheel up or down to increment or decrement that specific place value.
- **Arrow Keys**: Use the Up/Down arrow keys to change digit values and Left/Right keys to move between digit positions.
- **Direct Entry**: Click on the display and type numeric values directly on your keyboard or numeric keypad.

---

## Visual Indicators & Alerts

- **Trigger Status Indicator**: A high-visibility toolbar indicator adjacent to the Run/Stop button shows the real-time acquisition and trigger state:
  - **`Trig'd`** (Green / Success): A genuine trigger event was detected and released the acquisition sweep.
  - **`Wait`** (Orange / Warning): Acquisition is armed and actively waiting for a valid trigger event (in Repeat/Single mode).
  - **`Auto`** (Orange / Warning): Acquisition is running in Auto sweep mode with an auto-trigger supported type (Simple, Advanced, Window) where an automatic trigger timeout forced sweep release because no valid trigger event occurred within the timeout period.
  - **Note on Trigger Types**: Advanced trigger types that do not support hardware auto-trigger (Window PW, Window Dropout, Interval, Pulse Width, Dropout, Runt, Rise/Fall) display **`Wait`** instead of **`Auto`** while waiting for a trigger, even if the trigger mode is set to Auto.
  - **`Stop`** (Red / Danger): Acquisition is halted/paused.
- **Digital Filter Warning (⚠️)**: A warning icon is displayed next to a channel's label whenever a digital filter (Lowpass, Highpass, Bandpass, or Bandstop) is actively filtering that channel's data, alerting you that the displayed waveform is digitally modified.
- **Channel Clipping / Overvoltage**: Visual cues warn if an incoming signal exceeds the selected hardware input range.

---

## Media Export & Screen Capture

Export screenshots and recordings of your measurements directly from the top toolbar:

- **Raster PNG Export ("R")**: Captures only the central active waveform plot area (grids, traces, cursors, and axis labels) to a high-resolution PNG file.
- **Window PNG Export ("W")**: Captures the complete Fynescope application window, including all side panels, tabs, and current settings.
- **Animated GIF Recording ("GIF")**:
  - Activated by starting the app with the `-gif` flag.
  - Click the **GIF** button on the toolbar to begin recording at 10 frames per second.
  - Records real-time waveform motion, cursor movements, and UI interactions.
  - Click the **Stop** icon when finished. The recorded `.gif` is saved locally with an automatic timestamped filename.

---

## Arbitrary Waveform Generator (AWG) Editor

Accessible via the **Gen** tab on oscilloscopes equipped with a built-in function generator:
- **Preset Waveforms**: Sine, Square, Triangle, Ramp Up, Ramp Down, Sinc, Gaussian, Half-Sine, and DC Voltage.
- **Interactive Drawing**:
  - **Freehand Mode**: Click and drag across the drawing canvas to sketch arbitrary waveforms point-by-point.
  - **Line Segment Mode**: Click consecutive points to connect line segments with live preview rendering.
- **Buffer Import & Persistence**:
  - **From Channel**: Dynamically load the currently displayed waveform buffer from any active channel directly into the AWG.
  - **Last Waveform**: Automatically saves your custom waveform to disk in binary format, allowing instant recall between sessions.

---

## Equivalent Time Sampling (ETS)

For high-frequency repetitive signals that approach or exceed the real-time sample rate of the hardware:
- **Principles of ETS**: By capturing multiple consecutive trigger cycles and incrementally shifting the sampling phase, Fynescope reconstructs an effective sample rate far higher than single-shot block acquisition.
- **Activating ETS**: Select **ETS** from the trigger mode options in the Time Division panel.
- **Constraints**: Repetitive signals only; trigger mode is automatically locked to Simple or Advanced edge triggering to maintain interleave timing consistency.
