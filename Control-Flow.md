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