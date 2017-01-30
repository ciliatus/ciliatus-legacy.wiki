# LogicalSensor
Namespace `app\LogicalSensor`

A logical sensor belongs to a physical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).