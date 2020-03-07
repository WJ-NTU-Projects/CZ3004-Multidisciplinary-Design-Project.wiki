The Local Positioning System (LPS) module provides a rough estimate of deviation from the centre point of reference as the robot is moving or turning. 

**This estimate, or error, is fed into the PID controller module for error correction as the desired deviation is zero. The robot should stay on the centre point to travel in a straight line.** 

## Initialisation
* Memory of left motor encoder counter variable
* Memory of right motor encoder counter variable
* Number of ticks produced by the encoder per millimetre travelled
```cpp
LPS lps(&ticksLeft, &ticksRight, TICKS_PER_MM);
```

## Deviation Computation
The deviation is computed based on the value in the counter variables when the function is called. Note that the counter variables in the module is a pointer to the actual variables in the sketch, so any modification to the actual variables are reflected in the pointer.
```cpp
double error = lps.computeError();
```

## Reset
The system must be reset every time a new movement is to be performed. For insights, refer to the voodoo math section below.
```cpp
pid.reset();
```

## Voodoo Math
### How does it work?
Distance travelled by a wheel can be derived from the encoder ticks count of that wheel:
<pre>
Distance travelled by left wheel = encoder ticks left / ticks per millimetre
Distance travelled by right wheel = encoder ticks right / ticks per millimetre
</pre>

However, the system is only interested in the distance travelled between each function call, therefore:
<pre>
Distance travelled = (current ticks - previous ticks) / ticks per millimetre
(for each wheel)
</pre>

The current heading (relative facing angle, with 0 radians being facing straight) of the robot can then be estimated using the following formula:
<pre>
heading = (distance travelled right - distance travelled left) * wheel axis distance
</pre>
Note: wheel axis distance is the distance between the left and right wheel

The error can then be calculated using the following formula:
<pre>
average distance travelled by both wheels = (distance travelled right + distance travelled left) * 0.5
</pre>
<pre>
error = average distance travelled by both wheels * sin(heading)
</pre>
To put it in context, if the heading is 0 radians (facing straight), the error will always be 0 regardless of distance travelled as <pre>sin(0) = 0</pre>