# JSON Tokens

the JSON tokens are how this library gets the requred information needed to generate your .py file.

| Token    | Documentation |
| -------- | ------- |
| dllDir      | [click here](#dlldir)      |
| projName    | [click here](#projname)    |
| description | [click here](#description) |
| funcs       | [click here](#funcs)       |
| class       | [click here](#class)       |

## dllDir
the ` "dllDir" ` token is the path to your shared library you want to wrap. 

*Example*
``` json
{
    "dllDir": "path/to/your/library.dll"
}
 ```

*output*
``` Python
Lib = ctypes.CDLL("path/to/your/library.dll")
```



## projName
the ` projName ` token is the name you want your wrapper to be called. this will set the name of your .py file and your lib object inside of the file as well

 *Example*
``` json
{
    "projName": "MyLibrary"
}
```

*output*
``` Python
#MyLibrary.py
MyLibrary = ctypes.CDLL("path/to/your/library.dll")
```

## description

the ` description ` token creates a doc string inside of your .py file for others to see.
 
*Example*
``` json
{
    "description": "This is a wrapper for my shared library"
}
```

*output*
``` Python
""" This is a wrapper for my shared library """
```

## funcs
the ` funcs ` token is a list of functions you want to wrap.

for each function, it needs a 
- `name`  : the name of the function in the shared library
- `params`: list of ctypes arguments (see [Function Params And Returns](#funcs-params-and-returns))
- `return`: the ctypes return type (see [Function Params And Returns](#funcs-params-and-returns))

the library will always generate a Python method implimentation in your .py file
if required, it will also generate a function signiture as well. (only if there are args or return type)

*function example*
``` C++
extern "C"
{
    __declspec(dllexport) int add(int a, int b);
}
```

*Example*
``` json
{
    "funcs": [
        {
            "name": "add",
            "params": ["c_int", "c_int"],
            "return": "c_int"
        }
    ]
}
```

*output*
``` Python
''' Func add '''
MyLibrary.add.argtypes = [ctypes.c_int, ctypes.c_int] # Function sig
MyLibrary.add.restype = ctypes.c_int                  # Function sig
def add(c_intA, c_intB):                              # Method Def
    return MyLibrary.add(c_intA, c_intB)
```

#### Funcs Params And Returns
`params` is a list of ctypes argument types.
`return` is a single ctypes return type.

if `params` is none, then it should be `[" "]` 
<br>
if `return` is none, then it should be `" "`

<div style="display: flex;">
<div style="flex: 1; padding-right: 20px;">

- `c_bool` : `bool`
- `c_char` : `char`
- `c_wchar` : `wchar_t`
- `c_byte` : `char` (signed)
- `c_ubyte` : `unsigned char`
- `c_short` : `short`
- `c_ushort` : `unsigned short`
- `c_int` : `int`
- `c_uint` : `unsigned int`
- `c_long` : `long`
- `c_ulong` : `unsigned long`
- `c_longlong` : `long long`
- `c_ulonglong` : `unsigned long long`
- `c_float` : `float`
- `c_double` : `double`
</div>
<div style="flex: 1;">

- `c_longdouble` : `long double`
- `c_char_p` : `char *`
- `c_wchar_p` : `wchar_t *`
- `c_void_p` : `void *`
- `c_size_t` : `size_t`
- `c_ssize_t` : `ssize_t`
- `c_int8` : `int8_t`
- `c_uint8` : `uint8_t`
- `c_int16` : `int16_t`
- `c_uint16` : `uint16_t`
- `c_int32` : `int32_t`
- `c_uint32` : `uint32_t`
- `c_int64` : `int64_t`
- `c_uint64` : `uint64_t`
</div>
</div>

*Example*
``` json
{
    "funcs": [
        {
            "name": "add",
            "params": ["c_int", "c_int"],
            "return": "c_int"
        }
    ]
}
```

**If Empty** <br>
*function example*
``` C++
extern "C"
{
    // No return, No params
    __declspec(dllexport) void say_hi()
    {
        printf("Hi\n");
    }
}
```
*Example*
``` json
{
    "funcs": [
        {
            "name": "say_hi",
            "params": [" "],
            "return": " "
        }
    ]
}
```

## class
the `class` token is a list of classes.<br>
for each class, it needs:
- `name` : the name of the class
- `mfuncs` : a list of member functions (Same format as [funcs](#funcs))