# Virtual Channels

Virtual channels let you create computed signals derived from the physical hardware channels using arbitrary math expressions. They are displayed on the f(t) raster alongside regular channels with their own color, vertical scale, vertical axis labels, and offset.

> [!IMPORTANT]
> **Virtual Channels cannot be used as trigger sources.** Triggering must always be configured using the physical hardware channels.

## Opening the Virtual Channel Manager

Click the **`+Ch`** button on the top toolbar. A persistent **Virtual Channels** window opens. Clicking `+Ch` again while the window is already open simply brings it back into focus.

## Managing Virtual Channels

The left pane shows a list of all defined virtual channels.

- **New**: Clears the editor form so you can define a new channel.
- **Delete**: Removes the selected channel from the list, immediately erasing its trace from the raster.
- Clicking an entry in the list loads its settings into the editor form for editing.

## Configuring a Virtual Channel

| Field | Description |
|---|---|
| **Name** | Identifier shown in the list. Saving with an existing name overwrites that channel. |
| **Expression** | The math formula (see [Expression Syntax](#expression-syntax) below). |
| **Voltage Range** | Voltage range for the Y-axis scale, identical to the physical channel ranges. |
| **Max / Min / Frq / T** | Read-only displays showing the measured maximum, minimum, frequency, and period (T) of the virtual channel. |
| **Invert** | Flips the signal vertically. |
| **Enable / Color** | A `CheckColorPick` widget. **Left-click** toggles the channel on/off. **Right-click** opens a color picker to choose the trace color. |

Click **Accept** to compile and save the channel. If the expression contains a syntax error, the error is displayed in red beneath the expression field and the form stays open.

## Expression Syntax

Expressions use the physical channel values as variables:

| Variable | Meaning |
|---|---|
| `A` | Current sample value of Channel A (in Volts, `float64`) |
| `B` | Channel B |
| `C` | Channel C |
| `D` | Channel D |

The expression is evaluated **sample-by-sample** immediately after each acquisition, right after the physical channel data has been scaled and digitally filtered.

**Arithmetic operators**: `+`, `-`, `*`, `/`, `**` (power), `%`
**Grouping**: `(`, `)`

**Built-in math functions**:

| Function | Description |
|---|---|
| `Sin(x)`, `Cos(x)`, `Tan(x)` | Trigonometric |
| `Asin(x)`, `Acos(x)`, `Atan(x)` | Inverse trigonometric |
| `Sinh(x)`, `Cosh(x)`, `Tanh(x)` | Hyperbolic |
| `Abs(x)` | Absolute value |
| `Sqrt(x)` | Square root |
| `Pow(x, y)` | x raised to the power y |
| `Log(x)` | Natural logarithm |
| `Log10(x)` | Base-10 logarithm |
| `Exp(x)` | e raised to x |

**Example expressions:**
```
A + B              // sum of two channels
(A - B) / 2        // differential signal
Abs(A)             // rectified signal
Sqrt(A * A + B * B)  // RMS envelope of two channels
(1+B)*A            // AM-modulated signal
```

> **Note:** Virtual channel expressions may only reference physical channels (`A`–`D`). Referencing other virtual channels in an expression is not supported.
