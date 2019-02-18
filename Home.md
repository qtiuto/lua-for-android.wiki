
#### Restrict

  Make sure your code won't keep more than 10000 java object in global table or referred by global table.
  Jni actually has global reference number limit (51200) and to avoid meeting this limit. I set a custom
  limit for the number of java object a lua state can hold.
     
#### [Functions](Functions)
  * **[import](Functions#import)**
 
  * **[using](Functions#using)**
  
  * **[new](Functions#new)** 
      
  * **[newArray](Functions#newArray)**  

  * **[class](Functions#class)**  
  
  * **[super](Functions#super)**
     
  * **[typeof](Functions#typeof)**
             
  * **[instanceof](Functions#instanceof)**  

  * **[sync](Functions#sync)**  
  
  * **[object](Functions#object)**  

  * **[unbox](Functions#unbox)**
 
  * **[charString](Functions#charString)**  
 
  * **[charValue](Functions#charValue)**  
  
  * **[try](Functions#try)**    
       
  * **[throw](Functions#throw)**  
      
  * **[proxy](Functions#proxy)** 

#### [Custom Features](Custom-Features)
  
#### [Multi-thread Support](Multi-thread-Support)
    
#### [Member Access](Member-Access)
      
#### [Type Specification](Type-Specification)
     
#### [Method Deduction](Method-Deduction)
  
#### [Automatic Conversion](Automatic-Conversion)
            
#### [Module Name in Lua](Module-Name-in-Lua)

#### [Some utils](Some-utils)  
  
#### [ScriptContext Api](ScriptContext-Api)

#### [ClassBuilder Api](ClassBuilder-Api)
 
#### [LUA FILE SYSTEM API](LUA-FILE-SYSTEM-API)

#### [LUA FFI API](https://github.com/qtiuto/luaffi/blob/master/README.md)

#### [luasec](https://github.com/brunoos/luasec/wiki)

#### [luasocket](https://github.com/diegonehab/luasocket)

#### More     
   For more information,see [java doc](https://qtiuto.github.io/lua-for-android).