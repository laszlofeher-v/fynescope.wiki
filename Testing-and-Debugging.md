# Testing and Debugging

`fynescope` includes built-in tools for debugging and performance analysis.

## Logging

Adjust the application's log verbosity using the `-loglevel` flag. Available levels: `debug`, `info`, `warning`, `error`. Default is `warning`.
```bash
./fynescope -loglevel=debug
```
*For developers, targeted debugging of specific source files can be enabled by modifying the `debugOn` map in `main.go`.*

## CPU Profiling

To analyze performance, enable CPU profiling using the `-profile` flag. This generates a `fynescope_0.prof` file:
```bash
./fynescope -profile=true
go tool pprof fynescope fynescope_0.prof
```

## Running Unit Tests

Unit tests are conducted strictly using the built-in software simulator (no hardware required).

Run all tests:
```bash
go test -tags=demo ./...
```

## Automated UI Fuzzing (Random Testing)

The top-level `fynescope` package tests include an automated UI fuzzer to ensure application stability by simulating rapid, randomized user interactions.

To run the automated UI test suite (e.g., `Test0`), you **must** provide the `FUZZER_COMMIT_ID` environment variable and specify an extended timeout (like `-timeout 105m`):
```bash
FUZZER_COMMIT_ID=$(git rev-parse HEAD) go test -v -tags=demo,testsw -run Test0 -timeout 105m
```

> [!NOTE]
> `Test0` and `Test1` are the specific fuzzer tests. The test suite enforces a strict **minimum time limit of 20 minutes** for the fuzzer. If you omit the timeout flag (Go defaults to 10 minutes) or provide a timeout of less than 20 minutes, the test suite will safely skip the long-running fuzzer and only run the faster deterministic tests.

During the fuzzing process, a secondary **Fuzzer Status** window will track progress (uptime, remaining time, event counts, intercepted error logs).

Upon completion, logs and active settings are saved to a timestamped log file and `.yaml` settings file, which are automatically compressed into a single tarball (`fuzzer_report_YYYYMMDDHHMM.tar.gz`) for easy debugging.

## Test Coverage by Package

| Package | What is tested |
|---|---|
| `control/` | Channel state machine, screen time and ETS timing, interpolation modes, stream mode transitions, built-in generator state |
| `control/scpi/` | SCPI command builder and parser |
| `gui/` | Modular graphical interface components (panels, drawers, tabs), time zoom logic, FIR/IIR digital filter application, frequency conversion helpers, Bode sweep raster logic |
| `demo/` | Simulator waveform generation, RLC filter simulation |
| `genericps/` | Generic PicoScope device interface and open/close lifecycle |
| `settings/` | Settings save/load, checksum validation |
| `disp7/` | 7-segment display widget: value setting, digit editing, keyboard/mouse/scroll interaction |
| `checkcolorpick/` | Color-picker checkbox widget interaction and rendering |
| `tastybutton/` | Custom button widget mouse states and rendering |
| `selectscroll/` | Scrollable selector widget option parsing and scrolling |
| `sliderscroll/` | Scrollable slider widget |
| `fynescope` / `main` | Top-level application integration smoke tests |
