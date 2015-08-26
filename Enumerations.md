* An enumeration defines a common type for a group of related values and enables you to work with these values in a type-safe way within your code.

>     enum CompassPoint {
>        case North
>        case South
>        case East
>        case West
>     }

>     var directionToHead = CompassPoint.West
>     directionToHead = .East

* Can define swift enumerations to store associated values of any given type, and the value types can be different for each member of the enumeration if needed.

>     enum Barcode {
>        case UPCA(Int, Int, Int, Int)
>        case QRCode(String)
>     }

>     var productBarcode = Barcode.UPCA(8, 85909, 51226, 3)
>     productBarcode = .ORCode("ABCDEFG")

* As an alternative to associated values, enumeration members can come prepopulated with default values (called raw values), which are all of the same type.

>     enum ASCIIControlCharacter: Character {
>        case Tab = "\t"
>        case LineFeed = "\n"
>        case CarriageReturn = "\r"
>     }

* Swift can automatically assign the raw values; when integers are used for raw values, the implicit value for each member is one more than the previous member; when strings are used for raw values, the implicit value for each member is the text of that member's name.

>     enum Planet : Int {
>        case Mercury = 1, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune
>     }

>     enum CompassPoint: String {
>        case North, South, East, West
>     }

* Can access the raw value of an enumeration member with its rawValue property:

>     let earthsOrder = Planet.Earth.rawValue   // 3
>     let sunsetDirection = CompassPoint.West.rawValue // "West"

* If define an enumeration with a raw-value type, the enumeration automatically receives an initializer that takes a value of the raw value's type (as a parameter called rawValue) and returns either an enumeration member or nil.

>     let possiblePlanet = Planet(rawValue: 7)
>     // possiblePlanet is of type Planet? and equals Planet.Uranus

* A _recursive enumeration_ is an enumeration that has another instance of the enumeration as the associated value for one or more of the enumeration members. Indicate that an enumeration member is recursive by writing _indirect_ before it.

>     enum ArithmeticExpression {
>        case Number(Int)
>        indirect case Addition(ArithmeticExpression, ArithmeticExpression)
>        indirect case Multiplication(ArithmeticExpression, ArithmeticExpression)
>     }