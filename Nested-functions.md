Nested functions are nested scopes inside a function that restrict the use of other variables inside them.  
They are optionally named as functions.
They are not callable.

```
func Identifier() {
   x: int = 5;
   y: int = 9;
   
   // Named scope 'PrintX'
   [x] PrintX {
       // cant use y here
       print(x);
       // print(y) error y not defined
   }

   // Named scope
   PrintXY {
       print(x);
       print(y); // Allowed
   } 
}
```
