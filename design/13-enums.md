# Enums

Cx has the `enum` of C#, and each Cx enum is a C++ `enum class`. A C++ enum shows as a Cx enum without a conversion.

| C++ | Cx |
| --- | --- |
| `enum class E : T` | `enum E : T` |
| `enum E`, not scoped | `enum E`. A member has one name: `E.Member` |
| An enum without a name | Constants in the scope that contains it |
| The compiled form of a Cx `enum E` | `enum class E : int`, or the type after the `:` |

The rules are those of C#:

- A conversion between an enum and an integer is always explicit: `(int)mode`, `(Team)1`. This also applies to a C++ enum that is not scoped.
- Bit operators need the `[Flags]` attribute. On an enum without it, a bit operator is a compile error. [Compiler attributes](15-attributes.md#Compiler%20attributes) gives the rules.
- A cast from an integer keeps the value. For a C++ enum without a fixed underlying type, the cast does a range check and throws `InvalidCastException`.
- `ToString()` gives the member name, or the number if no member has that value. The compiler makes the name table from the declaration. This also works for a C++ enum.

```csharp
// C++: enum class BlendMode { Replace, Add };
//      enum LightType { LIGHT_POINT, LIGHT_SPOT };

enum Team : byte { Red, Blue }             // C++ form: enum class Team : unsigned char

[Flags]
enum Access { Read = 1, Write = 2 }

BlendMode mode = BlendMode.Add;            // C++ enum class
LightType type = LightType.LIGHT_SPOT;     // C++ enum that is not scoped
Access both = Access.Read | Access.Write;  // bit operators need [Flags]
int raw = (int)mode;                       // explicit conversion
Team team = (Team)1;
```

