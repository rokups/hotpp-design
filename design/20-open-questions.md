# Open questions

Each row gives the choice in this draft and the alternative.

| Question | This draft | Alternative |
| --- | --- | --- |
| `const` on class references | Dropped | A `readonly T` owner form. More exact, one more form |
| `readonly T*` as a field type | Write `(readonly T)*`, because `readonly` before a field is the C# field modifier | A different word for a readonly target |
| Cycles | `Weak<T>` and a debug report | A cycle collector for classes that have only Cx fields |
| Alias changes during a borrow | Not detected | A debug-mode change counter on known containers |
| `?.` on an imported type with `operator->` | Not specified | Check the final pointer from the arrow chain, or restrict `?.` to nullable Cx forms |
| Declaring arrow forwarding in Cx | Not specified | Add a declaration form for arrow forwarding |
| Types that std::shared\_ptr owns, without a count in the object | T is a struct. The owner form is std.shared\_ptr\<T> | A note makes T a class with the shared pointer as its owner. Shorter code, but a raw T\* stays a borrow, so the class rule gets an exception |
| A C++ struct that holds a raw pointer to a class object, kept by Cx code | Trusted. The pointer must be valid at each read | A note makes the struct type a borrow, so Cx code cannot keep it after the scope |
| A generic call for each type that has a user attribute | Not available. Type.New creates objects at run time | A compile-time visitor that calls a generic method with each type. C++ template functions such as RegisterFactory\<T>() need it |
| User attributes on members | Not available. Types only | Attributes on fields, properties, and methods, with member records |
