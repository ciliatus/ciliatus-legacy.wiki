# Animal
Namespace `app\Animal`


## Relations

* _belongsTo_ App\Terrarium
* _hasMany_ App\File

## API examples
_/api/v1/animals_ (GET)
```
{
  "http_code": 200,
  "data": {
    "id": "590577e0-526b-11e6-822a-4d6fb57392c7",
    "latin_name": "",
    "common_name": "Kronengecko",
    "display_name": "Bambi",
    "birth_date": "15.08.2015",
    "death_date": null,
    "gender": "",
    "terrarium_id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5",
    "timestamps": {
      "created": "2016-07-25 13:26:08",
      "updated": "2016-12-09 16:42:01"
    },
    "icon": "pets",
    "url": "https://dev-43256.ciliatus.io/animals/590577e0-526b-11e6-822a-4d6fb57392c7",
    "terrarium": {
      "id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5",
      "name": "TerraBueroM",
      "display_name": "Terrarium Bambi",
      "notifications_enabled": true,
      "created_at": "2016-07-25 13:25:57",
      "updated_at": "2016-12-21 16:23:08",
      "humidity_critical": false,
      "temperature_critical": false,
      "heartbeat_critical": false,
      "cooked_humidity_percent": 72,
      "cooked_temperature_celsius": 26.3
    },
    "age_value": 16,
    "age_unit": "months",
    "gender_icon": "genderless",
    "last_feeding": {
      "name": "Fruchtbrei",
      "value": "",
      "timestamps": {
        "created": {
          "date": "2016-12-19 00:14:33.000000",
          "timezone_type": 3,
          "timezone": "Europe/Berlin"
        },
        "diff": {
          "value": 2,
          "unit": "days"
        }
      }
    },
    "feedings": [
      {
        "id": "bc93cac0-c577-11e6-9f1a-19c56dba4a66",
        "type": "Fruchtbrei",
        "amount": "",
        "timestamps": {
          "created": "2016-12-19 00:14:33",
          "updated": "2016-12-19 00:14:33",
          "created_diff": {
            "days": 2,
            "hours": 64,
            "minutes": 3849
          },
          "updated_diff": {
            "days": 2,
            "hours": 64,
            "minutes": 3849
          }
        },
        "icon": "",
        "url": ""
      }
    ],
    "feeding_schedules": [
      {
        "id": "ff503750-c5ed-11e6-8f57-11bdb1f38cda",
        "type": "Fruchtbrei",
        "interval_days": "7",
        "due_days": 0,
        "timestamps": {
          "created": "2016-12-19 14:21:06",
          "updated": "2016-12-19 14:21:06",
          "next": null
        },
        "icon": "",
        "url": ""
      }
    ]
  },
  "meta": []
}
```

_/api/v1/animals/102c44e0-5f2f-11e6-810a-ed04fd91a3ca_ (GET)
```
{
  "http_code": 200,
  "data": {
    "id": "102c44e0-5f2f-11e6-810a-ed04fd91a3ca",
    "latin_name": "deilephila elpenor",
    "common_name": "Mittlerer Weinschwärmer",
    "display_name": "Raupi",
    "timestamps": {
      "created": "2016-08-10 21:17:22",
      "updated": "2016-08-10 21:17:59"
    },
    "terrarium_id": "526ec1c0-526b-11e6-9cf1-b1d119f520a5"
  },
  "meta": []
}
```

_/api/v1/animals_ (POST)
```
{
  "http_code": 200,
  "data": {
    "id": "938e4030-597e-11e6-9444-ef9df51d1c6b"
  },
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/controlunits/938e4030-597e-11e6-9444-ef9df51d1c6b/edit",
      "delay": 100
    }
  }
}
```

_/api/v1/animals/938e4030-597e-11e6-9444-ef9df51d1c6b_ (PUT)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/controlunits",
      "delay": 1000
    }
  }
}
```

_/api/v1/animals/938e4030-597e-11e6-9444-ef9df51d1c6b_ (DELETE)
```
{
  "http_code": 200,
  "data": [],
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/controlunits",
      "delay": 2000
    }
  }
}
```