A variable is a storage location for holding a value. The set of permissible values is determined by the variable's type.
```
x : T         // x has garbage value and has static type T
v : *T        // v has value null and has static type *T(pointer of type T)
i : var = 42  // i has value 42 and inferred static type int
j : int = i   // j has value 42 and static type int
```