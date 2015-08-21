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

* A variadic parameter accepts zero or more values of a specified type. The values passed to a variadic parameter are made available within the function's body as an array of the appropriate type.

>     func sumAll(numbers: Double...) -> Double {
>        var total: Double = 0
>        for number in numbers {
>           total += number
>        }
>        return total
>     }

>     sumAll(1,2,3,4) //return value is 9

* Function parameters are constants by default.

* Define variable parameters by prefixing the parameter name with the keyword _var_; variable parameters can be changed in function body, don't change the parameters'  original value.

* Define in-out parameters by prefixing the parameter name with the keyword _inout_, can modify original parameters's value, and persist after the function call had ended.

* Every function has a specific function type, made up of the parameter types and the return type of the function. For example: (Int, Int) -> Int, () -> void, (String, Int) -> String, etc.

* Use function types just like any other types in Swift. Can define a constant or variable to be of a function type and assign an appropriate function to that variable; can use a function type as a parameter type for another function; can use a function type as the return type of another function.

* Can also define functions inside the bodies of other functions, know as nested functions. Nested functions are hidden from the outside world by default, but can still be called and used by their enclosing function. An enclosing function can also return one of its nested functions to allow the nested function to be used in another scope.