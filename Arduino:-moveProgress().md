Called every loop whenever the robot is moving or turning. If there is no new tick from either of the encoders, nothing is done. 

Main objective of this function is to alter the speed of motors using PID based on calculated position.

### What It Does
1. Calculate a <b>reference</b> position and heading of the robot using total number of ticks from each encoder.
```cpp
position.compute();
positionX = position.getX(); // x-offset from origin
positionY = position.getY(); // y-offset from origin
heading = position.getHeading();
```

2. Return if either motor has stopped (no need to modify speed anymore). If both motors stopped, calculate any distance discrepancy.
```cpp
if (!movingLeft || !movingRight) {
    if (!movingLeft && !movingRight) {
        positionXError = round(distanceTarget - positionX); // distance discrepancy
        brake();
    }
        
    return;
}
```

3. If headed relatively straight, increment speed by 10 until MAX_SPEED is reached. If there is no y-offset, return.
```cpp
if (abs(positionY) < 0.5) {
    speedLeft += 10;
    speedRight += 10;
    motor.setSpeed(constrain(speedLeft, 1, MAX_SPEED), constrain(speedRight, 1, MAX_SPEED));
    if (positionY == 0) return;
}
```

4. The y-offset is fed into the PID controller to calculate the speed offset. Speed is clamped to MAX_SPEED + 50.
```cpp
pid.compute();
speedLeft = (positionY > 0)? speedLeft + speedOffset : speedLeft - speedOffset;
speedRight = (positionY > 0)? speedRight - speedOffset : speedRight + speedOffset;
motor.setSpeed(constrain(speedLeft, 1, MAX_SPEED + 50), constrain(speedRight, 1, MAX_SPEED + 50));
```