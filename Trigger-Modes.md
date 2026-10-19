# Trigger Modes

Fynescope provides a comprehensive hardware-accelerated triggering architecture utilizing the PicoScope 2000A/MSO trigger pipelines (and high-fidelity simulation in Demo Mode). This guide covers every trigger type, qualification conditions, MSO digital triggers, and operational modes.

---

## Real-Time Trigger Status Indicator

A dedicated status badge on the top toolbar displays the real-time trigger state for every acquired buffer:

| Status Badge | Importance / Color | Description |
|---|---|---|
| **`Trig'd`** | Green (`Success`) | A genuine trigger event was recognized by the analog threshold or MSO digital condition and released the acquisition. |
| **`Wait`** | Yellow / Orange (`Warning`) | The scope is armed and waiting for a qualifying trigger event (e.g. in Repeat or Single sweep mode). |
| **`Auto`** | Yellow / Orange (`Warning`) | The auto-trigger timeout elapsed without detecting a qualifying event in auto-trigger supported modes (Simple, Advanced, Window); an automatic trigger was forced so the waveform continues refreshing. |
| **`Stop`** | Red (`Danger`) | Scope acquisition is stopped or paused. |

> [!NOTE]
> Trigger types that require a pulse-width qualifier (PWQ) or do not support hardware auto-trigger timeouts (specifically: **Window PW**, **Window Dropout**, **Interval**, **Pulse Width**, **Dropout**, **Runt**, and **Rise/Fall**) display **`Wait`** instead of **`Auto`** while waiting for a qualifying event, even when the trigger mode is set to Auto.

In client/server setups (such as the Remote GUI architecture), trigger state evaluation is synchronized across TCP so remote clients reflect the true hardware trigger state in real time.

---

## Trigger Types Overview

Select the active trigger type from the **Type** dropdown in the right-hand **Time Division** panel.

| Trigger Type | Detection Mechanism | Primary Applications |
|---|---|---|
| **Simple** | Single-channel edge threshold crossing | General-purpose waveform synchronization |
| **Advanced** | Edge trigger with dual-sided hysteresis | Noisy signals, eliminating false trigger re-arms |
| **Window** | Voltage threshold window (entering/exiting) | Level-sensitive bounds checking, power supply monitoring |
| **Interval** | Time elapsed between consecutive edges of the *same* polarity | Clock jitter, frequency drift, period violations |
| **Pulse Width** | Time elapsed between consecutive edges of *opposite* polarity | Glitch capture, runt pulses, PWM duty violations |
| **Window Pulse Width** | Pulse duration qualifier constrained within a voltage window | Signals with multi-level transitions or DC offset drifts |
| **Dropout** | Signal ceases transitioning and remains static beyond a timeout | Clock failure detection, dead-bus watchdog, missing pulses |
| **Window Dropout** | Signal remains inside or outside a voltage window beyond a timeout | Power rail brownouts, stuck logic levels |
| **Runt** | Pulse crosses one threshold but fails to reach the second | Logic contention, reflections, insufficient drive strength |
| **Rise/Fall Time** | Transition time between lower and upper thresholds (slew rate) | Slew rate violations, capacitive bus overload |
| **Digital (MSO)** | Pattern and edge triggering across 16 digital channels (D0–D15) | Logic analyzer triggering, state machine debugging |
| **Complex** *(Exp.)* | Multi-channel boolean AND logic across analog channels | Multi-signal state conditions |

---

## Detailed Trigger Descriptions

### 1. Simple Trigger
The standard single-channel edge trigger.
- **Threshold**: Voltage level (in mV) that the signal must cross.
- **Direction**: Rising or Falling.
- **Auto-Trigger Timeout**: Automatically triggers if no event occurs within 1000 ms, ensuring continuous display update even when disconnected.

### 2. Advanced Trigger
Utilizes the PicoSDK unified hardware trigger pipeline for the primary trigger channel.
- **Hysteresis**: Adds a configurable noise-rejection band (in mV) around the trigger threshold.
- **Operation**: The signal must traverse completely across the hysteresis band before the trigger can re-arm, preventing noise from generating spurious triggers on slow edges.

### 3. Window Trigger
Triggers based on whether a signal crosses, enters, or exits a defined voltage window bounded by an **Upper Threshold** and a **Lower Threshold**.
- **Interactive Boundaries**: On the `f(t)` plot, two horizontal trigger lines mark the window boundaries. You can click and drag either line to adjust voltage levels interactively.
- **Threshold Modes**:
  - **Inside / Entering**: Triggers when the waveform enters the window.
  - **Outside / Exiting**: Triggers when the waveform departs the window.

### 4. Interval Trigger
Measures the time between two consecutive edges of the **same polarity** (e.g., rising edge to rising edge) and triggers if the measured period matches a qualification condition:
- **Conditions**:
  - **Less Than (`<`)**: Triggers if the period is shorter than the threshold (frequency too high).
  - **Greater Than (`>`)**: Triggers if the period is longer than the threshold (frequency too low).
  - **In Range (`[t1, t2]`)**: Triggers if the period falls between lower and upper bounds.
  - **Out Of Range**: Triggers if the period falls outside the specified time window.
- **Time Inputs**: Configured using high-precision 7-segment digital displays.

### 5. Pulse Width Trigger
Measures the duration of a pulse — the time between two consecutive edges of **opposite polarity** (e.g., rising edge to falling edge for a positive pulse).
- **Polarity**: Positive pulse or Negative pulse.
- **Time Conditions**: `Less Than`, `Greater Than`, `In Range`, or `Out Of Range`.
- **Primary Use**: Detecting runt pulses, unexpected glitches, or pulses exceeding maximum allowable widths in PWM circuits.

### 6. Window Pulse Width Trigger
Combines Window triggering with Pulse Width timing constraints.
- The signal must remain inside (or outside) the dual-threshold voltage window for a specified duration before transitioning out.
- Prevents false pulse-width triggers caused by ground bounce or baseline voltage wander.

### 7. Dropout Trigger
Detects when a signal stops transitioning.
- **How it Works**: A continuous watchdog timer resets on every valid edge. If the signal remains at its current state without transitioning for longer than the specified **Dropout Time**, the trigger fires.
- **Direction**:
  - **High Dropout**: Fires if the signal stays High longer than the timeout.
  - **Low Dropout**: Fires if the signal stays Low longer than the timeout.
  - **Either**: Fires if the signal stays at either level without toggling.

### 8. Window Dropout Trigger
Detects when a signal enters or exits a voltage window and remains static inside or outside that window for longer than the dropout timeout.
- Essential for monitoring power rails to detect brownout conditions or latch-up events where a rail drops into an invalid logic threshold zone and stalls.

### 9. Runt Trigger
Detects logic signals that begin a transition but fail to reach the full legal logic level before returning.
- **Operation**: Defined by an Upper Threshold and a Lower Threshold.
- A **Positive Runt** crosses the Lower Threshold rising, but fails to reach the Upper Threshold before falling back below the Lower Threshold.
- A **Negative Runt** crosses the Upper Threshold falling, but fails to reach the Lower Threshold before rising back above the Upper Threshold.
- Can be qualified with time duration bounds (e.g., runts narrower than a specific limit).

### 10. Rise/Fall Time (Slew Rate) Trigger
Measures the transition time required for a waveform to traverse between the Lower Threshold and the Upper Threshold.
- **Rise Time Mode**: Measures time from Lower Threshold to Upper Threshold.
- **Fall Time Mode**: Measures time from Upper Threshold to Lower Threshold.
- **Conditions**: Triggers if the transition duration is **Slower Than** a limit (excessive capacitance/weak drive) or **Faster Than** a limit (potential EMI/ringing).

---

## Mixed-Signal (MSO) Digital Triggering

When using a Mixed-Signal Oscilloscope (e.g., PicoScope 2206B MSO) or running in Demo Mode, Fynescope provides 16 digital trigger inputs (`D0`–`D15`).

### Channel Direction States
Navigate to the **Digital** panel. Each digital channel row includes a direction dropdown with 5 state options:
- **`X` (Don't Care)**: Channel state is ignored during trigger evaluation.
- **`L` (Low)**: Channel must be at a logic low level (below the port threshold).
- **`H` (High)**: Channel must be at a logic high level (above the port threshold).
- **`R` (Rising Edge)**: Channel must transition from Low to High.
- **`F` (Falling Edge)**: Channel must transition from High to Low.

### Multi-Level Digital & Analog Trigger Logic
Fynescope provides dual-level combinational trigger logic on the Digital control panel:

1. **Digital Channels Logic (`Channels: AND / OR`)**:
   - Determines how active digital channel conditions (`D0`–`D15`) are combined among themselves:
     - **AND**: All configured digital channel states must be satisfied simultaneously (e.g. `D0` Rising AND `D1` High).
     - **OR**: Any one of the configured digital channel conditions triggers the digital trigger block.
2. **Analog / Digital Combine Logic (`Analog/Digital: OR / AND`)**:
   - Determines how the analog trigger (or complex multi-channel analog trigger) and the digital trigger block are combined:
     - **OR**: Either the analog trigger condition OR the digital pattern condition fires the oscilloscope acquisition.
     - **AND**: Both the analog trigger condition AND the digital pattern condition must hold simultaneously before the scope triggers.

---

## Equivalent Time Sampling (ETS) Mode

When **ETS** mode is selected:
- The oscilloscope accumulates samples across hundreds of successive trigger sweeps, interleaving samples to reconstruct repetitive signals with effective sampling rates up to 10–20 GS/s.
- **Trigger Restrictions**: In ETS mode, the trigger type is strictly locked to **Simple** or **Advanced** edge triggering. Timing-qualified and window triggers are disabled, as ETS requires deterministic, phase-coherent edge alignment.

---

## Complex Multi-Channel Trigger ⚠️ (Experimental)

Complex triggering allows defining simultaneous conditions across multiple physical analog channels using AND logic.
- **Enabling**: Check the **Cmpx** checkbox in the trigger panel.
- **Channel Conditions**: In each channel's drawer, select `Don't Care`, `True`, or `False`.
- **Evaluation**: The trigger fires only when all channels marked `True` simultaneously satisfy their independent threshold and direction requirements.
- *(Hardware validation on real PicoScope units is ongoing).*
