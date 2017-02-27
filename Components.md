# Controlunit

A `Controlunit` collects data from `LogicalSensors` and sends commands to appliances like a `Pump` or `Valve`.

Plans and software for ciliatus Controlunit based on a Raspberry Pi will be available (and is partially already available) in it's seperate respository: [https://github.com/matthenning/ciliatus_controlunit](https://github.com/dasprot/ciliatus_controlunit).

## Configuration

_see [https://github.com/dasprot/ciliatus_controlunit/wiki/Configuration](https://github.com/dasprot/ciliatus_controlunit/wiki/Configuration)_


# PhysicalSensor

A physical sensor has at least one logical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# LogicalSensor

A logical sensor belongs to a physical sensor.

For example, the AM2302 includes a humidity and a temperature sensor, meaing AM2302 is the PhysicalSensor and has two LogcalSensors.

Controlunits read data from logical sensors through physical sensors and sends the retrieved data via /sensorreading (POST).

# Pump

Pump are connected to a water source and a terrarium via e.g. a sprinkler and valves.

# Valve

Valves are supposed to be connected between a pump and a valve. This allows you to use one pump for multiple terraria.

# Generic component types

A `GenericComponentType` acts as a template to create `GenericComponent`s. You can define the name (e.g. Fan), their properties (e.g. RPM, air flow direction) and their possible states (e.g. running, stopped).

# Generic components

After you created a generic component type you can start creating generic components. When creating a new component you will be prompted to enter values for all properties you defined in it's generic component type. Action sequences will ask you to select a desired state for your new component from the possible state you defined in it's generic component type.