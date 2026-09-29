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
| `multi` | Multiscope multi-instrument synchronization support |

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
| `multi` | Multiscope multi-instrument synchronization support |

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

## Building for Raspberry Pi (Linux)

Tested on Raspberry Pi OS (64-bit / Bookworm). Building natively on a Raspberry Pi 4 or 5 is recommended.

### 1. Prerequisites

**Go (1.27 or later):**  
Raspberry Pi OS default package repositories may provide an older Go release. It is recommended to install the official ARM64 binary:

```bash
# Check architecture (should be aarch64 / arm64)
uname -m

# Download and install Go for ARM64
wget https://go.dev/dl/go1.27.1.linux-arm64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.27.1.linux-arm64.tar.gz
export PATH=$PATH:/usr/local/go/bin
```

Add `export PATH=$PATH:/usr/local/go/bin` to your `~/.bashrc` or `~/.profile` to make it permanent.

**System libraries for Fyne and OpenGL:**  
Install the C compiler, pkg-config, OpenGL/Mesa development files, and X11/Wayland libraries:

```bash
sudo apt-get update && sudo apt-get install -y \
  gcc pkg-config git \
  libgl1-mesa-dev xorg-dev libxrandr-dev libxcursor-dev \
  libxinerama-dev libxi-dev libwayland-dev libxkbcommon-dev
```

**USB support** (required for PicoScope hardware and external SCPI generators):

```bash
sudo apt-get install -y libusb-1.0-0-dev
```

### 2. Install PicoScope Drivers (Hardware Mode)

> **Skip this step** if you only want to build in demo mode (`-tags=demo`).

1. Verify your OS architecture:
   ```bash
   dpkg --print-architecture
   ```
2. Visit the [Pico Technology Linux downloads page](https://www.picotech.com/downloads/linux) and download the matching `.deb` driver packages for your architecture (`arm64` or `armhf`), e.g., `libps2000a`.
3. Install the downloaded package:
   ```bash
   sudo dpkg -i <package-name>.deb
   sudo apt-get install -f
   ```

### 3. Clone and Download Dependencies

```bash
git clone https://github.com/laszlofeher-v/fynescope.git
cd fynescope
go mod tidy
```

### 4. Build

| Target | Command |
|--------|---------|
| Demo mode (no hardware/drivers required) | `go build -tags=demo -o fynescope .` |
| Hardware & SCPI generator support | `go build -tags=scpi -o fynescope .` |
| C-level simulator | `go build -tags=sim -o fynescope .` |
| Embed version and build date | `go build -ldflags="-X main.GitUUID=$(git rev-parse --short HEAD) -X main.BuildDate=$(date +%Y-%m-%d)" -o fynescope .` |

### 5. Running and Display Settings

Launch the binary inside an active desktop session (X11 or Wayland):

```bash
# Run demo mode
./fynescope -demo

# Run with connected PicoScope hardware
./fynescope
```

> **Touchscreen & Small Displays:** If running on a 7" or small LCD/touchscreen (e.g. 800×480 or 1024×600), scale the interface using the `FYNE_SCALE` environment variable and `-screensize` flag:
> ```bash
> FYNE_SCALE=0.8 ./fynescope -screensize=1024x600 -demo
> ```

### 6. Cross-Compiling from PC (Optional)

`fyne-cross` uses containers to package cross-compilers and target graphics libraries. It requires **Docker** or **Podman** installed and running on your host PC.

#### Step 1: Install and configure Docker

```bash
# Install Docker
sudo apt update
sudo apt install -y docker.io

# Enable and start the Docker service
sudo systemctl enable --now docker

# Add your user to the docker group so sudo is not required
sudo usermod -aG docker $USER

# Reload group membership in current shell
newgrp docker
```

*(On Windows or macOS, install and launch Docker Desktop or Podman Desktop instead).*

#### Step 2: Verify Docker access

Verify that Docker works without `sudo`:

```bash
docker ps
```

> **Note:** If you see `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`, ensure you have run `newgrp docker` or logged out and back in.

#### Step 3: Cross-compile with `fyne-cross`

```bash
# Install fyne-cross (once)
go install github.com/fyne-io/fyne-cross@latest

# Build for Raspberry Pi 64-bit (ARM64)
fyne-cross linux -arch=arm64 -tags=demo
```

If using Podman instead of Docker, specify `--engine=podman`:

```bash
fyne-cross linux -arch=arm64 -tags=demo --engine=podman
```

The compiled binary will be placed at:

```
fyne-cross/bin/linux-arm64/fynescope
```

#### Step 4: Copy to Raspberry Pi

Transfer the compiled binary to your Pi:

```bash
scp fyne-cross/bin/linux-arm64/fynescope pi@<pi-ip-address>:~/
```

> **Don't want to use Docker/containers?**  
> Simply build natively on the Raspberry Pi itself as described in steps 1–4 above. Native builds only require standard `apt` packages and `go build`, with no containers needed.

---

## Usage

### Command-Line Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-demo` | `false` | Run in pure-Go demo mode (no hardware or PicoSDK required) |
| `-sim` | `false` | Run in C-level mock driver simulator mode (requires `sim` build tag) |
| `-screensize=SIZE` | `1920x1080` | Set UI resolution layout: `1920x1080`, `1366x768`, `1280x720`, `1024x768` |
| `-chcount=N` | `2` | Number of analog channels to simulate in demo mode (1–4) |
| `-extgen` | `false` | Enable external SCPI signal generator tab (requires `scpi` build tag) |
| `-multi` | `false` | Enable Multiscope multi-instrument networking tab (requires `multi` build tag) |
| `-gif` | `false` | Enable animated GIF recording toolbar button |
| `-ff-auto-range` | `false` | Enable auto-ranging during f(f) Bode frequency sweeps |
| `-apiport=PORT` | `0` | Start remote HTTPS REST API server on specified port (0 to disable) |
| `-apiauth=USER:PASS` | — | HTTP Basic Auth credentials for full read-write REST API access |
| `-apiauth-view=USER:PASS` | — | HTTP Basic Auth credentials for read-only REST API access |
| `-webport=PORT` | `0` | Start live MJPEG streaming and voice control server (requires `web` tag) |
| `-webport-novoice=PORT` | `0` | Start stream-only web server without voice control (requires `web` tag) |
| `-webauth=USER:PASS` | — | HTTP Basic Auth credentials for full web access (voice + stream) |
| `-webauth-view=USER:PASS` | — | HTTP Basic Auth credentials for read-only stream access |
| `-loglevel=LEVEL` | `warning` | Logging verbosity: `debug`, `info`, `warning`, `error` |
| `-profile=true` | `false` | Enable CPU profiling (outputs `fynescope_0.prof`) |
| `-about` | — | Print version, build date, and license info, then exit |

### UI Scaling

Adjust the scale of the entire application (fonts, icons, padding) using the `FYNE_SCALE` environment variable:

| OS / Shell | Command |
|------------|---------|
| **Linux / macOS** | `FYNE_SCALE=1.5 ./fynescope` |
| **Windows (Command Prompt)** | `set FYNE_SCALE=1.5 && fynescope.exe` |

