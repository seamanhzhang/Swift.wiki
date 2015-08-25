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