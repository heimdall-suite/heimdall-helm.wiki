**Helm** is flight-controller-style firmware for RC boats, part of the
[Heimdall Suite](https://github.com/heimdall-suite). It runs on a small
flight-controller board in the boat. It reads the receiver, routes the
channels to the servos, keeps each output safe on signal loss, measures
the boat's attitude, and sends telemetry back to the radio. A control
loop for pitch is in progress.

Status: in development, on the bench. No Helm board has been on the
water yet.

## For users

| Page | What's there |
|---|---|
| [[Boards]] | Which boards Helm runs on, their outputs and ports |
| [[Getting started]] | Build, flash, and talk to the board over USB |
| [[Setting up a boat]] | Receiver, outputs, Pitch, failsafe, trim, IMU: step by step |
| [[Settings]] | Every setting: what it does, default, range, live or reboot |
| [[Radio and telemetry]] | Radio and receiver setup, what the radio shows |
| [[Troubleshooting]] | When something doesn't work: what to check, in what order |

## For developers

| Page | What's there |
|---|---|
| [[Developers]] | Building, tests, CI, how work is done here, and where the design docs live |

The design docs themselves stay in the repo's
[`.docs`](https://github.com/heimdall-suite/heimdall-helm/tree/main/.docs)
folder, next to the code they describe and reviewed with it. This wiki
links into them rather than copying them.
