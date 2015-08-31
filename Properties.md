* Properties associate values with a particular class, structure, or enumeration. Stored properties store constant and variable values as part of an instance, whereas computed properties calculate a value.

* If create an instance of a structure and assign that instance to a constant, cannot modify the instance's properties, even if they were declared as variable properties, because structures are value types.

* A _Lazy Stored Property_ is a property whose initial value is not calculated until the first time it is used.

* Classes, structures and enumerations can define computed properties, which do not actually store a value, instead, they provide a getter and an optional setter to retrieve and set other properties and values indirectly.

* _Property observers_ observe and respond to changes in a property's value. Can add property observers to any stored properties you define, apart from lazy stored properties. Have the option to define either or both of these observers on a property:

    * willSet is called just before the value is stored.
    * didSet is called immediately after the new value is stored.

* Can also define properties that belong to the type itself, not to any one instance of that type. There will only ever be on copy of these properties, no matter how many instance of that type you create. These kinds of properties are called _type properties_.

>     class SomeClass {
>        static var storedTypeProperty = "Some value."
>        static var computedTypeProperty: Int {
>           return 27
>        }
>        class var overridableComputedTypeProperty: Int {
>           return 107
>        }
>     }