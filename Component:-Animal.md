# Animal
Namespace `app\Animal`


## Relations

_belongsTo_ App\Terrarium

_hasMany_ App\File

## API examples
_/api/v1/animals_ (GET)
```
{
  "http_code": 200,
  "data": [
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
    },
    {
      "id": "590577e0-526b-11e6-822a-4d6fb57392c7",
      "latin_name": "rhacodactylus ciliatus",
      "common_name": "Kronengecko",
      "display_name": "Bambi",
      "timestamps": {
        "created": "2016-07-25 13:26:08",
        "updated": "2016-08-06 17:39:55"
      },
      "terrarium_id": "4d500130-526b-11e6-9d2e-4fe16194c15d"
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

_/api/v1/controlunits/938e4030-597e-11e6-9444-ef9df51d1c6b_ (PUT)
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

_/api/v1/controlunits/938e4030-597e-11e6-9444-ef9df51d1c6b_ (DELETE)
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