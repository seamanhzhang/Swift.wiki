* Swift is a new programming language for iOS, OS X, and watchOS app development.

* Contants and variables must be declared before they are used.
    * declare constants with the **let** keyword.
    * declare variables with the **var** keyword.

* Declare multiple constants or multiple variables on a single line, separated by commas:
> var x = 0.0, y = 0.0, z = 0.0

* Type annotation, place a colon after the constant or variable name, followed by a space, followed by the name of the type to use:
> var name: String

* Uses string interpolation to include the name of a constant or variable as a placeholder in a longer string, and to prompt Swift to replace with the current value of that constant or variable.
> print("My name is \(name)")

* //this is comment /* this is multiple line comment */

* Swift uses _type inference_ to work out the appropriate type. 