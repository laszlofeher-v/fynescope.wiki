# Features and Controls

## Interactive Plotting & Control Panels

- **f(t)**: The standard time-domain oscilloscope view. Use the control panel on the right to adjust the timebase, interpolation, trigger settings, and channel properties. Toggle the **Pers** checkbox to overlay successive signal traces.
- **FFT**: The Fast Fourier Transform view for frequency spectrum analysis. Supports logarithmic and linear X-axis display options, and persistence tracking.
- **f(f)**: The frequency response analysis tab for generating Bode plots. Performs automated sweeps, plots amplitude response automatically for all channels, and optionally plots phase. Adjust FFT resolution using the **Cycles** control (default 20).
- **f(v)**: X-Y plotting mode for Lissajous figures or phase relationships between channels.
- **Filters**: Built-in tabs for simple RLC filters (demo mode only) and digital filters (FIR/IIR) with Zero Phase (FiltFilt) support to eliminate phase shifting.

## Mouse & Keyboard Interaction

- **Play icon**: Left-click to start/stop the PicoScope hardware or simulator.
- **Timebase Controls**: Left-click and drag or scroll on the timebase label to adjust. Click the magnifier icon to open the secondary **Time Zoom** window.
- **Time Zoom Window**: Pan the main window by moving the time labels or clicking anywhere on the Time Zoom window.
- **Channel Labels**: Click and drag or scroll on the labels (e.g., `chA`, `chB`) to adjust vertical offset. Right-click to reset offset to zero.
- **Trigger**: Click and drag on the trigger position line to adjust. Use the scroll wheel on the trigger point to change hysteresis.
- **Measurement Cursor**: Right-click on the plot to display the measurement cursor for physical and virtual channels. Hold **Shift + Right Click** to place a persistent reference point (showing ΔT, ΔV, ΔF). Press **Delete** while hovering to remove it.
- **Numeric Inputs**: Hover over a digit and use the mouse scroll wheel to increment/decrement. You can also use up/down/left/right arrows or the numeric keypad.

## Visual Indicators & Warnings

A warning icon (⚠️) is displayed next to a channel's label whenever a digital filter (lowpass, highpass, bandpass, or bandstop) is actively applied to that channel.

## Media Export

Fynescope allows exporting the current visual state into images or animations via the top toolbar:

- **Raster PNG Export ("R")**: Captures only the current active plot area (grids and labels) to a PNG file.
- **Window PNG Export ("W")**: Captures the entire Fynescope application window, including control panels.
- **Window GIF Recording ("GIF")**: Records the entire application window into an animated GIF at 10 frames per second, including the mouse cursor. Click the stop icon when finished.
