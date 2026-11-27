# Built-in types

Each built-in type of Cx is one C++ type with a fixed size. The integer keywords of C# are the `<cstdint>` types. All built-in types are structs: a copy copies the value.

| Cx keyword | C++ type | Size in bits |
| --- | --- | --- |
| `bool` | `bool` | 8 |
| `sbyte` | `std::int8_t` | 8 |
| `byte` | `std::uint8_t` | 8 |
| `short` | `std::int16_t` | 16 |
| `ushort` | `std::uint16_t` | 16 |
| `int` | `std::int32_t` | 32 |
| `uint` | `std::uint32_t` | 32 |
| `long` | `std::int64_t` | 64 |
| `ulong` | `std::uint64_t` | 64 |
| `nint` | `std::intptr_t` | The size of a pointer |
| `nuint` | `std::uintptr_t` | The size of a pointer |
| `float` | `float` | 32 |
| `double` | `double` | 64 |
| `char` | `char` | 8 |
| `char16` | `ushort` | 16 |
| `char32` | `uint` | 32 |
| `wchar` | `wchar_t` | Platform-defined |
| `void` | `void` | None |

Three keywords are aliases and not new types:

| Cx keyword | Meaning |
| --- | --- |
| `string` | `std.string`, or the string type that the project selects |
| `string_ptr` | `readonly char*` |
| `object` | `Object`, the base of each Cx class that has no C++ base. It is not a base of structs or of C++ types |

`char` is the C++ `char`: one byte of a `string`. It is not a 16-bit UTF-16 unit as in C#. Cx has no `decimal` and no `dynamic`.

## C++ types without a keyword

A C++ signature can use a fundamental type that is not in the table. The rule has two steps:

1. If the C++ type is the same type as a `<cstdint>` type on the platform, it shows as the Cx keyword. Example: C++ `int` shows as `int`.
2. If it is a different type, it shows under a built-in alias. The alias is that exact C++ type.

| C++ type | Alias in Cx |
| --- | --- |
| `long`, `unsigned long` | `c_long`, `c_ulong` |
| `long long`, `unsigned long long` | `c_longlong`, `c_ulonglong` |
| `long double` | `c_longdouble` |
| `wchar_t`, `char8_t`, `char16_t`, `char32_t` | The same names |

The result depends on the platform, as in C++. On 64-bit Linux, `std::int64_t` is `long`, so C++ `long` shows as `long` and C++ `long long` shows as `c_longlong`. On 64-bit Windows, `std::int64_t` is `long long`, so C++ `long` shows as `c_long`.

A C++ type alias, for example `std.size_t`, is available under its name. It is the same type as its target.

## Arithmetic and conversions

Cx uses the C# rules. Each case that is undefined in C++ has a defined result in Cx.

| Case | Rule in Cx |
| --- | --- |
| Implicit conversion between numbers | Only when no value can be lost. A conversion that can lose a value needs a cast |
| Integer types with the same size and sign, for example `long` and `c_longlong` | Implicit in the two directions |
| Arithmetic on types smaller than `int` | The operands become `int` first |
| `int` with `uint` | The result is `long`. In C++, it is `unsigned` |
| `long` with `ulong` | Compile error. A cast selects the type |
| Integer overflow | Wraps. In a `checked` block, it throws `OverflowException` |
| Integer division by zero | Throws `DivideByZeroException` |
| Shift by a count that is too large | The count wraps to the width of the type |
| Cast from a floating-point value that is out of range | The nearest integer value in range. NaN gives 0 |
| `bool` | Only `true` and `false`. No implicit conversion from a number or a pointer |

`default` gives zero for each built-in type.

## Number literals

A number literal without a suffix has a value but no type. It carries no size and no sign. The context gives the type.

| Literal | Examples | Type |
| --- | --- | --- |
| Integer without a suffix | `1`, `0xFF`, `0b1010`, `1_000` | From the context: an integer type or a floating-point type that can hold the value |
| Real number without a suffix | `1.2`, `1e3` | From the context: `float` or `double` |
| Suffix `f` | `1.2f`, `1f` | `float` |
| Suffix `d` | `1.2d`, `1d` | `double` |
| Suffix `u` | `1u` | An unsigned integer type. The size comes from the context |
| Suffix `l` (proposed) | `1l` | `long` |
| Suffix `ul` (proposed) | `1ul` | `ulong` |

```csharp
float f = 1.2;            // 1.2 is a float
double d = 1.2;           // 1.2 is a double
byte b = 200;             // 200 is a byte
ulong big = 1 << 40;      // exact: a literal has no size
float half = f * 0.5;     // 0.5 gets the type of 'f'
uint next = count + 1;    // 'count' is a uint, so 1 is a uint

byte bad = 300;           // compile error: the value does not fit
uint neg = -1;            // compile error: the value does not fit
int whole = 1.5;          // compile error: a real number is not an integer
```

Six rules apply:

1. **Context.** The type comes from the declared type of the variable, field, parameter, or result. In an operation with a typed operand, the literal gets the type of that operand.
2. **Fit.** The value must be in the range of the type. If it is not, the compiler gives an error. A real number literal converts only to `float` or `double`.
3. **Literal arithmetic.** The compiler calculates an expression that has only literals exactly, without a size. Integer division drops the fraction: `1 / 2` is 0, and `1.0 / 2` is 0.5.
4. **No context.** With `var`, an integer literal is `int`, or `long` if the value does not fit. A real number literal is `double`. A `u` literal is `uint`, or `ulong` if the value does not fit.
5. **Overloads.** The compiler first tries the type of rule 4. If no overload takes that type and only one overload can take the literal, the compiler selects that overload. In all other cases, a suffix or a cast is necessary.
6. **Typed values.** These rules are only for literals. A typed value follows the conversion table above: `float x = someDouble;` stays a compile error.

The suffixes `l` and `ul` are a proposal. They are necessary when no context gives 64 bits, for example in a shift by a variable: `1l << n`. Without them, that code needs a cast: `(long)1 << n`. A suffix can be in upper case or lower case.

