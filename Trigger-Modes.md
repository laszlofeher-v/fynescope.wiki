# Trigger Modes

Fynescope supports multiple advanced triggering pipelines for precise signal capturing.

## Simple Trigger
The standard single-channel edge trigger. Select **Simple** to use basic rising or falling edge detection with a configurable threshold and auto-trigger fallback.

## Advanced Trigger
Uses the PicoScope API's unified pipeline for the primary trigger channel. Exposes configurable hysteresis alongside the threshold for standard **Level** triggering (edge detection).

## Window Trigger
Triggers when a signal enters, exits, or crosses a specified voltage window defined by upper and lower thresholds. This mode provides interactive boundaries directly on the f(t) plot.

## Interval Trigger
A time-based qualifier that triggers when the interval between two consecutive edges of the *same* polarity meets specific timing constraints: **Less Than**, **Greater Than**, **In Range**, or **Out Of Range**. The hardware evaluates both voltage threshold and time duration simultaneously.

## Pulse Width Trigger
A time-based qualifier that triggers when a pulse (the duration between two consecutive edges of *opposite* polarity) meets specific timing constraints.

## Complex Trigger ⚠️ Experimental

Complex triggering allows you to define trigger conditions across **multiple channels simultaneously**, using AND logic. 

### Enabling Complex Trigger
Check the **Cmpx** checkbox in the main trigger control panel. A condition dropdown will appear in each active channel's control panel.

### Per-Channel Configuration
- **Condition**: `Don't Care` / `True` / `False` — whether this channel must participate.
- **Direction & Windows**: Standard settings (Direction, Threshold, Hysteresis) are used. Complex **Window** triggering is supported concurrently across channels.

You can **click and drag** the visual trigger point indicators on the f(t) plot to adjust the upper/lower thresholds and their hysteresis boundaries directly on the screen.

### Trigger Logic
A trigger fires only when **all** channels with a `True` condition simultaneously satisfy their edge/level requirement (AND logic). Channels set to `Don't Care` are ignored.

*Note: Complex trigger is under active development and hardware validation with real PicoScope units is ongoing.*
