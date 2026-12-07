## What you need

- One of the [[Boards]], and a USB cable.
- [PlatformIO](https://platformio.org/) (the command line, or the VS Code
  extension) to build and flash.
- A serial terminal, or the
  [Heimdall configurator](https://github.com/heimdall-suite/heimdall-configurator)
  in a browser.

## Build

From the repo's root folder:

```
pio run -e nexus_xr
```

Use `matek_h743` or `afroflight32` for the other boards.

## Flash

A board that already runs Helm can be put into its bootloader from the
command line: connect a terminal and type `dfu`. No buttons are needed.
Then flash:

```
pio run -e nexus_xr -t upload
```

- **Nexus-XR and Matek H743** flash over USB DFU. After `dfu`, the board
  shows up as "STM32 BOOTLOADER" (USB ID 0483:df11) and the serial port
  disappears. After flashing, it restarts into Helm by itself.
- **AfroFlight32** flashes over its serial bootloader, through the same
  USB port at 115200 baud.
- **A brand-new board, or one that doesn't answer:** hold the board's
  boot button (Nexus-XR: "FC BOOT", not "RX BOOT") while plugging in USB,
  then flash.

On the Matek H743 the upload sometimes ends with "Error during download
get_status" and PlatformIO says FAILED, even though it printed "File
downloaded successfully" just before. The firmware is in; check with
`status` once the board is back.

## Talk to the board

The board shows up as a serial port (COMx on Windows). Any terminal
works; the speed setting doesn't matter except on the AfroFlight32
(115200). Type `help` for the commands. A few to start with:

| Command | What it shows |
|---|---|
| `status` | Board, uptime, and why it last restarted |
| `param list` | Every setting and its value |
| `diag rx` | What the receiver sends |
| `diag pipeline` | What goes to the servos |

The full command list is in
[`.docs/cli.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/cli.md).

Next: [[Setting up a boat]].
