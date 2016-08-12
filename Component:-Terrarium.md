# Terrarium
Namespace `app\Terrarium`


## Relations

* _hasMany_ App\PhysicalSensor
* _hasMany_ App\LogicalSensor
* _hasMany_ App\Animal
* _hasMany_ App\File

## API examples
_/api/v1/terraria_ (GET)
```
{
  "http_code": 200,
  "data": [
    {
      "id": "4d500130-526b-11e6-9d2e-4fe16194c15d",
      "name": "Terra_Bambi",
      "display_name": "Terrarium Bambi",
      "timestamps": {
        "created": "2016-07-25 13:25:49",
        "updated": "2016-07-25 13:32:33"
      }
    },
    {
      "id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5",
      "name": "Terra_Rechts",
      "display_name": "Terrarium Rechts",
      "timestamps": {
        "created": "2016-07-25 13:25:57",
        "updated": "2016-07-25 13:32:46"
      }
    },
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

_/api/v1/terraria/526ec1c0-526b-11e6-9cf1-b1d119f520a5_ (GET)
```
{
  "http_code": 200,
  "data": {
    "id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5",
    "name": "Terra_Rechts",
    "display_name": "Terrarium Rechts",
    "timestamps": {
      "created": "2016-07-25 13:25:57",
      "updated": "2016-07-25 13:32:46"
    },
    "heartbeat_ok": false,
    "physical_sensors": [
      {
        "id": "c95a9a60-54aa-11e6-ab00-81ec30e9e0f7",
        "controlunit_id": "6441ab30-526b-11e6-b548-23b26c2fbf48",
        "name": "AM2302_Rechts",
        "timestamps": {
          "created": "2016-07-25 13:48:28",
          "updated": "2016-08-12 13:53:19"
        },
        "logical_sensors": [
          {
            "id": "8a815c20-54aa-11e6-8c49-8da54de6d279",
            "physical_sensor_id": "c95a9a60-54aa-11e6-ab00-81ec30e9e0f7",
            "type": "temperature_celsius",
            "name": "Temp_Rechts",
            "rawvalue": 25.3999996185,
            "rawvalue_lowerlimit": 0,
            "rawvalue_upperlimit": 40,
            "timestamps": {
              "created": "2016-07-28 10:03:32",
              "updated": "2016-08-12 12:24:29"
            }
          },
          {
            "id": "9449ba90-54aa-11e6-bb9d-9915d1cdaec9",
            "physical_sensor_id": "c95a9a60-54aa-11e6-ab00-81ec30e9e0f7",
            "type": "humidity_percent",
            "name": "Humidity_Rechts",
            "rawvalue": 82.6999969482,
            "rawvalue_lowerlimit": 0,
            "rawvalue_upperlimit": 100,
            "timestamps": {
              "created": "2016-07-28 10:03:49",
              "updated": "2016-08-12 13:50:16"
            }
          }
        ]
      }
    ],
    "animals": [
      {
        "id": "102c44e0-5f2f-11e6-810a-ed04fd91a3ca",
        "latin_name": "deilephila elpenor",
        "common_name": "Mittlerer Weinschwärmer",
        "display_name": "Raupi",
        "timestamps": {
          "created": "2016-08-10 21:17:22",
          "updated": "2016-08-10 21:17:59"
        },
        "terrarium_id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5"
      }
    ],
    "cooked_temperature_celsius": 25.4,
    "cooked_humidity_percent": 82,
    "temperature_history": "25.2,25.2,25.2,25.2,25.2,25.2,25.2,25.2,25.2,25.2,25.2,25.3,25.3,25.3,25.3,25.3,25.3,25.3,25.3,25.3,25.3,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4,25.4",
    "humidity_history": "83.5,83.5,83.4,83.4,83.2,83.3,83.2,83.1,83.1,82.9,83,83,83,82.9,82.9,82.8,82.7,82.5,82.5,82.5,82.4,82.4,82.4,82.3,82.3,82.2,82.1,82.1,82.2,82.2,82.2,82.3,82.1,82.1,82.2,82.3,82.3,82.3,82.3,82.3,82.3,82.4,82.4,82.5,82.5,82.6,82.6,82.6,82.6,82.7,82.7",
    "temperature_trend": 0.1999988556,
    "humidity_trend": -0.8000030518,
    "temperature_ok": true,
    "humidity_ok": true,
    "state_ok": false
  },
  "meta": []
}
```

_/api/v1/terraria_ (POST)
```
{
  "http_code": 200,
  "data": {
    "id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5"
  },
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/terraria/526ec1c0-526b-11e6-9cf1-b1d119f520a5/edit",
      "delay": 100
    }
  }
}
```

_/api/v1/terraria/526ec1c0-526b-11e6-9cf1-b1d119f520a5_ (PUT)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/terraria",
      "delay": 1000
    }
  }
}
```

_/api/v1/terraria/526ec1c0-526b-11e6-9cf1-b1d119f520a5_ (DELETE)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/terraria",
      "delay": 2000
    }
  }
}
```