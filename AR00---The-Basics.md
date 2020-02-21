## loop() 
Does 3 things at the moment based on the conditions below (ordered by priority). <b>Only one action can happen in each loop.</b>

#### 1. Robot is turning or moving
- Call moveProgress();<br/>
- If obstacle ahead at <= 10cm, brake immediately.

#### 2. Position discrepancy after moving
- If calculated reference distance <> input distance, move the robot using the difference as distance.

#### 3. Robot moved within the last 2 seconds
- Do alignment if there are long obstacles nearby (or near wall).

## Ticks Counter
The ticks counter is multiplied by 100 per encoder tick to ensure math operations are done in integer. 

### Ticks and Distance
A <b>ticksTarget</b> reference is calculated before the robot starts moving or turning.
<pre>
Forward / Reverse: ticksTarget = (distance in mm) * TICKS_PER_MILLIMETER
Turning          : ticksTarget = (angle in degrees) * TICKS_PER_ANGLE
</pre>
As such, the minimum unit of travel is 1mm for forward / reverse and 1 degree for turning.

When the tick counter for each motor exceeds <b>ticksTarget</b>, the respective motor will brake. <b>Each motor brakes individually.</b>