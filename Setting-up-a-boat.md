The order below goes from the receiver to the servos. Settings are
changed with `param set <name> <value>` on the command line, or in the
[configurator](https://github.com/heimdall-suite/heimdall-configurator).
Every setting is listed in [[Settings]].

**Two things about changing settings:**
- Some settings apply at once (**live**), others only after a restart
  (**reboot**): type `reboot`. `param set` says which.
- Today a change is saved to the board's flash at once. That is going to
  change: every change will wait until you save, and a restart without
  saving brings back the old values
  ([#76](https://github.com/heimdall-suite/heimdall-helm/issues/76)).

> **Rule: never change settings while driving.** Helm doesn't stop you;
> it's up to you.

## 1. Receiver

The defaults fit how each board is normally wired ([[Boards]]), so
usually there's nothing to do. Otherwise:

| Setting | Meaning |
|---|---|
| `input.protocol` | SBUS or CRSF |
| `input.port` | The port it's wired to (a letter) |
| `input.source` | `direct` (a receiver on a port), `onboard` (the Nexus-XR's own), or `none` |

All three need a `reboot`. Check with `diag rx`: `status=OK` and the
channel values move with the sticks.

## 2. Outputs: what drives each servo

Each output has a source, `out<N>.src`:

- `CH1` to `CH16`: the output follows that receiver channel as it is
  (passthrough).
- `Pitch`: the output is driven by Helm's Pitch function (below).
- `off`: no pulses.

Defaults: `out0` follows CH1, `out1` is Pitch, and the rest follow
CH3, CH4, and so on. Needs a `reboot`.

For a passthrough output, set the servo's travel and direction **in the
radio**, as usual. Helm doesn't change a passthrough channel.

## 3. Pitch

Pitch is meant for a trim tab or a drive's trim. Two channels feed it:

| Setting | Default | Meaning |
|---|---|---|
| `pitch.mode.ch` | CH9 | A 3-position switch: low **OFF**, middle **LIMIT**, high **ACTIVE** |
| `pitch.target.ch` | CH12 | A slider or knob: the target |

Today Pitch passes the target straight to its output in every mode: the
control loop itself isn't built yet
([#50](https://github.com/heimdall-suite/heimdall-helm/issues/50)). The
radio shows the mode and target as the flight mode (for example
`LIMIT 7.0`) when telemetry works.

## 4. Servo travel for Pitch: trim

For an output driven by Pitch (not a passthrough one), Helm sets the
travel:

| Setting | Default | Meaning |
|---|---|---|
| `out<N>.min` | 1000 µs | The pulse at one end |
| `out<N>.center` | 1500 µs | The pulse in the middle |
| `out<N>.max` | 2000 µs | The pulse at the other end |
| `out<N>.reversed` | 0 | 1 turns the direction round |

All live, between 500 and 2500 µs, and `min ≤ center ≤ max`. To move a
whole range past its old values, change them in the right order (raise
`max` before `center`). Set `min` and `max` to what the linkage can
really travel; the 500 to 2500 µs limits only protect the electronics.

## 5. Failsafe: what each output does on signal loss

Per output, live:

| `out<N>.fs` | On signal loss the output... |
|---|---|
| `hold` (default) | keeps its last position |
| `no pulses` | stops sending pulses |
| `value` | goes to `out<N>.fs_value` (µs) |

> **The throttle must be `value`, set to idle.** A throttle servo with no
> pulses stays where it is, so `no pulses` isn't safe for it. Set
> `fs_value` first: it starts at 1500, about half throttle.

Test it: switch the radio off, and watch the outputs with
`diag pipeline` or the servos themselves.

## 6. Servo rate

`servo_rate`: 50 Hz (default), 250 Hz or 333 Hz, for every output,
reboot. Above 50 Hz is for digital servos only: analog servos can
overheat.

## 7. IMU: which way the board sits, and calibration

| Setting | Meaning |
|---|---|
| `imu.mount` | The board's arrow, clockwise from the bow: 0, 90, 180 or 270 degrees. Reboot. Upside down or on edge isn't supported |

Then, with the boat **still and level**, type `imu calibrate`. It takes
about 2 seconds, saves the gyro bias and how the board sits, and says
why if it refuses (the boat moved, for example). Check with
`diag attitude`: pitch and roll near 0 with the boat level.

## 8. Battery (Nexus-XR)

`battery.input` picks which voltage the radio shows as the battery: BEC
(default), EXT-V or BUS. Live.

Next: [[Radio and telemetry]].
