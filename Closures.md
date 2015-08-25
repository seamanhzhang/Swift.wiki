* _Closures_ are self-contained blocks of functionality that can be passed around and used in code.

* Closures can capture and store references to any constants and variables from the context in which they are defined.

* Closures take one of three forms:

    * Global functions are closures that have a name and do not capture any values.

    * Nested functions are closures that have a name and can capture values from their enclosing function.

    * Closure expressions are unnamed closures written in a lightweight syntax that can capture values from their surrounding context.

* Closure expression syntax has the following general form:

>    { (Parameters) -> return type in 
>       statements
>    }

* A closure can capture constants and variables from the surrounding context in which it is defined. The closure can then refer to and modify the values of those constants and variables from within its body, even if the original scope that defined the constants and variables no longer exists.

* Functions and closures are _reference_ types.