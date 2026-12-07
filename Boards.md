Helm runs on three boards. They share all the code above the hardware;
what differs is in each board's folder,
[`boards/`](https://github.com/heimdall-suite/heimdall-helm/tree/main/boards).

| | Nexus-XR | Matek H743 | AfroFlight32 (Naze32) |
|---|---|---|---|
| Firmware target | `nexus_xr` | `matek_h743` | `afroflight32` |
| Chip | STM32F722 | STM32H743 | STM32F103 |
| Role | For the boat | Bench only | Small and old; reduced features (20 KB RAM) |
| Outputs | 5: S1, S2, S3, TAIL, ESC | 8: S3 to S10 | 6: OUT1 to OUT6 |
| Receiver | Built in: ExpressLRS 2.4 GHz, CRSF | External, SBUS (default) or CRSF | None yet ([#29](https://github.com/heimdall-suite/heimdall-helm/issues/29)) |
| Telemetry to the radio | CRSF, through the built-in receiver | S.Port | None yet |
| IMU | ICM42688P | ICM42688P | MPU6500 |
| Flashing | USB DFU | USB DFU | Serial bootloader over its USB port |

The full feature-by-board table, with what is tested on real hardware
and what isn't yet, is in the repo's
[README](https://github.com/heimdall-suite/heimdall-helm#features).

## Outputs are numbered from 0

Settings call the outputs `out0`, `out1`, ... in the order of the table
above, whatever the board's printed label says. On the Nexus-XR, `out0`
is S1 and `out4` is ESC; on the Matek H743, `out0` is S3. `cfg info`
(see [[Troubleshooting]]) lists each output's label and source.

## Ports

Receivers, telemetry and GPS plug into the board's serial ports. Helm
names them by letter, A, B, C and so on, and the settings `input.port`,
`telemetry.port` and `gps.port` pick one. Defaults are where the board
is normally wired:

| | Nexus-XR | Matek H743 |
|---|---|---|
| Receiver (`input.port`) | E, the built-in receiver | E (USART6, pad RX6): SBUS. CRSF: A, D, E or G |
| Telemetry (`telemetry.port`) | none (goes through the built-in receiver) | F (UART7, pad TX7): S.Port |
| GPS (`gps.port`) | none | C (UART3); B also works |
| Compass (`mag.port`) | none | H (I2C1), the GPS module's compass |

More on the hardware, including the Nexus-XR's bring-up notes:
[`.docs/hardware.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/hardware.md).
