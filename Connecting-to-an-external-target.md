## Remove the `measure` and `glitch` jumpers on the embedded target.

## Configure the embedded target as high Z
To avoid having the STM32F0 GPIOs driven by the CW-Nano when interacting with an external target, set them as high impedance.
Official documentation mentioning it: https://github.com/parastuffs/Embedded-Security/wiki/Connecting-to-an-external-target