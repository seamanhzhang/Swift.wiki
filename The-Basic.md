* Swift is a new programming language for iOS, OS X, and watchOS app development.

* Contants and variables must be declared before they are used.
    * declare constants with the **let** keyword.
    * declare variables with the **var** keyword.

* Declare multiple constants or multiple variables on a single line, separated by commas:
> var x = 0.0, y = 0.0, z = 0.0

* Type annotation, place a colon after the constant or variable name, followed by a space, followed by the name of the type to use:
> var name: String

* Uses string interpolation to include the name of a constant or variable as a placeholder in a longer string, and to prompt Swift to replace with the current value of that constant or variable.
> print("My name is \\(name)")

* //this is comment /* this is multiple line comment */

* Swift uses _type inference_ to work out the appropriate type. 

* Type aliases define an alternative name for an existing type, with the _typealias_ keywords:
> typealias AudioSample = UInt16

* Tuples group multiple values into a single compound value:
    * Can decompose a tuple's contents into separate constants or variables
    * Alternatively, access the individual element values in a tuple using index number starting at zero
    * Can name the individual elements in a tuple when the tuple is defined, and can use the element names to access the values of those elements
    
>     let http404Error = (404, "Not Found")
>     let (statusCode, statusMessage) = http404Error
>     let http200Status = (statusCode: 200, description: "OK")
>     print("the status code is \(http200Status.statusCode)")

* Use optionals where a value may be absent.
    * There is a value, and it equals x, or
    * There isn't value at all
    * The question mark (?) indicates that the value it contains is optional
    * Set an optional variable to a valueless staty by assigning it the special value **nil**
    * Access underlying value by adding an exclamation mark (!) to the end of the optional's name, know as _forced unwrapping_
    * Can use optional binding to find out whether an optional contains a value.Optional binding can be used with if and while statements to check for a value inside an optional.