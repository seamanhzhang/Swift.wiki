## Arrays, Sets and Dictionary

<br/>

* An array stores values of the same type in an ordered list. The same value can appear in an array multiple times at different positions.

* Iterating over an array with the for-in loop:
    
>     for item in shoppingList {

>       print(item)

>     }

>     for (index, value) in enumerate(shoppingList) {

>       print("Item \(index+1): \(value)")

>     }

* A set stores distinct values of the same type in a collection with no defined ordering.

* A type must be hashable in order to be stored in a set.

* The type of a swift set is written as Set<Element>, where Element is the type that the set is allowed to store.

>     var favoriteGenres : Set<String> = ["Rock", "Classical", "Hip hop"]

or

>     var favoriteGenres  : set = ["Rock", "Classical", "Hip hop"]

* A dictionary stores associations between keys of the same type and values of the same type in a collection with no defined ordering.

* The type of a Swift dictionary is written in full as Dictionary<Key, Value>, shorthand form as [Key:Value].

>     var nameOfIntegers = [Int:String]()

* The updateValue(_:forKey:) method can set or update the value for a particular key, and return the old value after performing an update:

>     if let oldValue = airports.updateValue("Dublin Airport", forKey: "DUB") {
>        print("The old value for DUB was \(oldValue).")
>     }