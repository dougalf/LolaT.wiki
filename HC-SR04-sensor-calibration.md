# HC-SR04 sensor calibration

Not really necessary as I'll use a look-up table to map sensor output to fluid volume. However things tend to get reused in different circumstances which is good but can cause nasty surprises. Assumptions / constraints in the first use case may not apply in the second. "That was only meant for indoor use!". "I never considered you'd want to use it upside down" etc. So do some calibration tests to check the [datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) and see how it behaves in the real world. Plus it's kinda fun :grin:

## Conclusion

This hardware is not very accurate. At short distances it's over: 30mm actual, reading 33, around the meter it gets close: 90 v 91 and at longer ranges it's short: 300 v 287. Strangely enough these 'long' offsets are fairly consistent: 800 v 786. To confound the 'short range, long result' theory I also have 50 v 47.

The results are consistent enough, with the occasional outlier. Reasonable strategy is: take 5 readings, discard the highest and lowest, average the rest.

Closest range is 30mm.

Sensing cone is surprisingly narrow, only registering things that are within roughly 10° of the centre line. This is based on a limited test case.
 

## Methodology and results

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
* Taking the sensor out of the mount and pointing it straight up at the bottom of the cupboard (to avoid side interference) gave readings of 298, 298, 298 and 298, 298, 297.
* Putting the sensor close and parallel to the wall (looking for premature readings due to scattering from the wall) gives 342, 345, 346 and 346, 346, 347.

## Close range tests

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

### Observations
* Making the distance 10mm gave readings of 12100, 12097, 12100 (12m). There is probably an error in the calibration code.

## Sensor cone

Datasheet says "measuring angle 15°".

Set it 500mm away from the surface, slide in a piece of wood from the left side at 245mm distance from the sensor. Do a binary chop to find the point at which the wood fails to register. Only report the average reading. Note any outlier events.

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

Moving the wood obstacle to 11cm from the sensor. Wood directly on the centre line: 111. Wood edge on centre line, wood to right: 115, wood on left: 120, 124, 124. 15mm from centre line, 489.

10° conclusion above is based on the 245mm away test. Further research could be done at different distances and placing the wood in different points to check it is a cone: above, 45°, right hand side etc.