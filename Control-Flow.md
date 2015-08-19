* Swift provide two kinds of loop that perform a set of statements a certain number of times:

    * The **for-in** loop performs a set of statements for each item in a sequence, such as ranges of numbers, items in array, or characters in a string.

    * The **for** loop performs a set of statements until a specific condition is met, typically by incrementing a counter each time the loop ends.

>     for var index = 0; index < 3; ++index {
>         print("index is \(index)") }

* Swift provides two kinds of **while** loop:
 
    * **while** evaluates its condition at the start of each pass through the loop.

    * **repeat-while** evaluates its condition at the end of each pass through the loop.

>     while condition {
>        statements }

>     repeat {
>         statements 
>     } while condition

* Swift's **switch** statement form:

>     switch some value to consider {
>     case value 1 :
>          respond to value 1
>     case value 2, value3 :
>          respond to value 2 or 3
>     default:
>          otherwise, do something else

* In contrast with switch statements in C and Object-C, switch statements in swift do not fall through the bottom of each case and into the next one by default. 

* Values in switch cases can be checked for their inclusion in an interval.

>     switch apronximateCount {
>     case 0:
>        naturalCount = "no"
>     case 1..<5:
>        naturalCount = "a few"
>     case 5..<12:
>        naturalCount = "several"
>     default:
>        naturalCount = "many"
>     }

* Can use tuples to test multiple values in the same switch statement:

>     let somePoint = (1, 1)
>     switch somePoint {
>     case (0,0):
>        print("(0,0) is at the origin")
>     case (_,0):
>        print("(\(somePoint.0),0) is on the x-axis")
>     case (0,_):
>        print("(0,\(somePoint.1)) is on the y-axis")
>     case (-2...2, -2...2):
>        print("(\(somePoint.0), \(somePoint.1)) is inside the box")
>     default:
>        print("(\(somePoint.0), \(somePoint.1)) is outside of the box")
>     }

* A switch case can bind the value or values it matches to temporary constants or variables, for use in the body of the case:

>     let anotherPoint = (2, 0)
>     switch anotherPoint {
>     case (let x, 0):
>        print("on the x-axis with an x value of \(x)")
>     case (0, let y):
>        print("on the y-axis with an y value of \(y)")
>     case (let x, let y):
>        print("somewhere else at (\(x), \(y))")

* A switch case can use a where clause to check for additional conditions:

>     let yetAnotherPoint = (1,-1)
>     switch yetAnotherPoint {
>     case let (x, y) where x == y:
>        print("(\(x), \(y)) is on the line x == y")
>     case let (x, y) where x == -y:
>        print("(\(x), \(y)) is on the line x == -y")
>     case let (x, y)
>        print ("(\(x), \(y)) is just some arbitrary point")
>     }

* The _continue_ statement tells a loop to stop what it is doing and start again at the beginning of the next iteration through the loop.

* The _break_ statement ends execution of an entire control flow statement immediately.

* The _fallthrough_ keyword does not check the case conditions for the switch case that it causes execution to fall into. The _fallthrough_ keyword simply causes code execution to move directly to the statements inside the next case (or default case) block, as in C's standard switch statement behaviour.

* Can mark a loop statement or conditional statement with a statement label, use break or continue to end or continue the execution of the labeled statement:

>     label name: while condition {
>        statements
>     }

* A **guard** statement, like an if statement, executes statements depending on the Boolean value of an expression. Can use a **guard** statement to require that a condition must be true in order for the code after the guard statement to be executed. Unlike an if statement, a guard statement always has an else clause - the code inside the else clause is executed if the condition is not true:

>     func greet(person: [String: String]) {
>        guard let name = person["name"] else {
>           return
>        }

>        print("Hello \(name)!")

>        guard let location = person["location"] else {
>           print("I hope the weather is nice near you.")
>           return
>        }

>        print("I hope the weather is nice in \(location).")
>     }