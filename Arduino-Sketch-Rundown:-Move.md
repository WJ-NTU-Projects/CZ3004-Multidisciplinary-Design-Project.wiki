## Inputs
```cpp
int direction : FORWARD(1), REVERSE(2), LEFT(3), RIGHT(4)
int distance  : Distance in mm (move) or angle in degrees (turn)
```

## Logic
Reset variables for movement.
```cpp
ticksLeft = 0;
ticksRight = 0;
pid.reset();
lps.reset();
moved = 0;
moving = true;
```
---
Calculate the number of ticks required for the movement based on input distance.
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
---
Set the speed reference and initial speed for both motors before PID kicks in.
```cpp
int speedLeftRef = speedMax;
int speedRightRef = speedMax - 40;
motor.move(direction, speedLeftRef, speedRightRef);
```
---
Initialises variables for deceleration control.
```cpp
int counter = 0;
boolean decelerating = false;
```
---
Movement loop management - loop operations should be run every 10ms. Delay is not used as the total time between loop operations would be (loop operation time + 10ms).
```cpp
double lastLoopTime = millis();

while (moving) {   
    if (millis() - lastLoopTime < 10) continue;
    lastLoopTime = millis();  
```
---
Emergency Brake Handling (deceleration not applicable when doing the fastest path challenge).
```cpp
if (direction == FORWARD) {
    if (sensors.isObstructedFront()) break;
    else if (sensors.isNearFront() && !fast) decelerating = true;
}
```
---
Decelerate when within 5cm of goal.
```cpp
if (!decelerating && (ticksTarget - ticksLeft <= 144 || ticksTarget - ticksRight <= 144)) decelerating = true;  
```
---
Computing speed offset using PID controller and Local Positioning System (see Modules).
```cpp
error = lps.computeError();   
double speedOffset = pid.computeOffset(); 
```
---
Applying speed offset to each motor in opposite polarities, constraining them to +- 40 of the speed reference. Corrections should be made smoothly and not jerk the robot.
```cpp
int speedLeft = round(speedLeftRef - speedOffset);
speedLeft = constrain(speedLeft, speedLeftRef - 40, speedLeftRef + 40);
int speedRight = round(speedRightRef + speedOffset);
speedRight = constrain(speedRight, speedRightRef - 40, speedRightRef + 40);
motor.setSpeed(speedLeft, speedRight);
```
---
Deceleration Handling - cut speed by 20 whenever the counter threshold is reached until the speed reference is 120 for the left motor.  

Counter threshold is increased every loop when the above condition is not met. 

Increase or decrease counter condition to slow down or speed up deceleration time.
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
---
Once out of the loop, apply brakes to both motors to ensure robot stops and set the movement flag to false.
```cpp
motor.brake();
moving = false;
```
---
If doing exploration, align if possible and send sensor readings to the Algorithms subsystem. 

The moved bit indicates if the robot has moved more than 3cm (the robot may have only moved slightly and e-braked due to algo or sensor faults).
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