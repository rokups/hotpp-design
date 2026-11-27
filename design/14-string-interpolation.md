# String interpolation

Cx has the `$"..."` syntax of C#. The compiler changes an interpolated string into one call of the C++ format library. A project setting selects the library: `std::format` or `fmt`.

```csharp
string name = "probe";
float speed = 4.25f;
Team team = Team.Blue;

string text = $"{name}: speed {speed:.2f}, team {team}";
// C++ form: std::format("{}: speed {:.2f}, team {}", name, speed, team)
// result:   "probe: speed 4.25, team Blue"
```

- The result is a `string`.
- The text after the `:` is the format specification of the C++ library. The compiler does not change it. Thus `{speed:.2f}` is correct, and the C# form `{speed:F2}` is not.
- The C# alignment form `{x,10}` is not available. Use the C++ form: `{x:>10}`.
- A type is usable if it has a C++ formatter. The compiler makes a formatter for each enum and for each Cx type that declares `ToString()`.
- The format text is a constant. Thus a wrong specification, or a type without a formatter, is a compile error and not an exception.
- The compiler calculates each expression one time, from left to right. `{{` and `}}` give the brace characters.

