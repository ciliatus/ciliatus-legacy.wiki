# Properties

Properties are used as a generic storage for additional information about a Model.
The `type` field describes it's usage, `name` and `value` it's content and `belongsTo_type` and `belongsTo_id` the object it belongs to.

## Types

### AnimalCaresheetProperty

Compiled data and links for caresheets


* **Belongs to:** Event
* **Name:** Property name
* **Value:** Property name value

### AnimalFeedingSchedule

Describes the interval at which an animal should be fed a certain type of food


* **Belongs to:** Animal
* **Name:** What should be fed (e.g. crickets, etc)
* **Value:** Interval in days

### AnimalFeedingScheduleStartDate

Sets a date from which on an animal feeding schedule is supposed to be active.
Due/overdue alerts will only be generated once the start date has passed or a feeding of the same type occured after the start date.

* **Belongs to:** Property (of type AnimalFeedingSchedule)
* **Name:** n/a
* **Value:** Start date

### AnimalFeedingType

Describes a type of food which can be fed.
Properties of this type are collected to generate the selection of food when creating an animal feeding.

* **Belongs to:** System
* **Name:** Type of food
* **Value:** n/a


### AnimalWeighingSchedule

Describes the interval at which an animal should be weighed in days.


* **Belongs to:** Animal
* **Name:** n/a
* **Value:** Interval in days

### AnimalFeedingScheduleStartDate

Sets a date from which on an animal weighing schedule is supposed to be active.
Due/overdue alerts will only be generated once the start date has passed or the animal was weighed after the start date.

* **Belongs to:** Property (of type AnimalWeighingSchedule)
* **Name:** n/a
* **Value:** Start date

### BiographyEntryCategory

Stores the cateogry of a biography entry

* **Belongs to:** Event
* **Name:** Category name
* **Value:** n/a

### BiographyEntryCategoryType

Selectable category when creating a biography entry.

* **Belongs to:** System
* **Name:** Category name
* **Value:** Icon name (material icon)

### exif

Is created when uploading an image/jpeg


* **Belongs to:** File
* **Name:** exif property name
* **Value:** exif property value