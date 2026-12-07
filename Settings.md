Every setting Helm has, from the firmware's own table
([`lib/params/params.c`](https://github.com/heimdall-suite/heimdall-helm/blob/main/lib/params/params.c)).
The board itself is the final word: `param list` shows the values, and
`cfg params` the full details as JSON.

**Live** applies at once; **reboot** needs a `reboot`. A value outside
the allowed range is refused, and nothing changes. `<N>` is the output
number, 0 to 7, counted from 0 ([[Boards]]).

## Set, then save

A change isn't kept until you save it
([#149](https://github.com/heimdall-suite/heimdall-helm/issues/149)):

- `param set <name> <value>` changes the value on the running board. A
  live setting takes effect at once; a reboot setting waits for the
  reboot. Either way it says "not saved yet".
- `param save` writes every unsaved change to the board's flash.
- `param revert` drops every unsaved change and reads back the saved
  values. Live settings snap back at once.
- `param status` says whether there are unsaved changes, as does the end
  of `param list`.
- `reboot` refuses while there are unsaved changes: save or revert
  first. A power cut loses them.

The changes are one set for the whole board, whoever made them: the
command line, the configurator or `imu calibrate`. A save from any of
them saves them all.

The configurator needs an update for this before it connects to this
firmware again
([configurator#19](https://github.com/heimdall-suite/heimdall-configurator/issues/19)).
Until then, use the command line.

## Receiver and telemetry

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `input.source` | the board's | none, direct, onboard | reboot | Where the receiver is: none, on a port, or built in |
| `input.port` | the board's | a port letter | reboot | The receiver's port |
| `input.protocol` | the board's | SBUS, CRSF | reboot | The receiver's protocol |
| `telemetry.source` | the board's | none, direct, onboard | reboot | S.Port telemetry on a port, or none |
| `telemetry.port` | the board's | a port letter | reboot | The S.Port port |
| `telemetry.protocol` | S.Port | S.Port | reboot | Only S.Port so far. CRSF telemetry goes back through the receiver and needs no setting |

Board defaults: see [[Boards]].

## Outputs

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `out<N>.src` | out0: CH1, out1: Pitch, out2-7: CH3-CH8 | off, CH1-CH16, Pitch | reboot | What drives the output |
| `out<N>.min` | 1000 µs | 500-2500 | live | Pulse at one end. Pitch-driven outputs only |
| `out<N>.center` | 1500 µs | 500-2500 | live | Pulse in the middle. Pitch-driven outputs only |
| `out<N>.max` | 2000 µs | 500-2500 | live | Pulse at the other end. Pitch-driven outputs only |
| `out<N>.reversed` | 0 | 0, 1 | live | Turn the direction round. Pitch-driven outputs only |
| `out<N>.fs` | hold | hold, no pulses, value | live | What the output does on signal loss |
| `out<N>.fs_value` | 1500 µs | 500-2500 | live | The pulse for `fs` = value. Set it before choosing value |
| `servo_rate` | 50 Hz | 50, 250, 333 Hz | reboot | Pulse rate for every output. Above 50 Hz: digital servos only |

`min` must stay at or below `center`, and `center` at or below `max`.

## Pitch

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `pitch.mode.ch` | CH9 | none, CH1-CH16 | reboot | The mode switch: low OFF, middle LIMIT, high ACTIVE. None: always OFF |
| `pitch.target.ch` | CH12 | none, CH1-CH16 | reboot | The target slider. None: Pitch has no value, and its output does its failsafe |

## IMU and attitude

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `imu.mount` | 0 | 0, 90, 180, 270 | reboot | The board's arrow, clockwise from the bow, in degrees |
| `imu.calibrated` | 0 | 0, 1 | reboot | Set by `imu calibrate`; `param save` keeps it |
| `imu.gyro.x` / `.y` / `.z` | 0 | -20000 to 20000 m°/s | reboot | Gyro bias, set by `imu calibrate` |
| `imu.level.pitch` / `.roll` | 0 | -3000 to 3000 (1/100 °) | reboot | How the board sits, set by `imu calibrate` |
| `att.tau` | 5000 ms | 100-60000 | live | How slowly the accelerometer corrects the gyro. Longer: steadier, slower to settle |
| `att.lowpass` | 40 Hz | 1-500 | live | Filter on the accelerometer, and on the turn rate the turn gate reads |
| `att.accel.full` | 100 mg | 0-2000 | live | The accelerometer counts fully while it reads within this of 1 g |
| `att.accel.zero` | 300 mg | 0-2000 | live | ...and not at all beyond this. Between the two, in proportion |
| `att.turn.full` | 5 °/s | 0-1000 | live | The accelerometer counts fully while turning slower than this |
| `att.turn.zero` | 30 °/s | 0-1000 | live | ...and not at all faster than this |

Leave the `imu.gyro.*` and `imu.level.*` values to `imu calibrate`. The
`att.*` values are starting points, not yet tuned on water.

## Battery

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `battery.input` | the first | the board's voltage inputs | live | Which voltage the radio shows as the battery. Nexus-XR: BEC, EXT-V, BUS |

## GPS and compass (Matek H743)

| Setting | Default | Allowed | Applies | Meaning |
|---|---|---|---|---|
| `gps.source` | direct | none, direct, onboard | reboot | GPS on a port, or none. No board has one built in |
| `gps.port` | C | a port letter | reboot | The GPS port. Only B and C work |
| `gps.protocol` | NMEA | NMEA | reboot | Only NMEA. `gps setup` configures a u-blox module for it |
| `mag.source` | direct | none, direct, onboard | reboot | Compass on the external I2C port, or none |
| `mag.port` | H | a port letter | reboot | The compass port. Only H works |
| `mag.protocol` | IST8310 | IST8310 | reboot | The compass chip |

## Hidden

`test_counter` and `input_mode` are left over from development
(`input_mode` was replaced by `input.protocol`). The configurator hides
them.
