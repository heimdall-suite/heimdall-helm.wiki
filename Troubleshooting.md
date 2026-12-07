Work from the receiver towards the servos: the first stage that looks
wrong is where the problem is. Every command below is typed on the
board's command line ([[Getting started]]).

## The servos don't move

1. **`diag rx`**: is anything arriving from the receiver?
   - `status=OK` and the channels move with the sticks: the receiver
     side is fine; go to step 2.
   - `status=FAILSAFE` and `last_frame_age_ms` keeps growing: nothing
     arrives at all. Check the radio is on and bound, the wiring, and
     `input.port`, `input.protocol` and `input.source` ([[Settings]]).
   - `status=FAILSAFE` with `last_frame_age_ms` near 0: frames arrive,
     but the receiver itself reports a lost link (SBUS failsafe bit, or
     CRSF link quality 0). Look at the radio and the binding.
   - With CRSF, a second line shows the link: `lq` is link quality in
     percent, `rssi` the signal per antenna.
2. **`diag pipeline`**: the pulse each output gets, in µs. If these move
   but a servo doesn't, check the servo's power and plug, and
   `out<N>.src`.
3. **`diag mapping`** and **`diag control`**: for a Pitch-driven output,
   what the Pitch mode switch and target read.

## A channel never reaches full travel

With ExpressLRS, CH5 and up only have full resolution at a "Full" packet
rate with 16ch Rate/2 ([[Radio and telemetry]]).

## The board restarted by itself

`status` says why the board last restarted:

| Reset cause | Meaning |
|---|---|
| `power-on` | It was switched on |
| `software` | `reboot`, or after flashing |
| `watchdog` | Something in the firmware stopped responding, and the watchdog restarted the board after about 250 ms. Not expected: please open an [issue](https://github.com/heimdall-suite/heimdall-helm/issues) with what the boat was doing |
| `brownout` | The supply voltage dropped too low. Check the BEC and wiring |
| `reset pin` | The reset button, or a debugger |

## No serial port on the computer

- Just after `dfu` or a flash, the serial port is gone while the board
  is in its bootloader; it comes back once the board restarts into Helm.
- Still nothing: unplug and replug USB. If the board's LED doesn't
  blink, the firmware may not be running: flash it again with the boot
  button held ([[Getting started]]).

## Flashing says FAILED

On the Matek H743, an upload that printed "File downloaded successfully"
and then "Error during download get_status" did flash. Anything else:
check the board is in its bootloader (`dfu`, or the boot button), and
try again.

## The attitude looks wrong

- Run `imu calibrate` with the boat still and level.
- Check `imu.mount`: the board's arrow, clockwise from the bow.
- `diag attitude` shows pitch and roll, and how much the accelerometer
  is trusted right now (`trust`).

## Everything else

`diag` has more for each part of the board (`diag gps`, `diag baro`,
`diag temp`, `diag tasks`, ...). All of them are explained in
[`.docs/cli.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/cli.md).
