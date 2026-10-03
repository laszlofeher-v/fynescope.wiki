# Testing and Debugging

`fynescope` includes a comprehensive automated test suite, CPU profiling tools, verbosity logging flags, and an automated UI fuzz testing engine to verify stability across diverse operating systems and hardware configurations.

---

## Logging & Verbosity

Adjust application log verbosity at launch using the `-loglevel` command-line flag.
- **Available Levels**: `debug`, `info`, `warning`, `error` (default: `warning`).

```bash
./fynescope -loglevel=debug
```

*For developers, file-level debug filters can be toggled by adjusting the `debugOn` map in `main.go`.*

---

## CPU Profiling

To identify performance bottlenecks or analyze memory allocations, enable profiling via `-profile=true`:

```bash
# Launch with profiling enabled
./fynescope -demo -profile=true

# Analyze the generated profile using pprof
go tool pprof fynescope fynescope_0.prof
```

---

## Running Unit Tests

All unit tests run entirely using the built-in software simulator and mock drivers. Physical PicoScope hardware is **never required** to run tests.

```bash
# Run all unit tests across all packages
go test -tags=demo ./...

# Run tests with verbose output and coverage
go test -v -tags=demo -cover ./...
```

---

## Automated UI Fuzzing (Random Stress Testing)

The top-level `fynescope` package includes a randomized UI fuzzing engine (`Test0` and `Test1`) that simulates rapid, non-deterministic user interactions (clicks, drags, tab switches, scale adjustments, and window resizing) to uncover race conditions, memory leaks, and UI thread deadlocks.

### Dynamic Sleep-Time Calibration
To ensure predictable fuzz testing across diverse hardware (from resource-constrained Raspberry Pi SBCs to multi-core workstations), the fuzzer features **automatic benchmark calibration**:
- Prior to launching UI events, a baseline CPU performance benchmark measures host execution speed.
- The fuzzer dynamically scales event sleep intervals and synchronization delays to match host processing capabilities, preventing event queue overflow while maintaining maximum test throughput.

### Running the Fuzzer
To prevent accidental execution during standard continuous integration runs, the fuzzer requires the `FUZZER_COMMIT_ID` environment variable and an explicit timeout:

```bash
FUZZER_HOST=0.0.0.0 FUZZER_WEBPORT=8080 FUZZER_COMMIT_ID=$(git rev-parse HEAD) go test -v -tags=demo -run Test0 -timeout 105m
```

> [!NOTE]
> The test suite enforces a strict **minimum duration limit of 20 minutes** for fuzzer tests. If the `-timeout` flag is omitted or set to less than 20 minutes, the test suite will safely skip the long-running fuzzer and execute only the deterministic tests.

### Fuzzer Artifacts & Status Server
- **Live Status Server**: During execution, the fuzzer runs an embedded HTTP status server. You can monitor elapsed time, remaining duration, total events dispatched, and error count by navigating to `http://localhost:8080` (or your configured `FUZZER_HOST` and `FUZZER_WEBPORT`) in your web browser.
- **Automated Tarball Reports**: When the fuzzer finishes (or encounters an assertion failure), the run log, active YAML settings, and environment metadata are automatically bundled into a compressed archive:
  ```text
  fuzzer_report_YYYYMMDDHHMM.tar.gz
  ```

### Using the `runtest` Scripts on Windows

The `runtest.ps1` (PowerShell) and `runtest.bat` (Windows Batch) scripts are helper utilities designed to simplify running the UI fuzzer (`Test0`) with predefined environment variables and build tags. These scripts configure the Go build tags depending on whether you run them in `sim` or `demo` mode.

#### `runtest.ps1` (PowerShell)

**Syntax:**
```powershell
.\runtest.ps1 [[-Mode] <String>] [[-SimName] <String>] [[-ExtraArgs] <String[]>]
```

**Parameters:**
* **`-Mode`** (Optional): The testing mode. Determines the Go build tags used.
  * `"sim"`: Uses tags `sim,web`
  * *Default / Any other value*: Uses tags `demo,web` (e.g., `"demo"`)
* **`-SimName`** (Optional): Sets the `FUZZER_SIM_NAME` environment variable.
* **`-ExtraArgs`** (Optional): Any additional arguments you want to pass directly to the `go test` command.

**Examples:**
```powershell
#### Run in default (demo) mode:
.\runtest.ps1

#### Run in simulation mode with a specific simulator name:
.\runtest.ps1 -Mode sim -SimName "my_simulator"

#### Pass extra arguments to go test (e.g., to run the race detector):
.\runtest.ps1 -Mode demo -SimName "" -race
```

#### `runtest.bat` (Windows Batch)

**Syntax:**
```cmd
runtest.bat [mode] [sim_name] [extra_arg1] [extra_arg2] ...
```

**Parameters:**
* **`[mode]`** (Optional): The testing mode. 
  * `sim`: Uses tags `sim,web`
  * *Default / Any other value*: Uses tags `demo,web`
* **`[sim_name]`** (Optional): Sets the `FUZZER_SIM_NAME` environment variable.
* **`[extra_args...]`**: Up to 7 additional arguments passed directly to the `go test` command.

**Examples:**
```cmd
#### Run in default (demo) mode:
runtest.bat

#### Run in simulation mode with a specific simulator name:
runtest.bat sim simulator
```

---

## Test Coverage by Package

| Package | Key Features Tested |
|---|---|
| `control/` | State machine scheduler, digital trigger monitoring, trigger condition qualification, sample count clamping, timing conversions, generator states |
| `control/scpi/` | SCPI command builder, response parsing, and error handling |
| `gui/` | Interactive panels, rasters (`f(t)`, `FFT`, `f(f)`, `f(v)`), digital MSO raster, digital port panel & threshold levels, Time Zoom logic, FIR/IIR filters, Bode sweeps |
| `gui/api_test.go` | HTTPS REST API endpoints, JSON serialization, CSV formatting, authorization schemes, and command execution |
| `demo/` | Multi-channel analog signal synthesis, digital port bitstream generation, noise models, RLC circuit simulation |
| `genericps/` | Hardware abstraction interface, enum conversions, device enumeration, and variant info handling |
| `settings/` | Persistent YAML configuration save/load, schema migration, and checksum validation |
| `disp7/` & `disp16` | 7-segment and 16-segment custom display widgets: digit hover, keyboard entry, mouse scroll incrementation |
| `checkcolorpick/` | Custom color-picker checkbox widget interaction and canvas rendering |
| `tastybutton/` | Custom button states (hover, pressed, disabled) and vector drawing |
| `selectscroll/` | Custom scrollable dropdown selector widget |
| `sliderscroll/` | Custom scrollable slider widget |
| `fynescope` / `main` | Top-level integration tests, flag parsing, and UI fuzzer |

---

## Manual Functional Testing

While unit tests and randomized fuzzing validate software contracts and concurrency resilience, interactive manual testing is essential for qualifying hardware analog front-ends, physical BNC integrity, trigger edge qualification, and visual measurement workflows.

For the complete test specification, step-by-step procedures (with preparation, run, and evaluation phases), and the execution sign-off matrix, see **[Manual Functional Testing](Manual-Functional-Testing)**.
