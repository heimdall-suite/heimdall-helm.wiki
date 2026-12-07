## ExpressLRS (Nexus-XR's built-in receiver)

Bind the radio to the board's receiver as to any ExpressLRS receiver.
Then, in the radio's ExpressLRS menu:

| ELRS setting | Use | Why |
|---|---|---|
| Packet Rate | **333Hz Full** | Only the "Full" rates send every channel at full resolution |
| Switch Mode | **16ch Rate/2** | At the normal rates CH5-CH12 come in coarse steps and never reach full travel: the Pitch target on CH12 stopped short of its top |
| Telem Ratio | **1:8** | Telemetry fast enough for the flight mode; at "Std" it updated only every 1-2 seconds |

Tested with a RadioMaster GX15 and the receiver's ExpressLRS 3.6.0.

The receiver has its own WiFi for updates. If it switches on by itself
after a while without a radio link, turn its "WiFi auto on" interval
off in the receiver's settings (the ExpressLRS Lua script on the radio,
or its web page).

## What the radio shows (CRSF)

After the radio has found the sensors ("Discover new"):

| Sensor | Shows |
|---|---|
| **FM** (flight mode) | Pitch mode and target, for example `OFF 45%`, `LIMIT 7.0` or `ACTIVE 7.0` |
| **RxBt** | The battery voltage, from `battery.input` |
| **Ptch**, **Roll** | The boat's attitude, in degrees, once the attitude estimate has settled |

## S.Port (Matek H743)

With an FrSky receiver on the S.Port pad (port F), Helm answers as an
S.Port sensor:

| Data | ID |
|---|---|
| Battery voltage (VFAS), current | standard FrSky IDs |
| GPS position, altitude, speed, satellites, time | standard FrSky IDs |
| Pitch mode and target | DIY 0x5101 |
| Baro pressure | DIY 0x5106 |
| Heartbeat (uptime) | DIY 0x5100 |

The DIY IDs are the same as the older aoa-boat-controller firmware's, so
a radio set up for that firmware reads Helm the same way
([#63](https://github.com/heimdall-suite/heimdall-helm/issues/63)).

## Changing settings from the radio

Not yet. The firmware side is done and tested over CRSF (GX15) and
S.Port (X9D); the radio's settings screens are still to write
([#76](https://github.com/heimdall-suite/heimdall-helm/issues/76)).
Until then, use the command line or the
[configurator](https://github.com/heimdall-suite/heimdall-configurator).
When they come, a change from the radio is saved the same way as any
other ([[Settings]]: set, then save).
