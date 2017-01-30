# PhysicalSensor
Namespace `app\PhysicalSensor`

A physical sensor has at least one logical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# LogicalSensor
Namespace `app\LogicalSensor`

A logical sensor belongs to a physical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# LogicalSensorThreshold

A `LogicalSensor` can have multiple thresholds. The threshold describes a time, from which on it is active and a value range.

If a `LogicalSensor`'s raw value is not withing the currently active threshold's bounds, it will be considered as breached an create a `CriticalState`