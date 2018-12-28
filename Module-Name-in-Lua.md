The module java is loaded once the lua state initialize with
   all its members exported to the global table if you specified
   **importAllFunctions** (default true) in the constructor of [ScriptContext](https://qtiuto.github.io/lua-for-android/Chinese/com/oslorde/luadroid/ScriptContext.html).
   And the global value **java** refers to the table. Note that
   **java.type** is exported as **[Type](Functions#Type)** to avoid conflict.
   e.g.
   
   
   ```lua
     print(java.type == Type)--true
     print(java.import == import)--true
     print(java.new == new)--true