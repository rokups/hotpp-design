# Differences from C#

Cx keeps the C# grammar for declarations, statements, expressions, properties, lambdas, `foreach`, pattern tests, and `try`/`catch`/`finally`. It adds one construct and changes seventeen rules.

| Area | C# | Cx |
| --- | --- | --- |
| Header import | Not available | `using "header.h";` (the one new construct) |
| Memory | Tracing garbage collector | Reference counts and immediate destructors |
| Null | Warnings | An implicit check at each use, which throws. No `!` operator |
| Pointers | Only in `unsafe` | For a struct: access in safe code with `.`, and no `->`. Arithmetic, index, and casts in `unsafe`. A class needs no pointer form |
| Generics | Run-time generics | Templates |
| `readonly` | Struct methods and `ref readonly` | Also class methods and pointer targets |
| Struct inheritance | Not available | A struct can derive from a C++ struct. A conversion of a value to its base type is an error |
| `string` | An immutable class, UTF-16 | An alias of `std.string`: a value that you can change, with the C++ member functions |
| Exceptions | Class objects | Struct values on the C++ mechanism |
| Fixed arrays | Fixed buffers, only in unsafe structs | T\[N\], a value type with index checks |
| Readonly borrow | ref readonly var x = ref f() | `out var x = f()`. `in` is for parameters, and `out` is for results and locals |
| String interpolation | The .NET format text, for example {speed:F2} | The format text of std::format or fmt, for example {speed:.2f} |
| Attributes | Run-time metadata on each declaration, with full reflection. Bit operators work on each enum | Three kinds: compiler, C++, and user attributes. User attributes are on types only. Bit operators need `[Flags]` |
| Access modifiers | Seven levels, which include protected internal, private protected, and file | Four levels: public, protected, private, and internal |
| Construction | Field initializers, then the base constructor. A virtual call in a constructor goes to the most derived type | The C++ order: the base constructor, then the field initializers. A virtual call goes to the type under construction |
| char | A UTF-16 unit, 16 bits | The C++ char, 8 bits |
| Base types | One base class and any number of interfaces. An interface is a separate kind of type | Any number of bases, as in C++, with one counted base at most. An interface is a class with a compile-time check |
| Number literals | Each literal has a type: 1 is int, and 1.2 is double. float f = 1.2; is an error | A literal without a suffix has no type. The context gives the type. float f = 1.2; is correct |

New library types: `Weak<T>`, `Box<T>`. Built-in aliases: `string` for `std.string`, and `string_ptr` for `readonly char*`. `std.move` is a C++ function that the compiler knows.

Not in version 1: the `using` statement, finalizers, reflection of members, `dynamic`, `decimal`, query syntax, `async`/`await`, `record`, and the conversion of a struct to `object`.

