# Events

## Types

### AnimalCaresheet

Serves as a node to which all properties of a generated animal caresheets are assigned.

* **Belongs to:** Animal
* **Name:** Title
* **Value:** n/a
* **Value_Json:** n/a

### AnimalFeeding

When feeding an animal an event of this type is created. It's used to determine the last feeding and the next feeding based on feeding schedules..

* **Belongs to:** Animal
* **Name:** What was fed (e.g. crickets, etc)
* **Value:** n/a
* **Value_Json:** n/a

### AnimalWeighing

When weighing an animal an event of this type is created. It's used to determine the last weighing, the next weighing based on weighing schedules and to generate graphs.

* **Belongs to:** Animal
* **Name:** n/a
* **Value:** weight in g
* **Value_Json:** n/a

### BiographyEntry

Contains the text of a biography entry.

* **Belongs to:** Animal
* **Name:** Category name (BiographyEntryCategory)
* **Value:** Text
* **Value_Json:** n/a