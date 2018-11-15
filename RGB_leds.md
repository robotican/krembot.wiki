## RGB Leds

In order to set the krembot color, use the Led class with the write function:

```c++
void write(uint8_t red_val, uint8_t green_val, uint8_t blue_val);
```

Each color argument is in the rang of 0-255.

For example, to set the robot color to blue:

```c++
krembot.Led.write(0,0,255);
```
  
code example can be found in [Subscriber](https://github.com/robotican/krembot/blob/master/Examples/Subscriber.ino#L78) demo.  
  
[API](api)  
[Home](home)