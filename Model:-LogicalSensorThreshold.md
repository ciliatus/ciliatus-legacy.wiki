# LogicalSensorThreshold

A `LogicalSensor` can have multiple thresholds. The threshold describes a time, from which on it is active and a value range.

If a `LogicalSensor`'s raw value is not withing the currently active threshold's bounds, it will be considered as breached an create a `CriticalState`