# Getting started

## Basic Code Pattern
krembot API was designed to be as simple and easy to use as possible. The most basic code required to get start coding includes the following:

1. krembot header file (krembot.h)
2. Single krembot object instance
3. krembot's `setup()` function
4. krembot's `loop()` function

See example [here](https://github.com/robotican/krembot/blob/master/Examples/krembot_main.ino)

## Compiling and flashing code for krembot

Use the particle-workbench to select the target krembot and compile and flash locally using the cloud.

See:

[Cloud](https://docs.particle.io/tutorials/developer-tools/workbench/#cloud-build-and-flash)

[Local](https://docs.particle.io/tutorials/developer-tools/workbench/#local-build-and-flash)

## Compiling Your code
If you want to compile and upload your code there are few steps:
* replace your ino file with krembot_main.ino
* update project.properties file accordingly.
* launch the command palette from particle welcome screen and clean choose: Particle: clean application & DeviceOs

## flash multiple krembots
please refer [Scripts](https://github.com/robotican/krembot/tree/master/Scripts) for more information.

# More important things you need to know:
* **Do not** use `delay()` or long for or while loops. use Timers (e.g. SandTimer or Timer classes) insted.
* V1 and V2 are now using the same API. the krembot detects it's version automatically in the setup function.
* Turn on the krembot only on flat surface.
* If the battery goes below 20% it can cause unknown behavior.   
* before using any krembot it is **highly recommended** to flash an empty sketch to it, to prevent any unpredicted movement (from previously flashed sketches).  
* when charging your krembot, turn off the krembot for faster charging.

  
[Home](home)