Moves or turns the robot.

### Parameters
```cpp
int direction; // Direction to move, input can be FORWARD, REVERSE, LEFT, RIGHT or manually input integers.
int distance; // Distance to move, input is either straight distance in millimeters or angle in degrees.
```

### What It Does
1. Resets important variables by calling reset() and sets the global direction and distance variables.
```cpp
void reset() {
    ticksLeft = 0;
    ticksRight = 0;
    speedLeft = 0;
    speedRight = 0;
    speedOffset = 0;
    position.reset();
    pid.reset();
}

currentDirection = direction;
distanceTarget = distance;
```

2. Calculates the number of ticks required as per the distance input and sets the moving/turning flag.
```cpp
if (direction == FORWARD || direction == REVERSE) {
    ticksTarget = distance * TICKS_PER_MM;
    moving = true;
} else {
    ticksTarget = TICKS_PER_ANGLE * (distance - heading);
    turning = true;
}
```

3. Sets the moving flags for each motor and resets the distance discrepancy variable.
```cpp
movingLeft = true;
movingRight = true;
positionXError = 0;
```
