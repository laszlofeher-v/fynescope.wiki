# Protocol Decoding

Fynescope includes a built-in **Decode** tab that allows you to analyze and decode digital communication protocols directly from the analog waveform data.

## Supported Protocols

Currently, Fynescope supports the following protocols:

### UART
- **Description:** Asynchronous serial communication.
- **Settings:**
  - **Baud Rate:** Set the expected baud rate (e.g., 9600, 115200).
  - **Data Bits:** The number of data bits in a frame (typically 8).
  - **Stop Bits:** The number of stop bits (1, 1.5, or 2).
  - **Parity:** Error-checking parity bit configuration (None, Even, Odd, Mark, Space).
  - **Bit Order:** Specify whether the data is sent LSB (Least Significant Bit) or MSB (Most Significant Bit) first.
  - **Show Bitstarts:** When enabled, visual markers indicate the start of individual bits within the waveform.
- **Visualization:** Decoded bytes and any detected framing or parity errors are displayed directly below the active signal on the time-domain `f(t)` graph.

### SPI
- **Description:** Serial Peripheral Interface (synchronous serial communication).
- **Settings:**
  - **Channel 1 (CLK):** Select the physical or virtual channel acting as the Clock signal.
  - **Channel 2 (MOSI):** Select the physical or virtual channel acting as the Master Out Slave In (data) signal.
  - *(Note: Currently supports CPOL=0, CPHA=0 SPI mode)*
- **Visualization:** As with UART, the decoded output is superimposed on the primary oscilloscope view.

## General Settings
For all protocols, you can configure the threshold levels that determine logical highs and lows from the analog signal:
- **Threshold:** The analog voltage level that separates a logical `1` from a logical `0`.
- **Hysteresis:** A voltage band around the threshold to prevent noise from causing false edge detections.
- **Invert:** Flips the logical interpretation of the signal (treats voltages above the threshold as `0` and below as `1`).

## How to Use
1. Capture the signal you want to decode on one (or two, for SPI) of your channels.
2. Navigate to the **Decode** tab in the right-hand control panel.
3. Check **Enable Decoder** to turn on protocol decoding.
4. Select the desired protocol (UART or SPI) and configure the relevant signal channels and protocol-specific parameters.
5. The decoded data tokens will automatically appear underneath the corresponding waveform traces in the `f(t)` view.