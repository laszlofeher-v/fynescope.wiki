# Getting Started

## Prerequisites

- Ubuntu 24.04 or later. Other distros may require additional setup.
- Go 1.27 or later & Fyne 2.6.1+.
- Standard C compiler and dependencies for compiling CGo bindings.

### Fyne and USB Dependencies

For Linux UI support:
```bash
sudo apt-get update && sudo apt-get install -y libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev libgl1-mesa-dev xorg-dev
```

For PicoScope hardware and external SCPI generator support (USB):
```bash
sudo apt install libusb-1.0-0-dev
```

### PicoScope Driver
To use **real hardware**, download the `libps2000a` driver from the [Pico Technology downloads page](https://www.picotech.com/downloads/linux).

---

## Building

First, get your Go dependencies:
```bash
go mod tidy
```

The application can be compiled with different features enabled via build tags:
- `demo`: Pure-Go UI demo mode (no hardware required).
- `sim`: C-level hardware simulator (mocks the PicoScope C driver).
- `scpi`: External SCPI signal generator module.
- `web`: Read-only web server via MJPEG streaming.

**Examples:**
```bash
# Demo UI only
go build -tags=demo -o fynescope .

# C-level Simulator
go build -tags=sim -o fynescope .

# Full build with SCPI and hardware support
go build -tags=scpi -o fynescope .

# Embed version and build date
go build -ldflags="-X main.GitUUID=$(git rev-parse --short HEAD) -X main.BuildDate=$(date +%Y-%m-%d)" .
```

---

## Usage

Run the application directly to auto-detect hardware:
```bash
./fynescope
```

To run purely in demo mode:
```bash
./fynescope -demo
```

### Command-Line Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-demo` | `false` | Run in pure-Go demo mode (no hardware required) |
| `-sim` | `false` | Run in C-level simulator mode (only available with `demo` tag) |
| `-screensize` | `1920x1080` | Set the screen size scaling (e.g., `1920x1080`, `1366x768`) |
| `-chcount=N` | `2` | Number of channels to simulate (demo only, 1–4) |
| `-extgen` | `false` | Enable external SCPI signal generator tab (requires `scpi` build tag) |
| `-gif` | `false` | Enable GIF generation button on the toolbar |
| `-ff-auto-range` | `false` | Enable auto-ranging during f(f) Bode plot sweeps |
| `-webport` | `0` | Start a web server on the specified port (requires `web` build tag) |
| `-webauth` / `-webauth-view` | — | HTTP Basic Auth credentials (e.g., `admin:secret`) |
| `-about` | — | Print version, build date, and license info, then exit |

### UI Scaling

Adjust the scale of the entire application (fonts, icons, padding) using the `FYNE_SCALE` environment variable:
```bash
FYNE_SCALE=1.5 ./fynescope
```
