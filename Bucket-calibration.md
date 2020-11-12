# Calibrating LolaT for your bucket and sensor

![bucket calibration set-up](https://github.com/dougalf/LolaT/blob/main/images/tests/bucket%20calibration%20set-up.jpg)

_My physical set-up_

* Take care. Water and electronics? Not friends.
* Measuring jugs to add know amounts of liquid.
* Spirit level. Actually, it doesn't matter if things slope so long as they slope the same in calibration and real world use. Easier if both are just flat.

Run [lolat/calibrate_bucket.py](https://github.com/dougalf/LolaT/blob/main/lolat/calibrate_bucket.py) from the command line and follow the instructions, adding measured amounts of fluid to your container, ten of them should give enough data points. It creates the file bucket_calibration.json which will serve as input to lolat itself.

![result of 3 calibration runs](https://github.com/dougalf/LolaT/blob/main/images/tests/calibrate%20bucket%20results.png)

_Graphed output from 3 calibration runs_

Out of curiosity I did 3 calibration runs and as you can see it's really not very accurate / consistent. I could nail it all down and spend more than €3 on the sensor but it's good enough for my purposes.