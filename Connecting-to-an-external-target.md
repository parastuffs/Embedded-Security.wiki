## Remove the `measure` and `glitch` jumpers on the embedded target.


<img src="https://github.com/parastuffs/Embedded-Security/blob/main/Images/cw-nano-jumpers.jpg" width="300" />

Desolder those pads so that they do not add noise to your measurements.

## Configure the embedded target as high Z
To avoid having the STM32F0 GPIOs driven by the CW-Nano when interacting with an external target, set them as high impedance.
Official documentation mentioning it: https://github.com/parastuffs/Embedded-Security/wiki/Connecting-to-an-external-target
1. Create a new folder `firmware/mcu/stm32-gpio-tristate`  in your chipwhisperer path.
2. Put [this firwmare](https://github.com/parastuffs/Embedded-Security/blob/main/Project/gpio-tristate.c) in the new folder
3. Create a Makefile alongside it:
```Makefile
TARGET = gpio-tristate
SRC += gpio-tristate.c
FIRMWAREPATH = ../.
include $(FIRMWAREPATH)/Makefile.inc
```
4. In your Jupyter notebook, compile the firmware:
> [!NOTE]  
> Depending on where you created your notebook, you might need to change the relative path of the folder `stm32-gpio-tristate`

```
%%bash
cd ../../firmware/mcu/stm32-gpio-tristate
make PLATFORM='CWNANO' CRYPTO_TARGET=NONE -j
```
and upload it:
```python
import chipwhisperer as cw
try:
    if not scope.connectStatus:
        scope.con()
except NameError:
    scope = cw.scope()
try:
    target = cw.target(scope)
except IOError:
    print("INFO: Caught exception on reconnecting to target - attempting to reconnect to scope first.")
    print("INFO: This is a work-around when USB has died without Python knowing. Ignore errors above this line.")
    scope = cw.scope()
    target = cw.target(scope)
cw.program_target(scope, cw.programmers.STM32FProgrammer, "../../firmware/mcu/stm32-gpio-tristate/gpio-tristate-{}.hex".format(PLATFORM))
```
