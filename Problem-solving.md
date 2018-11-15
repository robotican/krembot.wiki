# Problem Solving

## How To Bring krembot Back To Life

1. make sure you have the [Particle Cli](https://docs.particle.io/tutorials/developer-tools/cli/) installed.
2. Connect with usb to pc (robot power should be down) put krembot in DFU mode (reset+setup -> release reset -> wait for yellow and release setup)

3. In terminal:

```
    $ particle device doctor
```
and follow the instructions.
* please note that if you reset the eeprom memory during the process you may need to calibrate the wheels (V1 & V2) and the bumpers (V1 only) again.
  
  
[Home](home)