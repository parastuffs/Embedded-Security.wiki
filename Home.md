# Attack The Vault!

This is your vault, an Arduino Uno:

<img src="https://github.com/parastuffs/Embedded-Security/blob/main/Images/ARDUINO_UNO_A06-3102750200.png" width="300" />

Inside the vault, there is a secret keyphrase stored.
When you enter the correct password, a hash of that keyphrase is replied, along with the associated salt.

## Deliverables
- Hash and salt to prove you managed to enter the vault.
- Write-up of the method(s) you used to enter the vault. There might very well be more than one attack vector.

## First step
> [!IMPORTANT]
> Start by uploading the [firmware](https://github.com/parastuffs/Embedded-Security/blob/main/Project/secure_sketch_v20251001.0.elf) to the Arduino.
You can use `avrdude` to do so:
```bash
avrdude -v -patmega328p -carduino -P/dev/ttyACM0 -b115200 -Uflash:w:firmware.elf
```

## Planning


## Evaluation