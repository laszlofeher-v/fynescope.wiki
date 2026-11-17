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
# Run all unit tests across all packages (uses demo mode for top-level tests)
go test ./...

# Explicitly run with demo tag and verbose coverage
go test -v -tags=demo -cover ./...

# Run top-level smoke, GUI, and functional tests against the simulated 2207BMSO scope
go test -tags="sim,web" -v -run "TestSmoke|TestGui|TestFunctional" -sim=2207BMSO .
```

---

## Automated UI Fuzzing (Random Stress Testing)

The top-level `fynescope` package includes a randomized UI fuzzing engine (`TestSimFuzzer`, `Test0`, and `Test1`) that simulates rapid, non-deterministic user interactions (clicks, drags, tab switches, scale adjustments, and window resizing) to uncover race conditions, memory leaks, and UI thread deadlocks.

- **`TestSimFuzzer`**: Runs the fuzzer using the PicoScope software simulator (`-tags="sim,web"`, defaulting to `-sim=2207BMSO`) and explicitly fails if built without `-tags=sim` or if demo mode is active.
- **`Test0` / `Test1`**: Run with `-sim` (default `2207BMSO`) when built with `-tags="sim,web"`, or in demo mode when built with `-tags="demo,web"`. `Test1` additionally enables the web MJPEG view server on port `8080` by default (overridable via `FUZZER_WEBPORT`).

### Dynamic Sleep-Time Calibration
To ensure predictable fuzz testing across diverse hardware (from resource-constrained Raspberry Pi SBCs to multi-core workstations), the fuzzer features **automatic benchmark calibration**:
- Prior to launching UI events, a baseline CPU performance benchmark measures host execution speed.
- The fuzzer dynamically scales event sleep intervals and synchronization delays to match host processing capabilities, preventing event queue overflow while maintaining maximum test throughput.

### Running the Fuzzer
By default, fuzzer tests skip short test runs (`-timeout` under **20 minutes** without an explicit duration flag) so standard `go test` runs remain fast:

```bash
# Run the simulated 2207BMSO fuzzer for ~105 minutes (default simulator: 2207BMSO)
go test -tags="sim,web" -v -run TestSimFuzzer -timeout 105m -sim=2207BMSO

# Run a shorter bounded sim fuzzer session using -fuzzduration (or -fuzztime / FUZZER_DURATION)
go test -tags="sim,web" -v -run TestSimFuzzer -sim=2207BMSO -fuzzduration=30s

# Run with the optional web stream and status server configured
FUZZER_HOST=0.0.0.0 FUZZER_PORT=20260 FUZZER_WEBPORT=8080 go test -tags="sim,web" -v -run TestSimFuzzer -timeout 105m -sim=2207BMSO

# Legacy demo-mode fuzzer run
go test -tags="demo,web" -v -run Test0 -timeout 105m
```

> [!NOTE]
> - `-sim=NAME` (default `2207BMSO`, also configurable via `FUZZER_SIM_NAME`) requires the `sim` build tag. If `-sim` fails to open under `-tags=sim`, the test fails rather than silently falling back to demo mode.
> - If `FUZZER_COMMIT_ID` is unset when running `go test` directly, the test automatically resolves `git rev-parse HEAD` (falling back to `"unknown"`).
> - To force execution shorter than the 20-minute `-timeout` threshold, pass `-fuzzduration=<duration>`, `-fuzztime=<duration>`, or set `FUZZER_DURATION=<duration>`.

### Fuzzer Artifacts & Status Server
- **Live Status & Web View**: During execution, the fuzzer runs an embedded HTTP status server on `FUZZER_HOST:FUZZER_PORT` (defaulting to `127.0.0.1` with an ephemeral port, or `0.0.0.0:20260` when launched via `runtest`) showing elapsed time, remaining duration, dispatched event count, and error count. When built with `web` and `FUZZER_WEBPORT` is set (or running `Test1`), live GUI capture is also served on that port (e.g. `http://localhost:8080`).
- **Automated Tarball Reports**: Fuzzer runs isolate settings into `scopesettings_fuzzer_<timestamp>.yaml` (preserving `scopesettings.yaml`). When the fuzzer finishes, the run log and fuzzer settings file are bundled into a compressed archive:
  ```text
  fuzzer_report_YYYYMMDDHHMM.tar.gz
  ```

### Using the `runtest` Scripts

The `runtest` (Linux/macOS), `runtest.ps1` (PowerShell), and `runtest.bat` (Windows Batch) helper scripts simplify launching the UI fuzzer with cache cleaning, `FUZZER_PORT=20260`, `FUZZER_HOST=0.0.0.0`, `FUZZER_WEBPORT=8080`, and `FUZZER_COMMIT_ID=$(git rev-parse HEAD)`.

All three scripts default to **`sim` mode (`-tags="sim,web"`) running `TestSimFuzzer -sim=2207BMSO`** with a `105m` timeout, and support switching back to `demo` mode (`-tags="demo,web"` running `Test0`) when `demo` is passed as the first argument.

#### `./runtest` (Linux / macOS)

```bash
# Default: sim mode (sim,web) running TestSimFuzzer with -sim=2207BMSO
./runtest

# Explicit simulated scope variant (e.g. 2407B) or short duration
./runtest sim 2407B
./runtest -fuzztime=30s

# Legacy demo mode (demo,web running Test0)
./runtest demo
```

#### `runtest.ps1` (PowerShell)

**Syntax:**
```powershell
.\runtest.ps1 [[-Mode] <String>] [[-SimName] <String>] [[-ExtraArgs] <String[]>]
```

**Parameters:**
* **`-Mode`** (Optional, default `"sim"`): The testing mode (`"sim"` uses `-tags="sim,web"` and runs `TestSimFuzzer`; `"demo"` uses `-tags="demo,web"` and runs `Test0`; any other non-flag value is treated as a simulator name).
* **`-SimName`** (Optional, default `"2207BMSO"`): Simulated scope name passed to `-sim` and `FUZZER_SIM_NAME` in `sim` mode.
* **`-ExtraArgs`** (Optional): Additional arguments passed directly to `go test` (e.g. `-fuzztime=30s`, `-race`).

**Examples:**
```powershell
# Run in default sim mode (TestSimFuzzer with -sim=2207BMSO):
.\runtest.ps1

# Run in simulation mode with another simulated scope:
.\runtest.ps1 -Mode sim -SimName "2407B"

# Pass extra arguments to go test (e.g. shorter duration or race detector):
.\runtest.ps1 -ExtraArgs @("-fuzzduration=30s")
.\runtest.ps1 -Mode demo -race
```

#### `runtest.bat` (Windows Batch)

**Syntax:**
```cmd
runtest.bat [mode_or_sim_name] [sim_name] [extra_arg1] [extra_arg2] ...
```

**Parameters:**
* **`[mode_or_sim_name]`** (Optional, default `sim` with `2207BMSO`):
  * `sim`: Uses tags `sim,web`, runs `TestSimFuzzer`, and uses `[sim_name]` (default `2207BMSO`).
  * `demo`: Uses tags `demo,web` and runs `Test0` in demo mode.
  * *Any other non-flag value*: Treated as the simulator name under `sim,web`.
* **`[sim_name]`** (Optional, default `2207BMSO` when `mode` is `sim`): Passed to `-sim` and `FUZZER_SIM_NAME`.
* **`[extra_args...]`**: Additional arguments passed directly to `go test`.

**Examples:**
```cmd
:: Run in default sim mode (TestSimFuzzer with -sim=2207BMSO):
runtest.bat

:: Run in simulation mode with another simulated scope:
runtest.bat sim 2407B

:: Run a shorter sim fuzzer pass or legacy demo mode:
runtest.bat -fuzztime=30s
runtest.bat demo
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
| `fynescope` / `main` | Top-level integration tests (`TestSmoke`, `TestGui`, `TestFunctional`), `-sim` flag parsing, and UI fuzzer (`TestSimFuzzer`, `Test0`, `Test1`) |

---

## Manual Functional Testing

While unit tests and randomized fuzzing validate software contracts and concurrency resilience, interactive manual testing is essential for qualifying hardware analog front-ends, physical BNC integrity, trigger edge qualification, and visual measurement workflows.

For the complete test specification, step-by-step procedures (with preparation, run, and evaluation phases), and the execution sign-off matrix, see **[Manual Functional Testing](Manual-Functional-Testing)**.
