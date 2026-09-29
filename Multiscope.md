# Multiscope (Multi-Instrument Synchronization)

The **Multiscope** feature enables multiple independent `fynescope` instances running on the same network to link together in a coordinated **Primary (Server) / Secondary (Client)** topology. 

With Multiscope, you can aggregate channels across multiple physical oscilloscopes (or simulated demo instances) into a single, centralized display. The primary scope coordinates acquisition start/stop, synchronizes the timebase, trigger settings, and channel parameters, and streams live waveforms from all connected client scopes to render them simultaneously on the central $f(t)$ time-domain raster.

---

## Key Highlights

- **Multi-Scope Channel Aggregation**: Display analog and digital channels from multiple oscilloscopes side-by-side on a single $f(t)$ display.
- **Coordinated Acquisition**: Starting or stopping acquisition on the Server automatically starts and stops acquisition across all connected Clients in lockstep.
- **One-Click Settings Synchronization**: Broadcast timebase (time/div, time units, trigger offset), trigger configuration (mode, type, edge/runt direction, threshold, hysteresis), and channel scales/coupling to all client scopes.
- **Common Trigger Enforcement**: Ensures all networked instruments operate against a unified trigger reference (either an analog channel such as `Ch A` or an MSO digital pin `D0`–`D15`).
- **Dedicated Remote Channels Manager**: A floating popup window allows independent toggling of remote channel visibility, trace color cycling, and vertical offset resets.
- **Direct Raster Manipulation**: Remote channel traces include interactive labels on the raster edge supporting mouse-drag and scroll-wheel vertical positioning.
- **Undockable UI Panel**: Detach the Multiscope control panel into a dedicated floating window or keep it docked in the main tab drawer.
- **Modular Build Integration**: Compiled optionally via the `multi` build tag and enabled at runtime with the `-multi` CLI flag, keeping standard builds lean.

---

## Architecture & Communication Flow

Multiscope establishes persistent TCP connections between a central **Server** instance and one or more **Client** instances. Communication uses framed, newline-delimited JSON messages (`\n`-terminated JSON payloads) for high performance and clean cross-platform interoperability.

```mermaid
graph TD
    subgraph ServerInstance ["Multiscope Server (Primary Scope)"]
        ServerGUI["Multiscope Panel (Server Mode)"]
        ServerRaster["f(t) Time-Domain Raster\n(Local + Remote Waveforms)"]
        RemoteWindow["Remote Channels Window\n(Colors, Offsets, Visibility)"]
        ServerTCP["TCP Listener (Default Port 50000)"]
    end

    subgraph ClientInstance1 ["Multiscope Client 1 (Secondary Scope)"]
        ClientTCP1["TCP Client Connection"]
        ClientScope1["Oscilloscope Hardware / Demo 1"]
        ClientSync1["Parameter & Trigger Sync"]
    end

    subgraph ClientInstance2 ["Multiscope Client 2 (Secondary Scope)"]
        ClientTCP2["TCP Client Connection"]
        ClientScope2["Oscilloscope Hardware / Demo 2"]
        ClientSync2["Parameter & Trigger Sync"]
    end

    ServerTCP <-->|"Handshake (ClientInfo)"| ClientTCP1
    ServerTCP <-->|"Handshake (ClientInfo)"| ClientTCP2

    ServerGUI -->|"SyncSettings (Timebase, Trigger, Channels)"| ServerTCP
    ServerTCP -->|"JSON Broadcast"| ClientTCP1
    ServerTCP -->|"JSON Broadcast"| ClientTCP2

    ServerGUI -->|"StartAcquisition / StopAcquisition"| ServerTCP
    ServerTCP -->|"Run/Stop Lockstep"| ClientTCP1
    ServerTCP -->|"Run/Stop Lockstep"| ClientTCP2

    ClientTCP1 -->|"RemoteChannelsAnnounce"| ServerTCP
    ClientTCP2 -->|"RemoteChannelsAnnounce"| ServerTCP

    ClientScope1 -->|"RemoteWaveform (Samples)"| ClientTCP1 --> ServerTCP
    ClientScope2 -->|"RemoteWaveform (Samples)"| ClientTCP2 --> ServerTCP

    ServerTCP --> ServerRaster
    ServerTCP --> RemoteWindow
```

### JSON Protocol Messages

All protocol packets are serialized as UTF-8 JSON terminated by a newline (`\n`):

| Message Type | Direction | Payload Description |
|---|---|---|
| `ClientInfo` | Client → Server | Sent immediately after TCP connection. Reports the client instrument's model or hardware identification string (e.g. `PicoScope 2206B MSO`, `Demo`). |
| `SyncSettings` | Server → Client | Broadcast when the user clicks **Sync Settings**. Contains the common trigger source, trigger mode, trigger direction/level/hysteresis, digital channel trigger direction, timebase time/div, time units, horizontal trigger offset, and per-channel vertical configurations. |
| `StartAcquisition` | Server → Client | Broadcast when the Server starts acquisition (`Run`). Prompts the client to announce active channels and invoke its local acquisition engine (`StartRunning`). |
| `StopAcquisition` | Server → Client | Broadcast when the Server pauses or stops acquisition (`Stop`). Client halts local data streaming (`StopRunning`). |
| `RemoteChannelsAnnounce` | Client → Server | Dispatched by the client upon acquisition start. Contains an array of enabled channel descriptors: channel index, name (`Ch A`, `Ch B`), voltage range string, coupling (`AC`/`DC`), 10× probe attenuation, hardware offset, inverted flag, and preferred RGB color. |
| `RemoteWaveform` | Client → Server | Streamed continuously during acquisition as fresh waveform frames are acquired. Carries the client ID, channel index, channel name, and the array of raw waveform sample floats (`[]float32`). |

> [!NOTE]
> When a client disconnects or its network connection drops, the server automatically purges that client's remote channels from memory and refreshes the raster display, preventing stale or disconnected traces from lingering on screen.

---

## Compiling and Enabling Multiscope

Multiscope support is guarded behind a Go build tag (`multi`) and an application command-line flag (`-multi`). This design isolates networking logic and ensures that standard binaries incur zero memory or binary-size overhead when multi-instrument networking is not required.

### 1. Building with Multiscope Support

To include the Multiscope feature in your build, supply the `multi` build tag:

```bash
# Build native binary with Multiscope enabled
go build -tags multi -o fynescope .

# Build with both Multiscope and Demo mode (useful for testing on any system)
go build -tags "multi,demo" -o fynescope .
```

For cross-compiling with `fyne-cross` (e.g., for Linux ARM64 or Raspberry Pi):

```bash
fyne-cross linux -arch=arm64 -tags=multi,demo
```

### 2. Launching with the `-multi` Flag

To display the Multiscope tab in the user interface, launch `fynescope` with the `-multi` flag:

```bash
# Launch with hardware connected
./fynescope -multi

# Launch in simulated demo mode with Multiscope enabled
./fynescope -demo -multi

# Specify custom screen layout if desired
./fynescope -multi -screensize 1920x1080
```

> [!TIP]
> If `fynescope` is compiled without `-tags multi`, or if launched without `-multi`, the Multiscope tab is omitted from the drawer and all multiscope functions safely default to no-ops.

---

## User Interface & Control Panels

When launched with `-multi`, the **Multi** tab appears in the main control tabs panel on the right side of the window.

### Undocking the Panel

Click the **Undock** button (with the full-screen view icon) at the top of the Multiscope panel to detach it into an independent, resizable floating window (`Multiscope`). 

- The floating window can be moved to a secondary monitor or repositioned alongside the main display.
- Closing the floating window automatically re-docks the panel back into the main control drawer without interrupting active server or client sessions.

```
+------------------------------------+
| [ Undock ]                         |
| Host IP(s): 192.168.1.120          |
+------------------------------------+
| [ Server ]  [ Client ]             |
+------------------------------------+
| (Context-sensitive view below)     |
+------------------------------------+
```

### Mode Selector

The top of the panel provides two mode buttons: **Server** and **Client**.
- Mode transitions are mutually exclusive and safely coordinated:
  - Switching to **Client** while the server is running automatically stops the server and closes client connections first.
  - Switching to **Server** while connected as a client disconnects from the remote server first.
- The active mode is highlighted in green, while the inactive mode is styled in orange.

---

## Server Mode (Primary Oscilloscope)

In Server mode, `fynescope` acts as the master coordinator and central visualization hub.

```
+------------------------------------+
| Host IP(s): 192.168.1.120          |
+------------------------------------+
| [ Server (Green) ]   [ Client ]    |
+------------------------------------+
| Server Port:                       |
| [ 5 0 0 0 0 ] (7-segment display)  |
|                                    |
| [ Start Server ]  [ Stop Server ]  |
| Status: (O) [Green / Red LED]      |
|                                    |
| [ Sync Settings ]                  |
| [ Remote Channels... ]             |
|                                    |
| Synced to 1 client(s) at 14:32:05  |
|                                    |
| Connected Clients:                 |
| 1. 192.168.1.145:52134             |
|    (Type: PicoScope 2206B MSO)     |
+------------------------------------+
```

### Controls and Indicators

1. **Host IP(s)**: Automatically detects and displays the machine's local non-loopback IPv4 network addresses, making it easy to know what IP to enter on client machines.
2. **Server Port**: Configurable 5-digit 7-segment display (`disp7`) to set the TCP listening port (default: `50000`, range 0–65535). Digits can be changed by clicking and typing, hovering and scrolling the mouse wheel, or using keyboard arrow keys.
3. **Start Server (Green)** / **Stop Server (Red)**: Starts or stops the TCP listening socket.
4. **Status LED**: Circular indicator displaying **Green** when the server is actively listening for incoming client connections and **Red** when stopped.
5. **Sync Settings**: Validates the common trigger condition and broadcasts the server's current timebase, trigger, and vertical channel configurations to all connected clients.
6. **Remote Channels...**: Opens or brings focus to the floating **Remote Channels** window.
7. **Status Label**: Displays real-time sync status and timestamp (e.g. `Synced to 2 client(s) at 15:04:05`).
8. **Connected Clients List**: Shows a live numbered list of connected client IP addresses and their reported oscilloscope model types.

---

## Client Mode (Secondary Oscilloscope)

In Client mode, `fynescope` connects to a remote Server, accepts synchronized configurations, and streams its acquired channel waveforms back to the Server.

```
+------------------------------------+
| Host IP(s): 192.168.1.145          |
+------------------------------------+
| [ Server ]   [ Client (Green) ]    |
+------------------------------------+
| Server IP:                         |
| [ 192.168.1.120                  ] |
|                                    |
| Server Port:                       |
| [ 5 0 0 0 0 ] (7-segment display)  |
|                                    |
| [ Connect ]   [ Disconnect ]       |
|                                    |
| Multiscope Sync:                   |
| Synced: Trig=Ch A, T/div=500 us    |
| (14:32:05)                         |
+------------------------------------+
```

### Controls and Indicators

1. **Server IP**: Text entry field to specify the IP address of the Multiscope Server machine.
2. **Server Port**: 5-digit 7-segment display to match the Server's configured port (default: `50000`).
3. **Connect (Green)**: Initiates a TCP connection to the specified Server IP and port. Upon connecting, the client automatically sends its `ClientInfo` handshake.
4. **Disconnect (Red)**: Closes the active TCP connection.
5. **Multiscope Sync Status**: Displays current connection status:
   - `Sync Status: Idle` (Initial state)
   - `Sync Status: Connected, Waiting for Settings` (Connection established, awaiting sync packet)
   - `Synced: Trig=<Src>, T/div=<Val> <Unit> (<Timestamp>)` (Successfully synced parameters)
   - `Sync Status: Connection Failed` or `Disconnected`

---

## Parameter Synchronization & Common Trigger

A key challenge when combining data from multiple physical oscilloscopes is ensuring that all instruments sample at compatible rates and trigger consistently. Multiscope automates this through its **Common Trigger** engine.

### Single-Source Trigger Validation

Before publishing settings, the Server verifies that **exactly one single trigger source** is active:
- **Analog Channel**: e.g., `Ch A`, `Ch B`, `Ch C`, or `Ch D`.
- **Digital MSO Channel**: e.g., `D0` through `D15`.

> [!WARNING]
> If no trigger source is selected, or if multiple conflicting trigger sources are simultaneously active, clicking **Sync Settings** will display an error dialog:  
> `no single source trigger selected (found N)`  
> Ensure exactly one analog channel checkbox has **Trig** enabled, or one digital pin has a directional condition set.

### Synchronized Parameters

When **Sync Settings** is executed, the server packages and transmits the following state to every client:

1. **Horizontal Timebase**:
   - Time per division (`TimeDiv`, e.g., `500`).
   - Time unit (`TimeUnit`, e.g., `ns`, `us`, `ms`, `s`).
   - Horizontal trigger time offset (`TriggerTimeOffset`).
   - Sampling rate and unit.
2. **Trigger Configuration**:
   - Trigger mode (`Auto`, `Repeat`, `Single`).
   - Trigger type (`Simple`, etc.).
   - Direction (Rising, Falling, Enter, Exit, Either, Positive Runt, Negative Runt).
   - Threshold voltage in millivolts (`TriggerMv`) and hysteresis band (`TriggerHysteresis`).
   - Digital pin index and transition direction (for MSO digital triggers).
3. **Analog Channel Parameters (per channel)**:
   - Enabled/disabled state.
   - Voltage range (`±10mV` up to `±20V`).
   - Coupling mode (`AC` or `DC`).
   - Probe attenuation (`10x`).
   - DC hardware offset voltage.
   - Inversion flag (`Inverted`).
   - Per-channel trigger settings.

When a client receives a `SyncSettings` message, it immediately applies all parameters to its local scope hardware registers, updates on-screen dropdowns and numeric displays, clears previous persistent display layers, and redraws its local rasters.

---

## Remote Channels Management

When connected clients start acquisition, they announce their active channels to the Server. The Server registers these channels and provides comprehensive controls via the **Remote Channels** window.

### Opening the Remote Channels Window

- Click the **Remote Channels...** button on the Server panel.
- The window also opens automatically whenever a newly connected client announces its channels.

```
+-------------------------------------------------------+
| Remote Channels                                   [X] |
+-------------------------------------------------------+
| [Color Box] Ch A (192.168.1.145:52134)                |
| Range: ±2V   |   Couple: DC                           |
| Offset: 0.00V |   Inverted: No                        |
| [X] Show on Raster     [Color]      [Reset V-Offset]  |
|-------------------------------------------------------|
| [Color Box] Ch B (192.168.1.145:52134)                |
| Range: ±500mV |   Couple: AC                          |
| Offset: 0.10V |   Inverted: Yes                       |
| [X] Show on Raster     [Color]      [Reset V-Offset]  |
+-------------------------------------------------------+
```

### Remote Channel Card Features

Each detected remote channel has an individual card displaying:
- **Channel Identifier & Origin**: Name and originating client IP address (e.g., `Ch A (192.168.1.145:52134)`).
- **Hardware Parameters**: Current voltage range, coupling, hardware offset, and inversion status.
- **Show on Raster Checkbox**: Toggle whether this remote channel is drawn on the Server's $f(t)$ raster. Disabling an unneeded remote trace hides it without disconnecting the client.
- **Color Cycling Button (`[Color]`)**: Cycles the trace color through a high-contrast palette:
  1. **Orange** (`#FFA500`)
  2. **Purple** (`#B450F0`)
  3. **Cyan** (`#00D2D2`)
  4. **Hot Pink** (`#FF69B4`)
  5. **Lime** (`#32CD32`)
  6. **Gold** (`#FFD700`)
- **Reset V-Offset Button**: Resets any interactive vertical screen offset applied to this remote channel back to zero (center of the raster).

---

## Interactive Raster Controls for Remote Channels

Remote channel traces integrate seamlessly into the primary $f(t)$ raster:

1. **Unified Overlay**: Remote waveforms are rendered directly on the oscilloscope grid along with local channels using their assigned palette colors.
2. **Interactive Channel Labels**: Each active remote channel receives an on-screen channel label widget on the left or right edge of the raster.
3. **Vertical Drag & Scroll Positioning**:
   - Click and drag vertically on a remote channel's on-screen label to move its waveform up or down.
   - Hover over the remote label and scroll the mouse wheel to nudge the vertical position.
4. **Independent Display Offset**: The visual vertical shift on the server raster is purely a display adjustment—it does not alter the client's underlying hardware DC offset.

---

## Step-by-Step Setup Guide

### Example: Synchronizing Two Oscilloscopes Across a LAN

Follow these steps to configure two scopes (or two demo instances) in a synchronized Multiscope setup:

#### Step 1: Start the Multiscope Server (Scope 1)

1. Launch `fynescope` on Machine 1:
   ```bash
   ./fynescope -multi
   ```
2. In the right-hand drawer, select the **Multi** tab.
3. Verify that **Server** mode is selected (green).
4. Note the displayed **Host IP(s)** (e.g. `192.168.1.100`).
5. Ensure the desired **Server Port** is set (default: `50000`).
6. Click **Start Server**. The status indicator turns **Green**.

#### Step 2: Connect the Multiscope Client (Scope 2)

1. Launch `fynescope` on Machine 2:
   ```bash
   ./fynescope -multi
   ```
2. Select the **Multi** tab.
3. Click the **Client** button to switch to Client mode.
4. In the **Server IP** field, enter the Server's IP address (e.g. `192.168.1.100`).
5. Ensure the **Server Port** matches the Server (e.g. `50000`).
6. Click **Connect**.
7. The Server's **Connected Clients** list will immediately display Machine 2's IP and scope type. The Client's status will show `Sync Status: Connected, Waiting for Settings`.

#### Step 3: Synchronize Scope Parameters

1. On the **Server** (Scope 1), configure your desired timebase (e.g., `1 ms/div`), horizontal trigger offset, and vertical scales.
2. Ensure a valid single trigger source is selected (e.g., check **Trig** on `Ch A`).
3. Click **Sync Settings** in the Multiscope panel.
4. Scope 2 immediately updates its timebase, trigger mode, and vertical scales to match Scope 1.

#### Step 4: Run Synchronized Acquisition

1. On the **Server**, click the main toolbar **Run** icon (Play button).
2. The Server broadcasts `StartAcquisition`. Scope 2 begins capturing and announces its active channels.
3. The **Remote Channels** window opens on Scope 1 showing Scope 2's channels.
4. Live waveforms from Scope 2 appear on Scope 1's $f(t)$ raster alongside Scope 1's local channels.
5. Clicking **Stop** (Pause button) on the Server halts acquisition on both instruments simultaneously.

---

## Testing Multiscope Locally in Demo Mode

You can test and demonstrate the entire Multiscope workflow on a single computer without any physical hardware using the built-in demo simulator.

Open two separate terminal windows:

```bash
# Terminal 1: Start Server instance in demo mode
./fynescope -demo -multi -screensize 1280x720

# Terminal 2: Start Client instance in demo mode
./fynescope -demo -multi -screensize 1280x720
```

1. On **Instance 1**, start the Server on port `50000`.
2. On **Instance 2**, switch to Client mode, enter `127.0.0.1` as the Server IP, and click **Connect**.
3. On **Instance 1**, click **Sync Settings**, then click **Run**.
4. Observe the simulated channels from Instance 2 appearing in real time on Instance 1's raster.

---

## Settings Persistence

Multiscope settings are automatically persisted to the application configuration file (`scopesettings.yaml`) in the user's configuration directory under the `multiscope:` section:

```yaml
multiscope:
  mode: Server
  serverport: 50000
  clientport: 50000
  clientip: "192.168.1.100"
  commontrigger: "Ch A"
```

Upon launching `fynescope`, previously configured ports, server IP addresses, and mode choices are automatically restored.

---

## Comparison: Multiscope vs. Remote GUI vs. REST API

`fynescope` offers three distinct network capabilities tailored for different use cases:

| Feature | [Multiscope](Multiscope) | [Remote GUI](Remote-GUI) | [Remote REST API](Remote-API) |
|---|---|---|---|
| **Primary Goal** | Multi-instrument synchronization & channel aggregation | Headless remote hardware operation | Programmatic automation & scripting |
| **Topology** | Peer-to-Peer / Master-Worker (Multiple active UIs) | Client-Server (One headless server + One remote GUI) | Client-Server (Headless or GUI scope + HTTP client) |
| **Protocol** | JSON over TCP (`\n`-delimited) | Go `encoding/gob` RPC over TCP | HTTPS REST (JSON & CSV endpoints) |
| **Hardware Required** | Independent scope hardware (or demo) on each machine | Physical PicoScope only on the server machine | Physical PicoScope (or demo) on host machine |
| **Display Mode** | Combines local and remote traces on one primary $f(t)$ raster | Full interactive Fyne GUI running remotely | Headless; query data or fetch PNG screenshots |
| **Build Requirement** | `-tags multi` and runtime `-multi` flag | `-tags remote` (client) / `cmd/fynescope-server` (server) | `-apiport` flag (compiled into standard build) |
| **Typical Use Case** | Expanding channel count (e.g. 2 scopes = 4 analog + 32 digital channels) | Operating a rackmount scope in a lab from an office PC | CI/CD test automation, Python Jupyter notebooks, data logging |
