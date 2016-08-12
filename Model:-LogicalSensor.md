# LogicalSensor
Namespace `app\LogicalSensor`

A logical sensor belongs to a physical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

## Relations

* _belongsTo_ App\PhysicalSensor
* _hasMany_ App\LogicalSensorThreshold
* _hasMany_ App\Sensorreading

## API examples
_/api/v1/logical_sensors_ (GET)
```
{
  "http_code": 200,
  "data": [
    {
      "id": "9c1da130-54aa-11e6-9856-71ab0a10512a",
      "physical_sensor_id": "cecd89a0-54aa-11e6-97ee-13186da298c6",
      "type": "temperature_celsius",
      "name": "Temp_Felina",
      "rawvalue": 25.6000003815,
      "rawvalue_lowerlimit": 0,
      "rawvalue_upperlimit": 40,
      "timestamps": {
        "created": "2016-07-28 10:04:02",
        "updated": "2016-08-12 12:14:54"
      },
      "icon": "memory",
      "url": "https://dev-43256.ciliatus.io/logical_sensors/9c1da130-54aa-11e6-9856-71ab0a10512a"
    },
    {
      "id": "a762c390-54aa-11e6-a25d-c18b190c16f3",
      "physical_sensor_id": "cecd89a0-54aa-11e6-97ee-13186da298c6",
      "type": "humidity_percent",
      "name": "Humidity_Felina",
      "rawvalue": 75.5999984741,
      "rawvalue_lowerlimit": 0,
      "rawvalue_upperlimit": 100,
      "timestamps": {
        "created": "2016-07-28 10:04:21",
        "updated": "2016-08-12 13:53:18"
      },
      "icon": "memory",
      "url": "https://dev-43256.ciliatus.io/logical_sensors/a762c390-54aa-11e6-a25d-c18b190c16f3"
    }
  ],
  "meta": {
    "pagination": {
      "total_items": 2,
      "total_pages": 1,
      "current_page": 1,
      "per_page": 10
    }
  }
}
```

_/api/v1/logical_sensors/a762c390-54aa-11e6-a25d-c18b190c16f3_ (GET)
```
{
  "http_code": 200,
  "data": {
    "id": "a762c390-54aa-11e6-a25d-c18b190c16f3",
    "physical_sensor_id": "cecd89a0-54aa-11e6-97ee-13186da298c6",
    "type": "humidity_percent",
    "name": "Humidity_Felina",
    "rawvalue": 75.5999984741,
    "rawvalue_lowerlimit": 0,
    "rawvalue_upperlimit": 100,
    "timestamps": {
      "created": "2016-07-28 10:04:21",
      "updated": "2016-08-12 13:53:18"
    }
  },
  "meta": []
}
```

_/api/v1/logical_sensors_ (POST)
```
{
  "http_code": 200,
  "data": {
    "id": "a762c390-54aa-11e6-a25d-c18b190c16f3"
  },
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/logical_sensors/a762c390-54aa-11e6-a25d-c18b190c16f3/edit",
      "delay": 100
    }
  }
}
```

_/api/v1/logical_sensors/a762c390-54aa-11e6-a25d-c18b190c16f3_ (PUT)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/logical_sensors",
      "delay": 1000
    }
  }
}
```

_/api/v1/logical_sensors/a762c390-54aa-11e6-a25d-c18b190c16f3_ (DELETE)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/logical_sensors",
      "delay": 2000
    }
  }
}
```