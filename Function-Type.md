A function type denotes the set of all functions with the same parameter and result types.  
The value of an uninitialized variable of function type is null.  
You can initialize it with a uint64 value or a function name.

**Example code:**
```
numberInt int32 = 42
numberFloat float64 = 0.0

glFunction func(a int32, z float64) -> bool = 0X7FFFF2
result := glFunction(numberInt, numberFloat)
```

**Example code2:**
```
numberInt int32 = 42
numberFloat float64 = 0.0

myFuncType type = func(a int32, z float64) -> bool

glFunction myFuncType = anotherFunction
result := glFunction(numberInt, numberFloat)
```