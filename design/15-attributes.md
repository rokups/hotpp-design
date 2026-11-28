# Attributes

An attribute has the C# syntax: `[Name]` or `[Name(arguments)]` before a declaration. Cx has three kinds of attribute. The kind tells who gives the effect.

| Kind | Example | Who gives the effect | When |
| --- | --- | --- | --- |
| Compiler attribute | `[Flags]` | The Cx compiler. It changes the language rules for the target | Compile time |
| C++ attribute | `[NoDiscard]` | Clang. The Cx compiler puts the attribute on the C++ declaration | Compile time |
| User attribute | `[ComponentInfo(Order = 2)]` | Cx code. The attribute is data that code reads | Run time |

Four rules apply to all kinds:

- An unknown name is a compile error.
- If a name resolves to more than one attribute, its use is a compile error. No kind takes priority, even if only one candidate applies to the declaration.
- An argument must be a constant.
- One pair of brackets can hold many attributes: `[A, B]` is the same as `[A]` `[B]`.

## Compiler attributes

A compiler attribute is a part of the language. The set is fixed, and Cx code cannot add to it. Version 1 has one compiler attribute: `[Flags]`, for an `enum`.

`[Flags]` gives four things to an enum:

1. The bit operators `|`, `&`, `^`, and `~` work, and the result has the enum type.
2. `HasFlag(flag)` tells if all bits of `flag` are set.
3. `ToString()` gives the names of the members that are set, with `|` between them.
4. The literal `0` converts implicitly to the enum. It is the empty set.

`[Flags]` also has one requirement: each member must have an explicit value. A member without a value is a compile error. This prevents the values 0, 1, 2, 3, which are not bit flags.

The compiled form is an `enum class` and the bit operator functions. A C++ enum has the operators that its header declares. The notes file can give `[Flags]` to a C++ enum.

```csharp
[Flags]
enum Access { Read = 1, Write = 2, Execute = 4 }

Access a = Access.Read | Access.Write;
if (a.HasFlag(Access.Write)) { }
a &= ~Access.Read;
string text = a.ToString();              // "Write"

Team t = Team.Red | Team.Blue;           // compile error: 'Team' has no [Flags]
```

## C++ attributes

A C++ attribute uses a Cx name without a `Cpp` prefix. The name and each vendor namespace use PascalCase. Underscore-separated words become one name, for example `gnu::always_inline` becomes `Gnu.AlwaysInline`. The compiler's attribute mapping also records word boundaries in names without underscores, such as `nodiscard`, `noreturn`, and `lifetimebound`.

The mapping resolves the Cx name to the C++ attribute and its original spelling; the compiler does not reconstruct the C++ name from capitalization. The arguments and the attribute's effect do not change. Cx names are case-sensitive; there is no built-in `Cpp` or `cpp` attribute namespace.

```csharp
[NoDiscard] int Count() => count;                        // C++ form: [[nodiscard]]
[Deprecated("use Count")] int Size() => count;           // C++ form: [[deprecated("use Count")]]
[Gnu.AlwaysInline] float Half(float x) => x * 0.5;       // C++ form: [[gnu::always_inline]]
```

`NoReturn` maps to `[[noreturn]]`, and `Clang.LifetimeBound` maps to `[[clang::lifetimebound]]`. The mapping covers the attributes Clang knows, including vendor attributes. If distinct attributes map to the same Cx name, that name is ambiguous and its use is a compile error.

A C++ attribute name can also collide with a compiler or user attribute in scope. Qualifying a user attribute with its namespace can select it. A C++ attribute has no `Cpp` qualifier to select it; remove the conflicting name from scope or rename it.

The Cx compiler puts the mapped attribute on the C++ declaration that it emits. Clang examines the name and the arguments, and Clang gives the effect. A C++ attribute otherwise needs no handling in the language.

Three attributes are the exception. Their effect occurs at the place of use, and the Cx compiler does the analysis there:

| Cx attribute | C++ attribute | Handling in the Cx compiler |
| --- | --- | --- |
| `NoDiscard` | `nodiscard` | A warning when a call ignores the result |
| `Deprecated` | `deprecated` | A warning at each use, with the text |
| `NoReturn` | `noreturn` | The flow analysis knows that the call does not return |

The handling is the same for a C++ declaration from a header that has one of these attributes.

## User attributes

A user attribute is a struct that derives from `Attribute`. Its fields and properties are the data. The compiler stores one constant value of the struct with the target type.

- The target is a Cx type: a class, a struct, or an enum. Version 1 has no user attributes on members.
- A field or property of the attribute has one of these types: a number, `bool`, an enum, or `string`.
- Arguments use the C# forms: values for a constructor, then `Name = value` for a field or property.
- A type can have one attribute of each attribute type.
- A derived type does not get the attributes of its base type.

```csharp
struct ComponentInfo : Attribute
{
    public string Category = "General";
    public int Order;
}

[ComponentInfo(Category = "AI", Order = 2)]
class Follower : LogicComponent
{
    public Follower(Context? context) : base(context) { }
}
```

### Type records and the query API

The compiler makes a `Type` record for each type that has a user attribute. A module adds its records to a registry when it loads, and it removes them when it unloads. Cx code gets the records with `Types.With<A>()`.

| API | Result |
| --- | --- |
| `Types.With<A>()` | All loaded types that have the attribute `A` |
| `typeof(T)` | The `Type` record of `T`. The compiler makes the record if `T` has none |
| `type.Name` | The full name of the type, as a `string` |
| `type.BaseType` | The `Type` record of the base type, or null if the base type has no record |
| `type.Has<A>()` | `true` if the type has the attribute `A` |
| `type.Get<A>()` | The attribute value as `A?`. It is null if the type does not have `A` |
| `type.New<TBase>(arguments)` | A new object of the type, as a `TBase` owner |

`New` makes it possible to create objects from a record. The compiler emits one function for each public constructor of a class that has a record. `New` finds the constructor by the types of the arguments. It throws `MissingMethodException` if no constructor matches, and `InvalidCastException` if the type does not derive from `TBase`.

```csharp
foreach (Type type in Types.With<ComponentInfo>())
{
    ComponentInfo info = type.Get<ComponentInfo>();
    string label = $"{type.Name} in {info.Category}";

    LogicComponent c = type.New<LogicComponent>(context);    // calls the constructor of Follower
}
```

A `Type` record does not list the members of a type. Cx has no other reflection in version 1.

