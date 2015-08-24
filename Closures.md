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