# LolaT
Liquid Observer: Level, Alert, Trend.

Calculate the water depth in a bucket. Graph the level over time. Send an email alert if the bucket needs emptying.

## Background
We've got a hole in our roof. The rainwater is collecting in a bucket while I arrange the fix. It's a nice project to build a system to monitor the water level in the bucket. I'm curious - how does the level vary? I'd also like an alert if the bucket is getting full.

It's been a while since I did any proper tech projects. As a learning exercise I'm overdoing it on the testing, CI/CD, docs etc.

## Hardware
* [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/?resellerType=home) with 4 GB RAM.
* [Ultrasonic Ranging Module](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) - HC-SR04.
* Breadboard, jumper cables and resistors to connect them.
* Holder for the ultrasonic module.
* Bits of wood to mount the module over the bucket.

## Software / services
* [InfluxDB](https://www.influxdata.com/) - time series database.
* [Grafana](https://grafana.com/) - data display.
* [Github](https://github.com/users/dougalf/projects/1) - source code control and documentation.
* [Python](https://www.python.org/) - code.

## Thanks to
Gus at PiMyLifeUp who [describes](https://pimylifeup.com/raspberry-pi-distance-sensor/) how to set the hardware up.

## What's in a name?
LolaT is a backronym from my favourite car, the beautiful Lola T70.

![](https://github.com/dougalf/LolaT/blob/main/images/Lola%20T70%20Zandvoort%20edit.png)

