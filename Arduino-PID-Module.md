The PID controller calculates a speed offset based on how much the robot has deviated from its centre point of reference as it moves or turns (also known as error). The offset is then fed into each motor with opposite polarity to maintain a near-straight line of travel.

## Initialisation
* Memory of error variable
* Memory of setpoint variable (usually 0 since the desired error is 0)
* PID tunings
```cpp
PID pid(&error, &setpoint, kp, ki, kd);
```

## Speed Offset Computation
The speed offset is computed based on the value in the error variable when the function is called. Note that the error variable in the module is a pointer to the actual variable in the sketch, so any modification to the actual variable is reflected in the pointer.
```cpp
double speedOffset = pid.computeOffset();
```

## Reset
The controller must be reset every time a new movement is to be performed. For insights, refer to the voodoo math section below.
```cpp
pid.reset();
```

## Voodoo Math
### What is PID?
Simply put:
<pre>
P = Proportion = Present
I = Integral   = Past
D = Derivative = Future
</pre>

P, the proportion, refers to the error at the current point in time.

I, the integral, refers to the accumulated error over time. It "looks at the past" to determine how it should correct the error now.

D, the derivative, refers to the estimated error in the near future. It "time travels into the future" to determine how it should correct the error now.

### The Simple Formula
<pre>
P = setpoint - error
I = I + error
D = error - previousError
</pre>

Each of this variable is then multiplied by its respective tuning variable to determine how aggressive they are as part of the error correction:
<pre>
correction = kp * P + ki * I + kd * D
</pre>