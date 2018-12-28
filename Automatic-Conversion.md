 
   For **field set** and **method call** or **[proxy](Functions#proxy)** return,lua object will be converted
   automatically according to the type.Type check ha thse same rule in 
   method deduction.If type check failed,an exception may be thrown
     
   For **primitive types**, value in its range and associated box type.
     
   For **char** type, only one-character is acceptable,and return value
   will be converted to one-character string.
   
   **Object.class** receives all values including primitive types.
   
   **Number.class** receives all primitive types and its children.
     
   For **object types**,no conversion.
     
   For **function**,like call **proxy** with only one type and one function
   provided.
     
   For **table**, if the table is convertible, it's converted by the table converter
   else it's like call **[proxy](Functions#proxy)** with **super** set to the type and methods set to 
   the table if it's valid to be converted. Additionally, generic type
   check and conversion will be performed automatically, that's to say, 'Type' such as 
   **List<Integer>**,**List<Short>** or **List<List<String>>** will be supported.
   
   Actually, the table converter is a little bit inefficient cause it needs to
   store a lua table to a c++ vector and then to a java map and finally to the object specified.
   If you really care about efficiency, avoid using table auto cast.
     
   **Userdata** is treated as integer.
      
   Note: All primitive types accept their boxed types and all boxed types
   accept their primitive types. Autobox and auto-unbox will be performed if necessary.