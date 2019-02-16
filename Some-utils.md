The module is named 'jutils', 

* classBuilder 

    a field stands for the class builder type.

    e.g.
    ```lua
    local jutils= require 'jutils'
    print(jutils.classBuider.declare().build())
    ```

* toTable 
   
   a function that convert the given java map or list to table. Boxed keys are always unboxed.
e.g.
    ```lua
    local jutils= require 'jutils'
    print(jutils.toTable(object({1,3,5})))
    ```
