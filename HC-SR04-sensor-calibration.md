# HC-SR04 sensor calibration

Not really necessary as I'll use a look-up table to map sensor output to fluid volume. However things tend to get reused in different circumstances which is good but can cause nasty surprises. Assumptions / constraints in the first use case may not apply in the second. "That was only meant for indoor use!". "I never considered someone would use it upside down" etc. So do some calibration tests to check the [datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) and see how it behaves in the real world. Plus it's kinda fun :grin:

## Conclusion

The sensor is good enough for LolaT project.

### Detailed conclusions

This hardware is not very accurate. At short distances it's over: 30mm actual, reading 33, around the 100mm it gets close: 90 v 91 and at longer ranges it's short: 300 v 287. Strangely enough these 'long' offsets are fairly consistent: 800 v 786. To confound the 'short range, long result' theory I also have 50 v 47. The observed boundary could have something to do with the fact that the wooden mount is ~110mm long?

The results may be inaccurate but they are at least consistent enough, with the occasional outlier. Reasonable strategy is: take 5 readings, discard the highest and lowest, average the rest.

Closest range is 30mm.

Sensing cone appears surprisingly narrow. With some quick testing it only registered things within roughly 10° of the centre line.

The floor is having no influence on the results.  Having 2 surfaces (wall and floor) has no influence. It doesn't matter if something parallel to the beam is introduced into the sensor cone.

Trying to get readings closer than 10mm gives a result above ~12000. Perhaps something wrong in the sensor code.

## Methodology and raw results

![basic test set-up](https://github.com/dougalf/LolaT/blob/main/images/tests/basic%20test%20set-up.jpg)

_Basic test set-up. Sensor is mounted on a bit wood. Move the wood, bounce the signal off the glass wall, run the code to get a reading_

Throughout I'm taking 3 readings, each 2 sec apart, to see if an average would increase accuracy. Measure from an imaginary point between the Rx and Tx sonic components. All numbers in mm.

Tape measure| Readings| Average
------------|---------|--------
111|117, 117, 117|117
200|196, 196, 196|196
300|287, 287, 287|287
400|390, 386, 387|388
400|386, 391, 390|389
400|391, 386, 386|388
800|787, 786, 786|786
800|786, 786, 786|786


### Observations
* Having the tape measure beside the test set-up, parallel to it, generated some slightly longer outlier readings eg _296_, 288, 287. Without the measure it was 287, 287, 288.
* Taking the sensor out of the mount and pointing it straight up at the bottom of a cupboard gave readings of 298, 298, 298 and 298, 298, 297.
* Putting the sensor close and parallel to the wall gives 342, 345, 346 and 346, 346, 347.

![2 surface test set-up](https://github.com/dougalf/LolaT/blob/main/images/tests/2%20surface%20test%20set-up.jpg)

_2 surface test set-up. Any strange results from having a wall_ and _the floor within the cone?_

## Close range tests

![Close range test set-up](https://github.com/dougalf/LolaT/blob/main/images/tests/close%20range%20test%20set-up.jpg)

_Close range test set-up. Instead of the glass wall use a new piece of wood. Move that, bounce the signal off it, run the code to get a reading_

All numbers in mm.

Tape measure| Readings| Average
------------|---------|--------
90|98, 91, 91|93
90|91, 91, 91|91
90|91, 91, 91|91
50|48, 47, 47|47
50|47, 47, 47|47
50|47, 47, 47|47
30|33, 34, 33|33
30|33, 33, 34|33
30|33, 33, 33|33
20|32, 33, 33|33
20|33, 32, 32|32
20|33, 32, 33|33
40|43, 43, 43|43

* Making the distance 10mm gave readings of 12100, 12097, 12100 (ie over 12m).

## Sensor cone

![sensor cone test set-up](https://github.com/dougalf/LolaT/blob/main/images/tests/sensor%20conde%20test%20set-up.jpg)

_Sensor cone test set-up. Introduce the vertical piece of wood at a fixed distance from the sensor. Move it relative to the centre line, run the code to get a reading, see if the result is 'distance to glass' or 'distance to wood'._

Datasheet says "measuring angle 15°".

Set the sensor 500mm away from the surface, slide in a piece of wood from the left side at a fixed distance from the sensor. Do a binary chop to find the point at which the wood fails to register. Only report the average reading. Note any outlier events.

Distance to introduced piece of wood: 245mm.

All numbers in mm.

Wood edge distance from centre line | Reading
------------------------------------|------
0|275
300|489
160|489
80|488
40|275
60|488
50|488
45|315, 307, 299

### Is the cone symmetric?

Place the introduced wood 110mm from the sensor.
* Wood centred on the centre line: 111.
* Wood edge on centre line, wood itself to right: 115
* Wood edge on centre line, wood itself on left: 120, 124, 124.
* Wood edge 15mm to the right of centre line, 489.

## Conclusions
Based on the 245mm away cone is 10° (_tan<sup>-1</sup>(45 / 245)_)  from the centre line of the sensor.

Further research could be done but initial results suggests symmetry is more likely to be centred around the middle of the transmit part of the sensor 🙄 .