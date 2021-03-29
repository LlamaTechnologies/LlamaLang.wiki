The main directive tells the compiler what function is the _entry-point_ of the program.  
The function should be of type `func(int32, []string) int32` or `func() int32`.  
It is an optional directive and should be the only one in the entire module and it collides with the main function.  

```
#main
func entryPoint(argc int32, argv []string) int32 {
    ret 0
}
```