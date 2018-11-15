# Getting started

## Basic Code Pattern
krembot API was designed to be as simple and easy to use as possible. The most basic code required to get start coding includes the following:

1. krembot header file (krembot.h)
2. Single krembot object instance
3. krembot's `setup()` function
4. krembot's `loop()` function

See example [here](https://github.com/robotican/krembot/blob/master/Krembot/src/krembot_main.ino)

## Compiling ang flashing code for krembot

Use the particle-dev to select the target krembot and compile and flash using the cloud.

See:

[Compiling](https://docs.particle.io/guide/tools-and-features/dev/#compiling-code)

[Flashing](https://docs.particle.io/guide/tools-and-features/dev/#flashing-device)

# Flashing multiple krembots

Compile your code in particle-dev (without flashing). This step will create a compiled bin file inside krembot project folder.

Create a group file with the names of all the krembots you want to flash (each name in a new line).

    $ cd ~/krembot/Scripts/
    $ ./flash_multi.sh <group file path> <bin file path>

For example:

    $ ./flash_multi.sh group_all.txt ../krembot/photon_0.6.2_firmware_1499256083785.bin

# More important things you need to know:
* **Do not** use `delay()` or long for or while loops. use Timers (e.g. SandTimer or Timer classes) insted.
* V1 and V2 are now using the same API. the krembot detects it's version automatically in the setup function.
* Turn on the krembot only on flat surface.
* If the battery goes below 20% it can cause unknown behavior.   
* before using any krembot it is **highly recommended** to flash an empty sketch to it, to prevent any unpredicted movement (from previously flashed sketches).  
* when charging your krembot, turn off the krembot for faster charging.

  
[Home](home)