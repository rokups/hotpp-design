# Arrays

Cx has three array forms. Two questions separate them: who owns the elements, and when is the length known?

| Form | Length | Owner of the elements | Kind | Internal C++ type |
| --- | --- | --- | --- | --- |
| `T[N]` | A constant in the type | The array itself, inline | struct | C array `T[N]` |
| `T[]` | Set at creation | A counted heap object | class | Array object of the runtime |
| `Span<T>` | Read at run time | A different object | Borrow | `std::span<T>` |

All three forms have `[]` with an index check, `Length`, and `foreach`. A constant index into a `T[N]` gets its check at compile time.

## Fixed arrays

`T[N]` is the C array. It is the form for each C array in a C++ header, and for a new fixed array in Cx code.

- `float[16] m = new();` makes sixteen elements with default values. `int[3] v = [1, 2, 3];` gives the values.
- A `T[N]` is a value. An assignment copies all elements. It can be a field, a local, a parameter, or a result.
- C++ cannot pass a C array by value. For a parameter or a result by value, the compiler puts the array in a struct.
- `float[4][3]` is four arrays of three elements, as in C. `m[i]` is a `float[3]`.

The internal type is the C array and not `std::array`, because `std::array<T, N>` is a struct that holds a C array. The C array is the common part. `std.array<T, N>` stays available as a C++ template, and it converts to and from `T[N]` by a copy.

## C++ arrays in headers

| C++ declaration | Cx form |
| --- | --- |
| Field or global `T a[N]` | `T[N]` |
| Parameter `T a[N]` | `ref T[N]`, or `in T[N]` for `const`. C++ passes a pointer, but the importer reads the declared length |
| `T (&a)[N]` | `ref T[N]` |
| `T (*a)[N]` | `T[N]*` |
| `T a[]` without a length | `T*` |
| `std::array<T, N>` | `std.array<T, N>` |
| `std::span<T>` | `Span<T>` |
| `std::span<const T>` | `ReadOnlySpan<T>` |

An array without a known length is a `T*`. Index access to it needs `unsafe`.

The importer does not find a length for a pointer, and no note can give one. Cx code makes a span explicitly in `unsafe` code: `new Span<T>(pointer, length)`.

## Conversions

- `T[N]`, `T[]`, `std.array<T, N>`, and `std.vector<T>` convert implicitly to `Span<T>`. No copy occurs. The span is a borrow, so the borrow rules apply.
- `T[N]` converts implicitly to `T*` for a call to C++. The pointer points to the first element.
- `T[N]` and `T[]` do not convert to each other implicitly. A copy between them is explicit.

```csharp
// C++: struct Mesh { float bounds[6]; int* indices; int indexCount; };
//      void SetMatrix(const float m[16]);
//      void Fill(std::span<int> out);

float[16] m = new();                 // sixteen zeros, stored inline
m[0] = 1;
m[16] = 1;                           // compile error: the index is out of range
SetMatrix(m);                        // parameter shows as 'in float[16]'

float[6] b = mesh.bounds;            // copy of the C array
mesh.bounds[i] = 0;                  // direct access with an index check

int[] buffer = new int[count];       // heap array, counted
Fill(buffer);                        // Span<int>, no copy

unsafe { int first = mesh.indices[0]; }   // no length: needs unsafe
```

