# Generic component types

A `GenericComponentType` acts as a template to create `GenericComponent`s. You can define the name (e.g. Fan), their properties (e.g. RPM, air flow direction) and their possible states (e.g. running, stopped).

# Generic components

After you created a generic component type you can start creating generic components. When creating a new component you will be prompted to enter values for all properties you defined in it's generic component type. Action sequences will ask you to select a desired state for your new component from the possible state you defined in it's generic component type.

# Pump

Pump are connected to a water source and a terrarium via e.g. a sprinkler and valves.

# Valve

Valves are supposed to be connected between a pump and a valve. This allows you to use one pump for multiple terraria.