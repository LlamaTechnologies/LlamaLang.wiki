There are two types of casting.
- Implicit done by the compiler by inference
- Explicit through the function `cast(T Type, value $T1) $T`


## Implicit
This works only in primitives types.  
From bigger type to smaller type it truncates the value.  
From smaller type to bigger type it zero extends.   
`NOTE:` To maintain the sign when promoting:  
```
number int8 = -128
sign bool = (1 << 7) & number
conv int32 = number
conv = conv | (sign << 31)
```
## Explicit
This works with every type in the program even user defined types.  
Example:
```
integer type = int
number uint = 541
intNum integer = cast(integer, number)
```