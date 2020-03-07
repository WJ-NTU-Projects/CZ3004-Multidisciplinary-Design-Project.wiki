## Move
### Inputs
```cpp
int direction : FORWARD(1), REVERSE(2), LEFT(3), RIGHT(4)
int distance  : Distance in mm (move) or angle in degrees (turn)
```

### Logic
1. Reset variables for movement.
```cpp
ticksLeft = 0;
ticksRight = 0;
pid.reset();
lps.reset();
moved = 0;
moving = true;
```

2. Calculate the number of ticks required for the movement based on input distance.
```cpp
switch (direction) {
    case FORWARD:
    case REVERSE:
        ticksTarget = distance * TICKS_PER_MM;
        break;
    case LEFT:
    case RIGHT:
        ticksTarget = distance * TICKS_PER_ANGLE;
        break;
    default: return;
};
```

3. Set the speed reference and initial speed for both motors before PID kicks in.
```cpp
int speedLeftRef = speedMax;
int speedRightRef = speedMax - 40;
motor.move(direction, speedLeftRef, speedRightRef);
```

4. Initialises variables for deceleration control.
```cpp
int counter = 0;
boolean decelerating = false;
```

5. Movement loop management - loop operations should be run every 10ms. Delay is not used as the total time between loop operations would be (loop operation time + 10ms).
```cpp
double lastLoopTime = millis();

while (moving) {   
    if (millis() - lastLoopTime < 10) continue;
    lastLoopTime = millis();  
```

6. Emergency Brake Handling (deceleration not applicable when doing the fastest path challenge) - break from the loop if true
```cpp
if (direction == FORWARD) {
    if (sensors.isObstructedFront()) break;
    else if (sensors.isNearFront() && !fast) decelerating = true;
}
```

7. Decelerate when within 5cm of goal
```cpp
if (!decelerating && (ticksTarget - ticksLeft <= 144 || ticksTarget - ticksRight <= 144)) decelerating = true;  
```

8. Computing speed offset using PID controller and Local Positioning System (see Modules).
```cpp
error = lps.computeError();   
double speedOffset = pid.computeOffset(); 
```

9. Applying speed offset to each motor in opposite polarities, constraining them to +- 40 of the speed reference, corrections should be made smoothly and not jerk the robot.
```cpp
int speedLeft = round(speedLeftRef - speedOffset);
speedLeft = constrain(speedLeft, speedLeftRef - 40, speedLeftRef + 40);
int speedRight = round(speedRightRef + speedOffset);
speedRight = constrain(speedRight, speedRightRef - 40, speedRightRef + 40);
motor.setSpeed(speedLeft, speedRight);
```

10. Deceleration Handling - cut speed by -= 20 every loop until it reaches 120 on the left. Increase or decrease counter condition to slow down or speed up deceleration time.
```cpp
if (decelerating) {
    if (speedLeftRef > 120) counter++;

    if (counter >= 1) {
        counter = 0;
        speedLeftRef -= 20;
        speedRightRef -= 20;
    }
}
```

11. Once out of the loop, apply brakes to both motors to ensure robot stops and set the movement flag to false.
```cpp
motor.brake();
moving = false;
```

12. If doing exploration, align if possible and sends sensor readings to the Algorithms subsystem. The moved bit indicates if the robot has moved more than 3cm (the robot may have only moved slightly and e-braked due to algo or sensor faults).
```cpp
if (!fast) {        
    delay(10);
    align(); 
    delay(10);
    align();
    if (direction <= REVERSE && (ticksLeft >= 88 || ticksRight >= 88)) moved = 1;
    printSensorValues(moved);
}
```