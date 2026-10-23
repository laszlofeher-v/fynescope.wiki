# Remote GUI (TCP Client/Server)

`fynescope` supports a **network split-screen mode** where the oscilloscope hardware and GUI run on separate machines. The hardware-facing **server** (`fynescope-server`) runs on the machine physically connected to the PicoScope, while a lightweight **remote GUI client** (built with `-tags remote`) runs on any other machine — including headless or embedded systems — and renders the full oscilloscope interface over TCP.

This is distinct from the existing [Remote HTTPS REST API](Remote-API), which provides programmatic JSON/CSV access. The remote GUI mode gives a **full interactive UI** with live waveforms, all trigger modes, signal generator controls, and all other features — as if the hardware were local.

---

## Use Cases

- **Rack-mounted or embedded instruments**: The PicoScope is attached to a dedicated headless Linux machine (e.g. Raspberry Pi Zero 2 W, Raspberry Pi 4/5, NUC, rack server); an engineer runs the GUI from their desktop.
- **Remote lab access**: Access a scope in a lab network from a workstation or laptop without installing PicoScope drivers locally.
- **Thin-client setups**: A single scope server hosts the hardware; multiple operators (one at a time) connect with lightweight clients.
- **Driver isolation**: The server is the only binary that needs the PicoScope SDK (`libps2000a`, `libusb`). The client is CGo-free and builds with a plain `go build`.

---

## Architecture

```mermaid
graph LR
    subgraph Server Machine ["Server Machine (has PicoScope)"]
        HW["PicoScope Hardware\n(USB)"]
        SDK["libps2000a SDK"]
        Ctrl["control.PscDesc\n(State Machine Scheduler)"]
        NetSrv["netcontrol.Server\n(TCP Listener)"]

        HW --> SDK --> Ctrl --> NetSrv
    end

    TCP["TCP Socket\n(default :9876)"]

    subgraph Client Machine ["Client Machine (any OS)"]
        NetCli["netcontrol.Client\n(ScopeController)"]
        GUI["fynescope GUI\n(Fyne, full UI)"]

        NetCli --> GUI
    end

    NetSrv <--> TCP <--> NetCli
```

### Protocol

All communication uses **Go's `encoding/gob`** binary serialization over a persistent TCP connection, framed by a length-prefix.

- **Commands** flow client → server (fire-and-forget): `SetChannel`, `SetTrigger`, `SetGenerator`, `Stop`, `Shutdown`, etc.
- **Queries** flow client → server with a round-trip response: `GetInfo`, `MinMaxValues`, `ChannelRanges`, `IsDemo`, etc.
- **Telemetry** flows server → client continuously: acquired waveform buffers, ETS buffers, buffer resize notifications, status messages, and trigger state updates (`TriggerState`, reporting whether the capture was released by a hardware trigger or auto-trigger timeout).

Queries are correlated with atomic 64-bit request IDs so multiple in-flight RPCs can coexist safely. All types are pre-registered with the gob codec at init time (see `netcontrol/registration.go`).

---

## Building

### Server (hardware machine)

```bash
# From the fynescope source directory:
go build -o fynescope-server ./cmd/fynescope-server/
```

The server binary requires the PicoScope SDK to be installed (`libps2000a.so` on Linux, `ps2000a.dll` on Windows). It does **not** import `fyne` or the `gui` package, keeping it lightweight, fast to compile, and free of OpenGL or windowing dependencies.

#### Tested Platforms for `fynescope-server`

| Platform | Architecture | Status | Notes |
|---|---|---|---|
| **Raspberry Pi OS (Raspberry Pi Zero 2 W)** | **ARM64 (64-bit)** | **Tested** | Dedicated compact, low-power headless server attached directly to the PicoScope |
| Raspberry Pi OS (Raspberry Pi 4 / 5) | ARM64 (64-bit) | Tested | Headless server |
| Ubuntu 24.04 LTS (desktop / server) | x86-64 | Tested | Headless server |
| Windows 11 | x86-64 | Tested | Headless server |

> [!NOTE]
> The **Raspberry Pi Zero 2 W** is an explicitly tested 64-bit platform (`aarch64` / `arm64`) for `fynescope-server`. While running the full graphical Fyne desktop application on a Zero 2 W is constrained by its 512 MB RAM and GPU limits, `fynescope-server` is entirely headless: it consumes minimal memory and CPU, making the Zero 2 W an ideal, low-cost micro-appliance to interface directly with the PicoScope hardware over USB and serve waveforms over TCP/Wi-Fi.

### Remote GUI Client (display machine)

```bash
go build -tags remote -o fynescope-remote .
```

No PicoScope SDK is required. No CGo is invoked. The `-tags remote` flag replaces `main()` with the remote bootstrap that dials the server and injects a `netcontrol.Client` as the oscilloscope controller.

---

## Running

### 1. Start the server

```bash
# Real hardware (auto-selects first detected device):
./fynescope-server -port 9876

# Demo mode (no hardware needed — useful for testing):
./fynescope-server -port 9876 -demo

# With verbose logging:
./fynescope-server -port 9876 -loglevel info
```

The server prints its listening address on startup:

```
fynescope-server listening on [::]:9876
```

### 2. Connect with the remote client

```bash
# Connect to the server:
./fynescope-remote -server 192.168.1.10:9876

# With a non-default screen size:
./fynescope-remote -server 192.168.1.10:9876 -screensize 1366x768
```

The full GUI opens immediately with all panels, rasters, and controls active.

---

## CLI Flags

### `fynescope-server`

| Flag | Default | Description |
|---|---|---|
| `-port` | `9876` | TCP port to listen on |
| `-demo` | `false` | Use the built-in demo scope instead of real hardware |
| `-loglevel` | `warning` | Log verbosity: `debug`, `info`, `warning`, `error` |
| `-about` | — | Print version and exit |

### `fynescope-remote` (client)

| Flag | Required | Default | Description |
|---|---|---|---|
| `-server` | ✓ | — | `host:port` address of the `fynescope-server` |
| `-loglevel` | | `warning` | Log verbosity: `debug`, `info`, `warning`, `error` |
| `-screensize` | | `1920x1080` | Screen resolution hint: `1920x1080`, `1366x768`, `1280x720`, `1024x768` |

---

## Network Requirements

| Aspect | Detail |
|---|---|
| **Transport** | Plain TCP (no TLS). Run over a VPN or SSH tunnel for security on untrusted networks. |
| **Port** | Default `9876`; configurable with `-port`. |
| **Bandwidth** | Depends on channel count and sample depth. Typical usage: **2–20 MB/s** during continuous acquisition. For low-bandwidth links, reduce the sample count with **Suggest Sample Count** in the UI. |
| **Latency** | UI remains responsive; telemetry is delivered asynchronously. Queries have a 10-second timeout. |
| **Firewall** | Open inbound TCP on the server's port. No special setup needed on the client side. |

---

## Securing the Connection

The TCP connection is **unencrypted** by default. For use over an untrusted network, wrap it in an SSH tunnel:

```bash
# On the client machine:
ssh -L 9876:localhost:9876 user@server-machine

# Then connect the client to the tunnel:
./fynescope-remote -server localhost:9876
```

Or use WireGuard / OpenVPN for a permanent secure overlay network.

---

## Feature Parity

The remote GUI client exposes the same feature set as the local GUI:

| Feature | Remote GUI | Notes |
|---|---|---|
| f(t) time-domain waveform | ✓ | Live buffer streaming |
| FFT / DFT spectrum | ✓ | Computed client-side from received buffers |
| f(f) Bode / frequency response | ✓ | Full sweep control |
| f(v) X-Y mode | ✓ | |
| MSO digital channels | ✓ | Digital buffers streamed alongside analog |
| ETS (Equivalent Time Sampling) | ✓ | ETS buffer streaming supported |
| All trigger modes | ✓ | Trigger config is sent to the hardware via the control layer |
| Signal generator / AWG | ✓ | Commands forwarded to hardware |
| Virtual channels | ✓ | Computed client-side |
| Protocol decoding (UART/SPI) | ✓ | Decoded client-side |
| Digital filters | ✓ | Applied client-side |
| Settings persistence | ✓ | Saved locally on the client as `scopesettings.yaml` |
| Web server / voice control | ✗ | Not available in remote build (use local build on the server) |
| Remote HTTPS REST API | ✗ | Not available in remote build |
| Screenshot save | ✓ | Captures the client-side window |
| GIF recording | ✓ | Captures the client-side window |

---

## Implementation Notes

### `netcontrol` Package

The `netcontrol` package (`netcontrol/`) contains the full TCP client/server implementation:

| File | Role |
|---|---|
| `protocol.go` | Message types: `CommandMessage`, `ServerMessage` (telemetry), `ResponseMessage` |
| `registration.go` | Registers all payload types with the gob codec at `init()` |
| `server.go` | `Server` struct — accepts connections, decodes commands, invokes the local `ScopeController`, pushes telemetry |
| `client.go` | `Client` struct — implements `control.ScopeController`, encodes commands, handles async telemetry dispatch |
| `server_test.go` | Integration tests for the server |
| `client_test.go` | Integration tests for the client (58 tests) |

### `control.ScopeController` Interface

The remote GUI works because both the local `control.PscDesc` (hardware controller) and the remote `netcontrol.Client` implement the same `control.ScopeController` interface defined in `control/interface.go`. The `gui` package only ever calls the interface — it is unaware of whether the hardware is local or remote.

### Build Tag Mechanics

```mermaid
flowchart LR
    Tags{Build Tags} -- "none / default" --> Local["main_local.go (local main)\n+ main.go helpers\n+ hardware drivers"]
    Tags -- "-tags remote" --> Remote["setup_remote.go (remote main)\n+ main.go helpers\n(no drivers, no CGo)"]
    Tags -- "server binary" --> Server["cmd/fynescope-server/main.go\n+ hardware drivers\n(no Fyne, no gui)"]
```

| File | Build condition | Purpose |
|---|---|---|
| `main_local.go` | `!remote` | Local GUI `main()` — existing startup flow |
| `setup_local.go` | `!remote` | Empty stub |
| `setup_remote.go` | `remote` | Remote GUI `main()` — dials server, calls `MenuWithController` |
| `cmd/fynescope-server/main.go` | *(separate package)* | Headless server binary |

### `gui.MenuWithController`

`gui.ScpDesc` exposes a `MenuWithController(ctrl control.ScopeController, cfg, fileName)` method that accepts any `ScopeController` implementation — including `netcontrol.Client`. Internally this calls the same `menuInit()` path as the standard `Menu(con, cfg, fileName)` method, ensuring full feature parity.

---

## Troubleshooting

**`error: -server flag is required`**  
You forgot to pass `-server host:port` to `fynescope-remote`.

**`failed to connect to server`**  
- Check that `fynescope-server` is running and listening on the expected port.
- Verify the host/IP address and that the firewall allows the connection.
- Try `telnet server-ip 9876` or `nc -zv server-ip 9876` to test connectivity.

**GUI opens but shows no waveforms**  
- The server may not have started acquisition yet. Click **Run** in the GUI.
- Check the server logs for errors (`-loglevel info`).

**High latency / dropped frames**  
- Check network bandwidth between server and client.
- Ensure no other heavy traffic is sharing the link.

**`gob: type not registered`**  
This indicates a version mismatch between the server and client binaries. Rebuild both from the same source revision.

---

## See Also

- **[Program Structure](Program-Structure)** — Architecture overview including the `control.ScopeController` interface and the scheduler state machine.
- **[Remote API](Remote-API)** — The HTTPS REST API, an alternative for programmatic access from scripts and third-party tools.
- **[Getting Started](Getting-Started)** — Build prerequisites, driver installation, and the full CLI flag reference.
- **[Demo Mode](Demo-Mode)** — Test the full feature set (including the server/client split) without physical hardware using `-demo`.
