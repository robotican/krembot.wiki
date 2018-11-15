# Bumpers
**V1** has 4 bumpers which helps it to sense when it bumps into objects. 
The bumpers are located around the robot - front, right, left and rear. 
**V2** has extra 4 bumpers (in addition to those in V1) - front right, rear right, rear left and front left.

The State of each Bumper is Defined in the BumperState enum:
```c++
enum BumperState
{
    UNDEFINED,
    PRESSED,
    UNPRESSED
};
```
The extra 4 bumpers of V2 will be in UNDEFINED state when using V1.


You can detect which bumper is pressed by invoking:
```c++
BumpersRes krembot.Bumpers.read();
```

This function returns BumpersRes struct that contains the following fields:
```c++
struct BumpersRes
{
    BumperState front = BumperState::UNDEFINED,
                front_right = BumperState::UNDEFINED,
                right = BumperState::UNDEFINED,
                rear_right = BumperState::UNDEFINED,
                rear = BumperState::UNDEFINED,
                rear_left = BumperState::UNDEFINED,
                left = BumperState::UNDEFINED,
                front_left = BumperState::UNDEFINED;
};
```

If a bumper was pressed, it's state will change to PRESSED. 
If a bumper was not pressed, it's state will change to UNPRESSED If exist but wasn't pressed, 
or it will stay UNDEFINED if not exist.

***

Both of the versions has a function called isAnyPressed, which return true if any bumper is pressed.
It is called from the BumpersRes struct inside the Bumpers class, after the read function. e.g:
```c++
BumpersRes results = krembot.Bumpers.read();
if (results.isAnyPressed())
{
....
}

```
  
code example can be found in [Leds By Bumpers](https://github.com/robotican/krembot/blob/master/Examples/LedsByBumpers.ino#L56) example.  

[API](api)  
[Home](home)


