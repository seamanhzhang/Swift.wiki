* Properties associate values with a particular class, structure, or enumeration. Stored properties store constant and variable values as part of an instance, whereas computed properties calculate a value.

* If create an instance of a structure and assign that instance to a constant, cannot modify the instance's properties, even if they were declared as variable properties, because structures are value types.

* A _Lazy Stored Property_ is a property whose initial value is not calculated until the first time it is used.

* Classes, structures and enumerations can define computed properties, which do not actually store a value, instead, they provide a getter and an optional setter to retrieve and set other properties and values indirectly.
