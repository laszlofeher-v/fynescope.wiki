# Resolution Increase and Oversampling Modes

Fynescope provides several resolution increase and oversampling modes to improve signal visibility, reduce noise, and prevent aliasing at longer timebases. These features leverage the hardware capabilities of your PicoScope (or the built-in simulator) to process high-speed samples before they are displayed.

You can select the resolution mode in the **Time Division** panel of the Fynescope UI.

## Available Modes

### 1. Normal Mode
In **Normal** mode, Fynescope requests the exact number of samples needed for the display at the selected timebase. No extra oversampling or digital processing is performed by the scope hardware before sending the data. This is the default setting and provides a direct, unfiltered view of the digitized signal.

### 2. High-Res Mode (Average)
The **High-Res** mode (hardware *Average* ratio mode) uses oversampling to increase the vertical resolution of your signal and significantly reduce random noise.

- **How it works**: The hardware samples the signal at a much higher rate than needed for the display. It then calculates the arithmetic mean (average) of these adjacent samples to produce each data point shown on the screen.
- **Benefits**: This mode smooths out high-frequency noise and can increase the effective bit depth of your oscilloscope, revealing fine details in a noisy signal.

### 3. Decimate Mode
In **Decimate** mode, the scope oversamples the signal but only retains a single sample from each oversampled block, discarding the rest.

- **How it works**: If the oversampling ratio is 10, the hardware samples 10 times per display point but only sends one of those samples to the software.
- **Benefits**: While less common for noise reduction than Averaging, Decimation is useful for reducing the data rate while keeping the raw, unaltered value of the retained samples. Because the discarded samples are not examined, short glitches between retained samples can be missed (use ED mode to capture them).

### 4. ED (Envelope Detect) Mode
The **Envelope Detect (ED)** mode is specifically designed to prevent aliasing when viewing high-frequency signals on a slow timebase.

- **How it works**: The hardware oversamples the signal at high speed. Instead of averaging or picking a single point, the scope tracks and returns both the **Maximum** and **Minimum** values observed during each sample interval.
- **Benefits**: Fynescope draws a filled vertical column between the min and max values on the screen. This ensures that short-duration peaks, glitches, and the true amplitude of high-frequency AM modulated signals are captured and displayed accurately, even if the display resolution is too low to show the individual cycles.

---

### Implementation Details

Under the hood, these features utilize the `RatioMode` settings within the PicoSDK (such as `RatioModeAverage`, `RatioModeDecimate`, and `RatioModeAggregate` for ED). Fynescope dynamically calculates the optimal oversampling ratio based on your current timebase, the maximum sampling rate of your device, and the available hardware memory, ensuring you always get the best possible signal representation.
