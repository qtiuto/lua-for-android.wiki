### Restrict

  Make sure your code won't keep more than 10000 java object in global table or referred by global table.
  Jni actually has global reference number limit (51200) and to avoid meeting this limit. I set a custom
  limit for the number of java object a lua state can hold.
     
### [Functions](Functions)
  * **[import](Functions#import)**:
 
  * **[using](Functions#using)**:
  
  * **[new](Functions#new)**: 
      
  * **[newArray](Functions#newArray)**:  

  * **[Type](Functions#Type)**:  
  
  * **[super](Functions#super)**
     
  * **[typeof](Functions#typeof)**
             
  * **[instanceof](Functions#instanceof)**:  

  * **[sync](Functions#sync)**:  
  
  * **[object](Functions#object)**:  

  * **[unbox](Functions#unbox)**
      
  * **[charString](Functions#charString)**:  
 
  * **[charValue](Functions#charValue)**:  
  
  * **[try](Functions#try)**:    
       
  * **[throw](Functions#throw)**:  
      
  * **[proxy](Functions#proxy)**: 
