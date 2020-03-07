The motor module is a modification of [Pololu's Motor Shield library](https://github.com/pololu/dual-vnh5019-motor-shield) and is interchangeable with the official library. However, function calls in the sketch need to be modified accordingly.

## Initialisation
No argument needed for object initialisation.
```cpp
Motor motor;
```

## init()
The init() call additionally initialises the motor encoder inputs and therefore must be called before assigning interrupts to any of the encoder input pins.
```cpp
motor.init();
enableInterrupt(MOTOR_ENCODER_INPUT_PIN, ...);
```

## Robot Movement
The motor module provides four high-level function calls for robot movement, each modifying the state of each motor (FORWARD, REVERSE or COAST) accordingly without requiring any additional manipulation by the user (such as setting a negative speed to reverse the direction of the motor).
```cpp
forward(int speedLeft, int speedRight)
reverse(int speedLeft, int speedRight)
turnLeft(int speedLeft, int speedRight)
turnRight(int speedLeft, int speedRight)
```
Note: speed inputs should be positive.

The module additionally provides functionalities to change the motor speed mid-travel. Note that this function should only be called after calling any of the four functions listed above.
```cpp
setSpeed(int speedLeft, int speedRight)
```

## Braking
Brakes may be applied centrally to both motors or individually to each motor.
```cpp
brake();
brakeLeft();
brakeRight();
```

## Dependency
* digitalWriteFast library for faster modification of motor state