## Remove the `measure` and `glitch` jumpers on the embedded target.


<img src="https://github.com/parastuffs/Embedded-Security/blob/main/Images/cw-nano-jumpers.jpg" width="300" />

Desolder those pads so that they do not add noise to your measurements.

## Configure the embedded target as high Z
To avoid having the STM32F0 GPIOs driven by the CW-Nano when interacting with an external target, set them as high impedance.
Official documentation mentioning it: https://github.com/parastuffs/Embedded-Security/wiki/Connecting-to-an-external-target