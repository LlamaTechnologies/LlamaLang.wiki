A namespace is a named and possibly empty sequence of declarations within matching brace brackets.  
All declarations are nested so to refer to them we should use the `.` (dot) operator.  
```
namespace MyNamespace {
   x int
}

func useX() {
   print(MyNamespace.x)
}
```

To use the content of a namespace without specifying use the keyword: `using`
```
func useX() {
   using MyNamespace
   print(x)
}
```

Nested namespaces
```
namespace MyNamespace {
    namespace MyNamespaceInner {
       x int
    }
}

namespace MyNamespace.MyNamespaceInner {
   x int
}
```
## Implementation
Every symbol in a namespace is declared in IR language as `namespace_symbol`  
and if it is inside nested namespaces `namespcaeoutter_namespaceinner_symbol`