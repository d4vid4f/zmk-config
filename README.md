# zmk-config: Wireless Corne v2.1

Corne v2.1 PCB, 6 columns (42 keys), Tenstar Pro Micro nRF52840 controllers,
0.91 in 128x32 OLEDs with animated widgets from zmk-nice-oled.

ZMK is pinned to v0.3. Board target: nice_nano_v2.

## Files

- config/corne.keymap: keys and layers
- config/corne.conf: OLED content, animations, sleep, battery reporting
- config/west.yml: ZMK version and the nice!oled module
- build.yaml: builds left, right, and settings_reset
- .github/workflows/build.yml: GitHub Actions build

## Build

Push to GitHub. The Actions tab builds the firmware. Download the
"firmware" zip from the finished run.

## Flash

Double-tap reset, drag the .uf2 onto the NICENANO drive.
Left half gets the corne_left file. Right half gets the corne_right file.
