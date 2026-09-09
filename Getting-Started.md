# Getting Started

---

## Building on Windows

This section describes how to build `fynescope` natively on Windows 10/11 (64-bit).

### 1. Get the Source

To clone the repository, you need **Git for Windows**.

**Option A: Install via Winget (Recommended)**
Open Command Prompt or PowerShell and run:
```cmd
winget install --id Git.Git -e --source winget
```

**Option B: Install via the Web**
Download and run the installer from [https://git-scm.com/download/win](https://git-scm.com/download/win).

Once Git is installed, clone the repository:

```cmd
git clone https://github.com/laszlofeher-v/fynescope.git
cd fynescope
```

### 2. Install Go

Download and run the latest Go MSI installer from [https://go.dev/dl/](https://go.dev/dl/).  
Accept all defaults — the installer adds Go to your `PATH` automatically.

Verify the installation:

```cmd
go version
```

### 3. Install a C Compiler (MSYS2 + MinGW-w64 GCC)

`fynescope` uses **CGo** to call into the PicoScope C libraries, so a C compiler is required.
The recommended toolchain on Windows is GCC via [MSYS2](https://www.msys2.org/).

1. Download and run the MSYS2 installer from [https://www.msys2.org/](https://www.msys2.org/).  
   Accept the default installation path (`C:\msys64`).

2. Open the **MSYS2 MinGW 64-bit** terminal (search for it in the Start menu) and update the package database:

   ```bash
   pacman -Syu
   ```

   If the terminal closes during the update, reopen it and run:

   ```bash
   pacman -Su
   ```

3. Install the 64-bit GCC toolchain, `pkgconf`, and `libusb`:

   ```bash
   pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-pkgconf mingw-w64-x86_64-libusb
   ```

4. Add the MinGW `bin` directory to your Windows **system `PATH`**.  
   Open *Settings → System → About → Advanced system settings → Environment Variables*,  
   find the `Path` variable under **System variables**, click **Edit**, and add:

   ```
   C:\msys64\mingw64\bin
   ```

5. Open a **new** Command Prompt or PowerShell window and verify that GCC is visible:

   ```cmd
   gcc --version
   ```

### 4. Enable CGo

Set the `CGO_ENABLED` flag permanently for your user environment:

```cmd
go env -w CGO_ENABLED=1
```

Verify:

```cmd
go env CGO_ENABLED
```

The output should be `1`.

### 5. Install the PicoScope SDK

> **Skip this step** if you only want to build in demo mode.

1. Download the **PicoSDK** installer from the [Pico Technology downloads page](https://www.picotech.com/downloads).
2. Run the installer and accept the default path: `C:\Program Files\Pico Technology\SDK`

The CGo directives in the source already point to this path:

```c
// #cgo windows CFLAGS: -I"C:/Program Files/Pico Technology/SDK/inc"
// #cgo windows LDFLAGS: -L"C:/Program Files/Pico Technology/SDK/lib" -lps4000a
```

If you installed the SDK elsewhere, update those paths in the relevant `ps*/c.go` files before building.

### 6. Download Fyne and All Dependencies

Fyne is a regular **Go module** — there is no separate installer.
Running `go mod tidy` automatically downloads `fyne.io/fyne/v2` and all transitive dependencies, including:

| Package | Purpose |
|---------|---------|
| `fyne.io/fyne/v2` | UI framework |
| `github.com/go-gl/gl` | OpenGL bindings (pure Go, no system install needed) |
| `github.com/go-gl/glfw` | Window & input handling (pure Go, no system install needed) |
| `gonum.org/v1/gonum` | DSP / FFT math |
| `github.com/antonmedv/expr` | Expression evaluator for virtual channels |
| … and others listed in `go.mod` | |

```cmd
go mod tidy
```

> **No extra steps needed for Fyne on Windows.** Unlike Linux (which requires system packages such as `libxrandr-dev` and `libgl1-mesa-dev`), on Windows the OpenGL and GLFW packages link against `opengl32.dll`, which ships with every modern Windows installation.

### 7. Build

The application supports several build tags:

| Tag | Description |
|-----|-------------|
| `demo` | Pure-Go UI demo mode — **no hardware or SDK required** |
| `sim` | C-level hardware simulator (mocks the PicoScope C driver) |
| `scpi` | External SCPI signal generator support |
| `web` | Read-only web server via MJPEG streaming |

**Examples (run in Command Prompt or PowerShell in the repo root):**

| Target | Command |
|--------|---------|
| Demo mode (no SDK needed) | `go build -tags=demo -o fynescope.exe .` |
| C-level simulator | `go build -tags=sim -o fynescope.exe .` |
| Full build with real hardware support | `go build -o fynescope.exe .` |
| Embed version/date (PowerShell) | `go build -ldflags="-X main.GitUUID=$(git rev-parse --short HEAD) -X main.BuildDate=$(Get-Date -Format yyyy-MM-dd)" -o fynescope.exe .` |

> **Tip:** If you only want to try the UI without any hardware or SDK, use `-tags=demo`. This bypasses all CGo compilation of the PicoScope drivers entirely.

### 8. Run

| Mode | Command |
|------|---------|
| Auto-detect hardware | `fynescope.exe` |
| Demo mode | `fynescope.exe -demo` |

### Running Tests on Windows

```cmd
go test -v ./...
```

> **Note:** Tests that exercise CGo driver packages require the SDK and GCC. The pure-Go packages (`gui`, `control`, `demo`, etc.) can be tested without hardware using `-tags=demo`.

---

## Building on Linux

Tested on Ubuntu 24.04. Other distributions may require additional setup.

### 1. Install Prerequisites

**Go 1.27 or later:**  
Download from [https://go.dev/dl/](https://go.dev/dl/) and follow the [official Linux install instructions](https://go.dev/doc/install).

**System libraries for Fyne (UI):**

```bash
sudo apt-get update && sudo apt-get install -y \
  libxrandr-dev libxcursor-dev libxinerama-dev libxi-dev \
  libgl1-mesa-dev xorg-dev libwayland-client0 libxkbcommon-dev
```

**USB support** (required for PicoScope hardware and external SCPI generators):

```bash
sudo apt install libusb-1.0-0-dev
```

### 2. Install the PicoScope Driver

> **Skip this step** if you only want to build in demo mode.

Download the `libps2000a` shared library from the [Pico Technology Linux downloads page](https://www.picotech.com/downloads/linux) and install it following the instructions on that page.

### 3. Clone the Repository

```bash
git clone https://github.com/laszlofeher-v/fynescope.git
cd fynescope
```

### 4. Download Dependencies

```bash
go mod tidy
```

### 5. Build

The application supports several build tags:

| Tag | Description |
|-----|-------------|
| `demo` | Pure-Go UI demo mode — **no hardware or driver required** |
| `sim` | C-level hardware simulator (mocks the PicoScope C driver) |
| `scpi` | External SCPI signal generator support |
| `web` | Read-only web server via MJPEG streaming |

| Target | Command |
|--------|---------|
| Demo mode (no driver needed) | `go build -tags=demo -o fynescope .` |
| C-level simulator | `go build -tags=sim -o fynescope .` |
| Full build with SCPI and hardware support | `go build -tags=scpi -o fynescope .` |
| Embed version and build date | `go build -ldflags="-X main.GitUUID=$(git rev-parse --short HEAD) -X main.BuildDate=$(date +%Y-%m-%d)" -o fynescope .` |

### 6. Run

| Mode | Command |
|------|---------|
| Auto-detect hardware | `./fynescope` |
| Demo mode | `./fynescope -demo` |

### 7. Run Tests

```bash
go test -v ./...
```

---

## Usage

### Command-Line Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-demo` | `false` | Run in pure-Go demo mode (no hardware required) |
| `-sim` | `false` | Run in C-level simulator mode |
| `-screensize` | `1920x1080` | Set the screen size scaling (e.g., `1920x1080`, `1366x768`) |
| `-chcount=N` | `2` | Number of channels to simulate (demo only, 1–4) |
| `-extgen` | `false` | Enable external SCPI signal generator tab (requires `scpi` build tag) |
| `-gif` | `false` | Enable GIF recording button on the toolbar |
| `-ff-auto-range` | `false` | Enable auto-ranging during f(f) Bode plot sweeps |
| `-webport` | `0` | Start a web server on the specified port (requires `web` build tag) |
| `-webauth` / `-webauth-view` | — | HTTP Basic Auth credentials (e.g., `admin:secret`) |
| `-about` | — | Print version, build date, and license info, then exit |

### UI Scaling

Adjust the scale of the entire application (fonts, icons, padding) using the `FYNE_SCALE` environment variable:

| OS / Shell | Command |
|------------|---------|
| **Linux / macOS** | `FYNE_SCALE=1.5 ./fynescope` |
| **Windows (Command Prompt)** | `set FYNE_SCALE=1.5 && fynescope.exe` |

