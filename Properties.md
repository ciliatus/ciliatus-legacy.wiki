# Properties

Properties are used as a generic storage for additional information about a Model.
The `type` field describes it's usage, `name` and `value` it's content and `belongsTo_type` and `belongsTo_id` the object it belongs to.

## Types

### AnimalFeeding

Is created when adding an animal feeding.


* **Belongs to:** Animal
* **Name:** What was fed (e.g. crickets, etc)
* **Value:** n/a


### AnimalFeedingSchedule

Describes the interval an animal should be fed a certain type of food


* **Belongs to:** Animal
* **Name:** What should be fed (e.g. crickets, etc)
* **Value:** Interval in days

### AnimalFeedingType

Describes a type of food which can be fed


* **Belongs to:** Animal
* **Name:** Type of food
* **Value:** n/a

### exif

Is created when uploading an image/jpeg


* **Belongs to:** File
* **Name:** exif property name
* **Value:** exif property value