# Notes for setting up Marlin 2.0 for an SKR 1.3

Reference: https://www.youtube.com/watch?v=ubneO0Wc55s

# Marlin Changes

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


