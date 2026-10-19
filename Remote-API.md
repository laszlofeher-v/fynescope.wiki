# Remote HTTPS REST API

`fynescope` includes a built-in, secure HTTPS REST API server. This allows external scripts, automated test benches, lab automation frameworks (Python, MATLAB, LabVIEW), and web dashboards to monitor oscilloscope status, extract waveforms, adjust settings, and execute commands programmatically.

---

## Starting the API Server

Enable the REST API server by supplying the `-apiport` command-line flag:

```bash
# Start API on port 8443 in demo mode
./fynescope -demo -apiport=8443

# Start with real hardware and authentication
./fynescope -apiport=8443 -apiauth=admin:secret123 -apiauth-view=viewer:readonly
```

### Command-Line Options

| Flag | Format | Description |
|---|---|---|
| `-apiport` | `PORT` | TCP port for HTTPS server (e.g. `8443`). Set to `0` to disable (default). |
| `-apiauth` | `user:pass` | HTTP Basic Auth credentials for full read/write access. |
| `-apiauth-view` | `user:pass` | HTTP Basic Auth credentials for read-only access (GET endpoints only). |

### Security & TLS Certificates
The REST API enforces **HTTPS**. Upon startup, Fynescope automatically generates an ephemeral self-signed ECDSA TLS certificate in memory. 
When making requests with clients like `curl` or Python's `requests`, disable strict certificate verification for local development (e.g., `curl -k` or `verify=False`), or configure your client to trust the certificate.

---

## Endpoint Catalog

A machine-readable directory of all endpoints can be queried at any time by calling:
```http
GET /api/help
```

### Overview Table

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/help` | Returns JSON directory of all supported endpoints |
| `GET` | `/api/status` | Returns current run state (`running`), sampling interval, and active settings |
| `GET` | `/api/info` | Returns hardware metadata, model, variant, channel count, MSO status |
| `GET` | `/api/settings` | Returns the entire application settings JSON structure |
| `POST` | `/api/settings` | Deep-merges JSON payload into application settings |
| `POST` | `/api/run` | Starts continuous waveform acquisition |
| `POST` | `/api/stop` | Stops waveform acquisition |
| `POST` | `/api/single` | Arms the oscilloscope for a single-shot acquisition |
| `POST` | `/api/autorange` | Triggers hardware auto-ranging across all active channels |
| `POST` | `/api/command` | Executes natural language or voice commands |
| `GET` | `/api/channels` | Lists all channels with configuration, ranges, and status |
| `GET` | `/api/channels/{id}` | Returns configuration for channel `A`, `B`, `C`, or `D` (or `0`–`3`) |
| `POST` | `/api/channels/{id}` | Updates channel parameters (enabled, range, coupling, invert) |
| `POST` | `/api/channels/{id}/enable` | Enables specified channel |
| `POST` | `/api/channels/{id}/disable` | Disables specified channel |
| `GET` | `/api/virtual_channels` | Lists all configured virtual channels with math expressions and ranges |
| `GET` | `/api/timebase` | Returns horizontal timebase, time/div, and sampling interval |
| `POST` | `/api/timebase` | Configures horizontal timebase (`time_div`, `time_unit`) |
| `GET` | `/api/trigger` | Returns current trigger source, mode, type, direction, threshold |
| `POST` | `/api/trigger` | Configures trigger parameters |
| `GET` | `/api/waveform` | Returns latest acquired waveform samples in mV for all channels |
| `GET` | `/api/waveform/{id}` | Returns waveform samples for specific channel |
| `GET` | `/api/measurements` | Calculates Vpp, Vmin, Vmax, Vmean, Vrms, Frequency, and Period |
| `GET` | `/api/screenshot` | Captures current application GUI window |

---

## Detailed Endpoint Specifications

### 1. System & Hardware

#### `GET /api/status`
Returns high-level status and acquisition state.
```json
{
  "status": "ok",
  "running": true,
  "channel_count": 2,
  "is_mso": false,
  "max_value": 32767,
  "min_value": -32767,
  "time_div": 100,
  "time_unit": 3,
  "time_unit_str": "us",
  "ext_gen_enabled": false
}
```

#### `GET /api/info`
Returns device model, variant, serial number, and firmware/driver metadata.

---

### 2. Acquisition & Control

#### `POST /api/run`
Starts continuous acquisition.
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/run
```

#### `POST /api/stop`
Stops acquisition.
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/stop
```

#### `POST /api/single`
Arms single-shot acquisition. Acquisition automatically stops once a single trigger event is captured.

#### `POST /api/command`
Executes natural language or voice command strings. Accepts JSON payload `{"command": "..."}` or plain text body.
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/command   -H "Content-Type: application/json"   -d '{"command": "AC channel A"}'
```

---

### 3. Channels & Configuration

#### `GET /api/virtual_channels`
Returns an array describing all configured virtual channels and their math formulas.

- **Access**: View or Admin
- **Response**: `200 OK`
```json
[
  {
    "index": 0,
    "name": "Diff",
    "expression": "chA - chB",
    "enabled": true,
    "invert": false,
    "range": "1V",
    "range_mv": 1000
  }
]
```

#### `GET /api/channels`
Returns an array of all available channels and their current settings:
```json
[
  {
    "id": "A",
    "index": 0,
    "enabled": true,
    "range": "5V",
    "range_mv": 5000,
    "coupling": "DC",
    "invert": false,
    "display_v_offset": 0,
    "trigger_source": true
  },
  {
    "id": "B",
    "index": 1,
    "enabled": false,
    "range": "1V",
    "range_mv": 1000,
    "coupling": "AC",
    "invert": false,
    "display_v_offset": 0,
    "trigger_source": false
  }
]
```

#### `POST /api/channels/{id}`
Updates channel configuration. You can specify any subset of fields:
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/channels/A   -H "Content-Type: application/json"   -d '{"enabled": true, "coupling": "AC", "range": "2V", "invert": false}'
```

#### `POST /api/channels/{id}/enable` & `POST /api/channels/{id}/disable`
Convenience endpoints to toggle channel activation.

---

### 4. Horizontal Timebase

#### `GET /api/timebase`
```json
{
  "time_div": 500,
  "time_unit": 3,
  "time_unit_str": "us",
  "sample_interval_s": 1e-08
}
```

#### `POST /api/timebase`
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/timebase   -H "Content-Type: application/json"   -d '{"time_div": 200, "time_unit": "us"}'
```

---

### 5. Trigger Configuration

#### `GET /api/trigger`
```json
{
  "source": "A",
  "mode": "Auto",
  "direction": "Rising",
  "type": "Simple",
  "threshold_mv": 500.0,
  "hysteresis": 256
}
```

#### `POST /api/trigger`
```bash
curl -k -u admin:secret123 -X POST https://localhost:8443/api/trigger   -H "Content-Type: application/json"   -d '{"source": "A", "direction": "Falling", "threshold_mv": 1200.0}'
```

---

### 6. Waveform Data & Measurements

#### `GET /api/waveform` or `GET /api/waveform/{id}`
Extracts raw sampled voltage points (in mV) for the latest acquisition.
- **JSON format (default)**:
  ```bash
  curl -k -u admin:secret123 https://localhost:8443/api/waveform/A
  ```
  ```json
  {
    "channel": "A",
    "unit": "mV",
    "sample_count": 1024,
    "sample_interval_s": 1e-08,
    "data": [120.5, 125.2, 131.0, 128.4, ...]
  }
  ```
- **CSV format**: Append `?format=csv` to receive data as downloadable comma-separated values:
  ```bash
  curl -k -u admin:secret123 "https://localhost:8443/api/waveform/A?format=csv" -o channel_a.csv
  ```

#### `GET /api/measurements`
Returns calculated parametric measurements for all active channels:
```json
[
  {
    "channel": "A",
    "v_min": -2450.0,
    "v_max": 2510.0,
    "v_pp": 4960.0,
    "v_mean": 12.3,
    "v_rms": 1745.2,
    "frequency_hz": 100000.0,
    "period_s": 0.00001
  }
]
```

---

### 7. Screenshot Capture

#### `GET /api/screenshot`
Captures an immediate raster snapshot of the oscilloscope GUI.
- Supported query parameter: `?format=png` (default) or `?format=jpeg`.
```bash
curl -k -u admin:secret123 "https://localhost:8443/api/screenshot?format=png" -o scope_screen.png
```

---

## Automation Script Example (Python)

Here is a ready-to-use Python script demonstrating how to connect, configure channels, arm a single acquisition, and plot the extracted waveform using `matplotlib`:

```python
import requests
import matplotlib.pyplot as plt
import urllib3

# Suppress TLS warnings for self-signed certificates
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)

BASE_URL = "https://localhost:8443/api"
AUTH = ("admin", "secret123")  # Matches -apiauth

# 1. Check status
status = requests.get(f"{BASE_URL}/status", auth=AUTH, verify=False).json()
print(f"Scope Running: {status['running']}, Timebase: {status['time_div']} {status['time_unit_str']}/div")

# 2. Configure Channel A (2V range, DC coupling)
requests.post(
    f"{BASE_URL}/channels/A",
    auth=AUTH,
    verify=False,
    json={"enabled": True, "range": "2V", "coupling": "DC"}
)

# 3. Configure Trigger (Channel A, Rising Edge, 0 mV threshold)
requests.post(
    f"{BASE_URL}/trigger",
    auth=AUTH,
    verify=False,
    json={"source": "A", "direction": "Rising", "threshold_mv": 0.0}
)

# 4. Fetch latest waveform
wf = requests.get(f"{BASE_URL}/waveform/A", auth=AUTH, verify=False).json()
dt = wf["sample_interval_s"]
voltages = [v / 1000.0 for v in wf["data"]]  # Convert mV to Volts
time_axis = [i * dt for i in range(len(voltages))]

# 5. Fetch measurements
meas = requests.get(f"{BASE_URL}/measurements", auth=AUTH, verify=False).json()
print("Measurements:", meas)

# 6. Plot waveform
plt.figure(figsize=(10, 5))
plt.plot(time_axis, voltages, label="Channel A", color="gold")
plt.xlabel("Time (s)")
plt.ylabel("Voltage (V)")
plt.title("Fynescope Waveform Capture via REST API")
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.show()
```
