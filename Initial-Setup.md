# Notes for setting up Marlin 2.0 for an SKR 1.3

Reference: https://www.youtube.com/watch?v=ubneO0Wc55s

Diffs: https://github.com/nicpottier/Marlin/commit/85e65b8f7c34120b18698add2caa6445d0350acf

## Define SKR as the motherboard

In `src/core/Configuration.h` change line starting with `#define MOTHERBOARD` (about line 134) to:

```c
#ifndef MOTHERBOARD
  #define MOTHERBOARD BOARD_BIGTREE_SKR_V1_3
#endif
```

## Change Serial

In `src/core/Configuration.h` change line starting `SERIAL_PORT` to -1:

```c
#define SERIAL_PORT -1
```

## Set chipset in platform.ini

Need to tell platform that we are using an LPC1768.. in `platform.ini` change `default_envs` to:

```ini
default_envs = LPC1768
```

## Build and upload

Should now be able to build and upload. Hit the right arrow icon in bottom left bar. That will compile and upload to board which may take a while. Check SD card, should see new file. Unplug, wait a few seconds, then replug, should see new file disappear and `FIRMWARE.CUR` should have new modified on date.

## Test in Pronterface

Open up pronterface and connect (test a few different points, on OS X was `/dev/tty.usbmodel..`. Should see it connect, try doing a `M115` to get a status of things. Congrats, you can build marlin!