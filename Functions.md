* Function's definition basic form:

>     fun sayHello(personName: String) -> String {
>        return "Hello, " + personName + "!"
>     }

* Can use a tuple type as the return type for a function to return multiple values as part of one compound return value.

* Function parameters have both an _external_ parameter name and _local_ parameter name. An external parameter name is used to label arguments passed to a function call. A local parameter name is used in the implementation of the function.

* By default, the first parameter omits its external name, and the second and subsequent parameters use their local name as their external name.

>     fun someFunction(firstParameterName: Int, secondParameterName: Int) {
>        // function body
>     }

>     someFunction(1, secondParameterName: 2)