## IMU

krembot has 6 DOF IMU sensor. In order to read it, use the Imu object.
```c++
ImuData read();
```
ImuData is a struct that contains the raw and fused data from the Imu sensor:

```c++
struct ImuData
{
    //fused data
    float roll,
          pitch,
          yaw;

    //accelerometer values
    float ax,
          ay,
          az;

    //gyro values
    float gx,
          gy,
          gz;


};
```

* The yaw values are relative to the krembot's orientation when it was turned on (and not relative to north).

code example:    
``` c++
ImuData data = krembot.Imu.read();
Serial.print("Yaw: "); Serial.println(data.yaw);
	
```

  
[API](api)  
[Home](home)