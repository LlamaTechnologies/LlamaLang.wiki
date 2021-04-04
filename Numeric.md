A numeric type represents sets of integer or floating-point values.  
The predeclared architecture-independent numeric types are:
```
uint8       the set of all unsigned  8-bit integers (0 to 255)
uint16      the set of all unsigned 16-bit integers (0 to 65535)
uint32      the set of all unsigned 32-bit integers (0 to 4294967295)
uint64      the set of all unsigned 64-bit integers (0 to 18446744073709551615)

int8        the set of all signed  8-bit integers (-128 to 127)
int16       the set of all signed 16-bit integers (-32768 to 32767)
int32       the set of all signed 32-bit integers (-2147483648 to 2147483647)
int64       the set of all signed 64-bit integers (-9223372036854775808 to 9223372036854775807)

float32     the set of all IEEE-754 32-bit floating-point numbers
float64     the set of all IEEE-754 64-bit floating-point numbers

byte        alias for uint8
int         alias for int64
uint        alias for uint64
char        alias for int8
wchar       alias for uint16
uchar       alias for uint32
```
# Numeric Literals
```
binary int8 = 0b1011   // it fill up the higher part with 0s
hex    uint = 0xFF0B  // starts with 0x or 0X
oct    int  = 055     // starts with 0

i8   int8   = -127b
ui8  uint8  = 255ub      // can be ub or bu to represent unsigned byte
i16  int16  = -097w
ui16 uint16 = 0xF5A2uw   // can be uw or wu to represent unsigned word
i32  int32  = -74_581l   // big numbers can be separated into 3 digits number chunks with _
ui32 uint32 = 474_581ul  // can be ul or lu to represent unsigned long
i64  int64  = 65478      // by default uint64 is the one used to store integer literals
ui64 uint64 = 65478u

f32 float32 = 9e+6f // ends with f
f64 float64 = -9e-3 // by default float64 is used to store floating points literals

ascii char  = A'H'
utf   wchar = W'H'
utf32 uchar =  'H'  // by default uint32 is used to store characters
```