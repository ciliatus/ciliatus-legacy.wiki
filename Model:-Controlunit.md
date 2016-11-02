# Controlunit
Namespace `app\Controlunit`

A `Controlunit` collects data from sensors and sends commands to appliances like a `Pump` or `Valve`.

Plans and software for ciliatus Controlunit based on a Raspberry PI will be available (and is partially already available) in it's seperate respository: [https://github.com/matthenning/ciliatus_controlunit](https://github.com/dasprot/ciliatus_controlunit).

## Relations

* _hasMany_ App\PhysicalSensor

## API examples
_/api/v1/controlunits_ (GET)
```
{
  "http_code": 200,
  "data": [
    {
      "id": "6441ab30-526b-11e6-b548-23b26c2fbf48",
      "name": "CU_01",
      "timestamps": {
        "created": "2016-07-25 13:26:27",
        "updated": "2016-08-12 13:50:17"
      }
    }
  ],
  "meta": {
    "pagination": {
      "total_items": 1,
      "total_pages": 1,
      "current_page": 1,
      "per_page": 10
    }
  }
}
```

_/api/v1/controlunits/6441ab30-526b-11e6-b548-23b26c2fbf48_ (GET)
```
{
  "http_code": 200,
  "data": {
    "id": "6441ab30-526b-11e6-b548-23b26c2fbf48",
    "name": "CU_01",
    "timestamps": {
      "created": "2016-07-25 13:26:27",
      "updated": "2016-08-12 13:50:17"
    }
  },
  "meta": []
}
```

_/api/v1/controlunits_ (POST)
```
{
  "http_code": 200,
  "data": {
    "id": "29fc9060-6083-11e6-b903-7f3fa6868310"
  },
  "meta": {
    "redirect": {
      "uri": "https://yourdomain.com/controlunits/29fc9060-6083-11e6-b903-7f3fa6868310/edit",
      "delay": 100
    }
  }
}
```

_/api/v1/controlunits/6441ab30-526b-11e6-b548-23b26c2fbf48_ (PUT)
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

_/api/v1/controlunits/6441ab30-526b-11e6-b548-23b26c2fbf48_ (DELETE)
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

## Configuration

_see [https://github.com/dasprot/ciliatus_controlunit/wiki/Configuration](https://github.com/dasprot/ciliatus_controlunit/wiki/Configuration)_