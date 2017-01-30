# Sensor readings
Namespace `app\Sensorreading`

A sensorreading represents a value of a logical sensor at a given time. Multiple sensoreadings can be grouped by a shared `group_id` for example when a humidity and temperature reading belong together or multiple sensors in one terrarium send a value of the same type (e.g. temperature_celsius) and the average should be used as the final value.


## API examples
Submitting a sensorreading:

_/api/v1/sensorreadings_ (POST)
```
{
    'group_id': <random uuid>
    'logical_sensor_id': 22c2db80-526f-11e6-a3b4-9f0c220ec948,
    'rawvalue': 23.5902932
}
```