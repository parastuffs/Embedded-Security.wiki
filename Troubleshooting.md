# My Chipwhisperer times out when I try to capture data
Check that you did all the steps:
```python
import chipwhisperer as cw
scope = cw.scope()
scope.default_setup()
target = cw.target(scope, cw.targets.SimpleSerial2)
target.baud = 9600
scope.arm()
target.ser.write(b"coucou\n")
ret = scope.capture()
trace = scope.get_last_trace()
```

Maybe check without `AVCC` (pin 20) connected.

# The logic analyser cannot be open on my Linux
Install the package `sigrok-firmware-fx2lafw`