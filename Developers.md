How Helm is built, tested and changed. The design itself lives in the
repo's [`.docs`](https://github.com/heimdall-suite/heimdall-helm/tree/main/.docs)
folder, next to the code and reviewed with it; this page points into it.

## The stack

C on STM32 with ST's HAL (`framework = stm32cube` in PlatformIO, no
Arduino) and FreeRTOS, vendored under `vendor/freertos-kernel`. One code
base for every board:

| Folder | What's in it |
|---|---|
| `boards/<board>/` | Everything about one board: clock, pins, which features it has (`board_features.h`). Board facts go here, never `#if` per chip in shared code |
| `lib/` | Drivers by chip or protocol, and the hardware-independent logic, shared by every board. [`lib/README.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/lib/README.md) explains the split |
| `src/main.c` | The one place every board starts its modules from |
| `tests/` | C tests that run on the PC |

## Build, test, check

```
pio run -e nexus_xr              # one board; also matek_h743, afroflight32
python scripts/run_tests.py      # the PC tests (gcc)
python scripts/ci_check.py       # everything CI runs: tests, all builds, size and stack limits
```

CI runs `ci_check.py`'s checks on every pull request: the builds, RAM
and flash ceilings per board, and stack limits per function and per
task. Details: [`.docs/ci.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/ci.md).

## Design docs

| Doc | Covers |
|---|---|
| [Architecture overview](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/README.md) | The chains and where each is described |
| [Module architecture](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/module-architecture.md) | Tasks, priorities, queues, the supervisor and watchdog |
| [Receiver to servo](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/receiver-to-servo.md) | Input, mapping, failsafe, outputs, servo driver |
| [Ports](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/ports.md) | How subsystems claim serial and I2C ports |
| [Sensors](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/sensors.md) | Sensor drivers, IMU axes and calibration |
| [Control loops](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/control-loops.md) | Pitch, attitude, what's next |
| [Telemetry](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/telemetry.md) | The telemetry table, S.Port and CRSF |
| [Radio config](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/architecture/radio-config.md) | Settings from the radio (design) |
| [CLI](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/cli.md) | Every command, the `cfg` interface the configurator uses, adding a command |
| [Hardware](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/hardware.md) | The boards, feature matrix, bring-up notes |

## How work is done here

- **Every change starts from an issue** and goes in through a pull
  request; the owner merges. A pull request is a draft until the work is
  finished.
- **Update a branch by merging `main` into it**, not by rebasing. No
  force-pushes.
- **Tested on hardware, or it isn't done.** An issue stays open after
  its code is merged until it has been checked on a real board. The
  badges in the README say which: green is checked on hardware, yellow
  is merged but not yet checked, blue is planned.
- **Say "supported, not yet tested"** for something that should work
  but hasn't been tried, rather than claiming it works or doesn't.
- **Settings are per boat, not compiled in.** Which channel drives what,
  and which port a receiver is on, are [[Settings]], never constants.
- **Follow-up work in another suite repo** (the configurator, for
  example) gets its own issue there straight away.

AI coding agents working in this repo have their own notes:
[`.agents/AGENTS.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.agents/AGENTS.md)
and [`CLAUDE.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/CLAUDE.md).
