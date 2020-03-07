The Sensors module provides **linear** mappings of raw sensor values to distance and wrapper functions for sensor-related operations. Note that sensor mappings may be different for every sensor and therefore should not be blindly referenced.

## Initialisation
No argument needed for object initialisation.
```cpp
Sensors sensors;
```

## Getting Distance Readings
The module provides functionalities to obtain raw, floating-point distances or rounded, integer distances mapped from sensor readings at the time of function call. Note that these readings are unfiltered in any way (not mean or median).
```cpp
double distanceRaw = sensors.getDistance(sensor);
int distanceRounded = sensors.getDistanceR(sensor);
```
Granted, the raw distance can be explicitly rounded by the user if necessary:
```cpp
int distanceRounded = round(distanceRaw);
```

## Wrapper Functions
### Getting Sensor Reading Differences (Front / Left)
Reading difference (error) between the two sensors on the left and between the left-most and right-most sensors on the front may be obtained via the provided wrapper functions.
```cpp
double errorLeft = sensors.getErrorLeft();
double errorFront = sensors.getErrorFront();
```

### Alignment Check
The robot should only align itself when it is within a certain distance to a wall or long obstacle. Additionally, the robot should attempt to move towards the centre of the 3-by-3 grid when it is aligning using its front sensors (using its distance from the wall as reference). 

These checks may be performed using the provided wrapper functions. Note that the wrapper functions should be modified directly to change the distance threshold (no planned changes to support dynamic modification).
```cpp
double distanceReference = sensors.getDistanceAverageFront();
bool alignLeft = sensors.mayAlignLeft();
bool alignFront = sensors.mayAlignFront();
```

### Emergency Brake
The robot should brake when it is about to collide into an obstacle or wall. Additionally, the robot should decelerate before emergency braking. 

These checks may be performed using the provided wrapper functions. Note that the wrapper functions should be modified directly to change the distance threshold (no planned changes to support dynamic modification).
```cpp
bool decelerate = sensors.isNearFront();
bool brake = sensors.isObstructedFront();
```

